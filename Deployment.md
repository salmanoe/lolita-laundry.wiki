# Deployment

## Infrastructure Overview

```
                    Browser
                       │
         ┌─────────────┴──────────────┐
         │                            │
┌────────▼─────────┐      ┌───────────▼──────────┐
│  Vercel (free)   │      │  Sumopod VPS          │
│  React 19 + Vite │      │  Ubuntu 24.04 x86_64  │
│  lolita-laundry  │      │                       │
│  .vercel.app     │      │                       │
│  (CDN, auto-     │      │  ┌─────────────────┐  │
│   deploy on push)│      │  │ Caddy (HTTPS)   │  │
└──────────────────┘      │  │ :443 → :8080    │  │
         │                │  └────────┬────────┘  │
         │ API calls      │           │            │
         └───────────────►│  ┌────────▼────────┐  │
                          │  │ Spring Boot JAR │  │
                          │  │ Java 25 / :8080 │  │
                          │  └─────────────────┘  │
                          └───────────┬────────────┘
                                      │
                             ┌────────┴────────┐
                             │                 │
                    ┌────────▼──────┐  ┌───────▼──────┐
                    │ PostgreSQL 17 │  │ Cloudflare   │
                    │ (ON THE VPS,  │  │ R2 Storage   │
                    │  localhost)   │  │  (external)  │
                    └───────────────┘  └──────────────┘
   (DB is co-located on the VPS since 2026-07-20 — was external Neon.tech)
```

---

## Sumopod VPS Setup

The go-live host is a **Sumopod VPS — Ubuntu 24.04 LTS, x86_64** (public IP `43.129.43.205`, SSH as `ubuntu`). This
replaced the originally-planned Oracle Cloud ARM instance (Oracle's free ARM tier was unreliable to provision — chronic
"out of capacity"). The install steps are otherwise identical: a single Spring Boot JAR under systemd, fronted by Caddy.

1. SSH in: `ssh ubuntu@43.129.43.205`. Harden first — create an SSH key, disable password auth in `/etc/ssh/sshd_config`
   once key login works, and enable `ufw` allowing only 22/80/443.
2. Install Eclipse Temurin JDK 25:
   ```bash
   sudo apt install -y wget apt-transport-https
   wget -qO - https://packages.adoptium.net/artifactory/api/gpg/key/public | sudo gpg --dearmor > /etc/apt/trusted.gpg.d/adoptium.gpg
   sudo apt-add-repository "deb https://packages.adoptium.net/artifactory/deb $(awk -F= '/^VERSION_CODENAME/{print$2}' /etc/os-release) main"
   sudo apt install -y temurin-25-jdk
   ```
3. Install Caddy:
   ```bash
   sudo apt install -y debian-keyring debian-archive-keyring apt-transport-https curl
   curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/gpg.key' | sudo gpg --dearmor -o /usr/share/keyrings/caddy-stable-archive-keyring.gpg
   sudo apt install caddy
   ```

---

## Caddyfile

```
laundry.lolita.co.id {
    reverse_proxy localhost:8080
}
```

Caddy provisions the Let's Encrypt certificate automatically on first request. Domain `laundry.lolita.co.id` requires
`lolita.co.id` registered and an A record pointing to the Sumopod VPS public IP (`43.129.43.205`).

For MVP, use the Vercel subdomain directly — no custom domain needed.

---

## Spring Boot as systemd Service

Create `/etc/systemd/system/lolita-laundry.service`:

```ini
[Unit]
Description=Lolita Laundry Spring Boot App
After=network.target

[Service]
User=ubuntu
WorkingDirectory=/home/ubuntu/lolita-laundry
# The bootJar artifact is backend-0.0.1-SNAPSHOT.jar (rootProject.name = "backend").
# Copy it to /home/ubuntu/lolita-laundry/app.jar on each deploy.
ExecStart=/usr/bin/java -jar /home/ubuntu/lolita-laundry/app.jar
EnvironmentFile=/home/ubuntu/lolita-laundry/.env.prod
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl enable lolita-laundry
sudo systemctl start lolita-laundry
```

> Rebooting the VPS (e.g. for a kernel update)? Follow the **[[VPS-Reboot-Runbook]]**.

---

## Environment Variables (prod)

Store in `/home/ubuntu/lolita-laundry/.env.prod` (never commit this file):

```
SPRING_PROFILES_ACTIVE=prod
DB_URL=jdbc:postgresql://localhost:5432/lolita_laundry
DB_USERNAME=lolita
DB_PASSWORD=your_local_postgres_password
AUTH0_AUDIENCE=https://api.lolita-laundry.com
R2_ACCESS_KEY=your_r2_access_key
R2_SECRET_KEY=your_r2_secret_key
# Optional — dir where the gitignored prod price seed is SCP'd (default /opt/lolita-laundry/prod-seed).
# See "Production Data Seed" below.
PROD_SEED_DIR=/opt/lolita-laundry/prod-seed
```

> The R2 **endpoint** (account ID) is already baked into `application-prod.yaml`
> (`https://2a48f3351e414c179868bf5ef6ca0a50.r2.cloudflarestorage.com`); only the access/secret keys come from env.
> All secret values live in the external creds file, never in git.

## Auth0 tenant token settings (dashboard, not code)

Refresh Token Rotation and token TTLs are **tenant dashboard** settings — invisible from the repo. Verify them after
any Auth0 change. The backend is a stateless JWT resource server, so **effective revoke/deactivation latency = the
access-token TTL**: a short access token is the main lever that bounds how long a logged-out or deactivated user's token
stays usable (the per-request `User.isActive` check handles role endpoints and `/api/me` immediately).

**Application → (the SPA) → Refresh Token Rotation**
- Rotation = **ON**, **Reuse detection = ON** (mandatory for a `localStorage` SPA).
- **Rotation Overlap Period = 3 s** (not 0). A `localStorage` SPA on mobile + React StrictMode double-mount makes
  legitimate concurrent refreshes likely; at 0 s such a race trips reuse detection and revokes the whole token family
  (force-logout). ~3 s absorbs the race and is far too short to exploit.
- Absolute Expiration (**Maximum**) ≈ 14 days; Inactivity Expiration (**Idle**) ≈ 7 days. Keep **Maximum ≥ Idle**.

**APIs → (identifier `https://api.lolita-laundry.com`) → Token Settings**
- **Maximum Access Token Lifetime = 3600 s (1 h)** — this is the field that governs the SPA, which uses Authorization
  Code + PKCE. Default is 86400 (24 h). Shorter = faster effective revoke of a deactivated/logged-out account, since
  revoke latency = this TTL (stateless JWT, no deny-list).
- **Implicit / Hybrid Flow Access Token Lifetime** (default 7200) is **not used** by the app (no implicit/hybrid flow),
  but Auth0 enforces `token_lifetime_for_web ≤ token_lifetime`, so it must be **≤ Maximum**. Set it to **3600 first**,
  then drop the Maximum to 3600 — otherwise the save fails with `token_lifetime_for_web cannot be larger than
  token_lifetime`.
- **Maximum ID Token Lifetime** (default 36000): **not a revoke lever — leave as-is.** The ID token is consumed only
  client-side (populates `user` name/email/sub); it is never sent to the backend and grants no API access, so its
  lifetime doesn't affect deactivation/revoke latency. `getAccessTokenSilently()` refreshes it transparently.

**Application → Connections:** Google social + Username-Password-Authentication enabled (unchanged).

---

## GitHub Actions CI/CD

### Backend CI (`backend-ci.yml`)

Triggers on push/PR when `backend/**` changes.

```yaml
on:
  push:
    paths: ["backend/**"]
```

Steps: checkout → setup JDK 25 → `./gradlew test`

### Backend Deploy (`backend-deploy.yml`)

Triggers on merge to `main` when `backend/**` changes (or manually via **Actions → Backend Deploy → Run workflow**).
Steps: build `bootJar` → `scp` the jar up as `app.jar.new` → atomically `mv` to `app.jar` → `sudo systemctl restart
lolita-laundry` → assert `systemctl is-active` (job fails + dumps `journalctl` if the service doesn't come back up).
The staged-then-swapped name avoids corrupting the running JVM, which lazy-loads classes from the jar on disk.

**Required GitHub Secrets** (repo → Settings → Secrets and variables → Actions):

| Secret           | Value                                                                                   |
| ---------------- | --------------------------------------------------------------------------------------- |
| `DEPLOY_HOST`    | `43.129.43.205`                                                                         |
| `DEPLOY_USER`    | `ubuntu`                                                                                |
| `DEPLOY_SSH_KEY` | the **private** key of a dedicated deploy keypair (whole file, incl. `BEGIN/END` lines) |

**One-time VPS setup** (CI is non-interactive — it needs key auth + passwordless sudo for just the restart):

```bash
# 1. locally: generate a dedicated deploy keypair
ssh-keygen -t ed25519 -C "github-actions-deploy" -f deploy_key -N ""

# 2. authorize its public key on the VPS (while you still have password login)
cat deploy_key.pub | ssh ubuntu@43.129.43.205 \
  "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"

# 3. on the VPS: let ubuntu restart the service without a password prompt
echo 'ubuntu ALL=(ALL) NOPASSWD: /usr/bin/systemctl restart lolita-laundry, /usr/bin/journalctl -u lolita-laundry *' \
  | sudo tee /etc/sudoers.d/lolita-deploy
sudo chmod 440 /etc/sudoers.d/lolita-deploy

# 4. paste the *private* deploy_key into the DEPLOY_SSH_KEY GitHub secret
```

### Frontend CI (`frontend-ci.yml`)

Triggers on push/PR when `frontend/**` changes.
Steps: `npm ci` → `npm run build`

**Frontend deployment is handled by Vercel automatically** — no GitHub Action needed. Connect the repo to Vercel and set
root directory to `frontend/`.

### Cache headers — do not remove (`frontend/vercel.json`)

Vite content-hashes asset filenames, but `index.html` — the document that *names* those hashes — is not hashed. With no
explicit cache policy, a browser (mobile especially) can hold a stale `index.html` across a deploy, request an asset
hash that no longer exists, and hang forever on a blank/loading screen. The only user-side fix is clearing site data,
which end users cannot be expected to do. Hit in production 2026-07-21.

| Path | `Cache-Control` |
|------|-----------------|
| `/((?!assets/).*)` | `public, max-age=0, must-revalidate` — the SPA rewrite serves every non-asset path as `index.html`, so the whole route space must revalidate |
| `/assets/(.*)` | `public, max-age=31536000, immutable` — hashed filenames, bytes never change |

The two patterns are mutually exclusive (negative lookahead), so behaviour doesn't depend on Vercel header precedence.

**Verify after a deploy:**

```bash
curl -sI https://lolita-laundry.vercel.app/            | grep -i cache-control   # max-age=0, must-revalidate
curl -sI https://lolita-laundry.vercel.app/assets/…js  | grep -i cache-control   # immutable
```

### Stuck on the login spinner?

Should no longer happen — the SPA self-heals (see `ARCHITECTURE.md` → "Wedged-session recovery"): it purges the Auth0
`localStorage` cache and retries login once, with a 20 s watchdog and a *Masuk Ulang* fallback button. If a user still
reports it, that's a **bug to fix in the app**, not a "please clear your browser cache" support answer.

---

## PostgreSQL on the VPS (self-hosted, since 2026-07-20)

Production Postgres runs **on the Sumopod VPS itself** (`localhost:5432`), co-located with the app — migrated off
Neon.tech after its free-tier compute quota (100 CU-hrs/mo) exhausted mid-month and took login down. Setup summary
(full step-by-step + rationale in the migration plan `.claude/plans/iridescent-scribbling-origami.md`):

1. Install PostgreSQL 17 via the PGDG apt repo (Ubuntu 24.04 ships 16):
   `sudo apt install -y postgresql-common && sudo /usr/share/postgresql-common/pgdg/apt.postgresql.org.sh -y && sudo apt install -y postgresql-17`.
   Confirm `systemctl is-enabled postgresql` (auto-start on boot) and `listen_addresses = 'localhost'`.
2. Create role + DB: `CREATE ROLE lolita LOGIN;` (set the password with `\password lolita`), `CREATE DATABASE lolita_laundry OWNER lolita;`.
3. Tuning (`/etc/postgresql/17/main/conf.d/tuning.conf`, co-located on 4 GB): `shared_buffers=256MB`,
   `effective_cache_size=1GB`, `work_mem=8MB`, `maintenance_work_mem=64MB`, `max_connections=20`.
4. Cap the app JVM (systemd drop-in: `ExecStart=… -Xmx1024m …`, `MemoryMax=1800M`) so it can't starve the DB.
5. Set `DB_URL=jdbc:postgresql://localhost:5432/lolita_laundry`, `DB_USERNAME=lolita`, `DB_PASSWORD=…` in `.env.prod`
   (no `sslmode` for localhost). Enable `ufw` (allow only 22/80/443 — Postgres stays localhost-only).

### Backups (ours now — Neon did them automatically)

Nightly `pg_dump` → local disk (plaintext) + Cloudflare R2, gzipped + pruned, via **`ops/backup-db.sh`** (cron `30 2 * * *`).
Tier is "nightly now (RPO ≤24h), pgBackRest/WAL PITR as a later follow-up." Requires the AWS CLI for the R2 upload:
Ubuntu 24.04 dropped the `awscli` apt package — install v2 via the bundled installer
(`awscli-exe-linux-x86_64.zip`) or `snap install aws-cli --classic`. Test a restore into a scratch DB periodically.

**Off-box encryption (required for the R2 copy).** The dumps hold customer identities, commercially sensitive per-client
prices, and full billing history, so the copy pushed to R2 is **client-side encrypted with `age`** before upload (`sudo
apt install -y age`). Generate a keypair once with `age-keygen -o key.txt`, put the printed `age1…` **public** key in
`.env.prod` as `AGE_RECIPIENT=…`, and store `key.txt` (the private key) **off the VPS** (e.g. a password manager). If
`AGE_RECIPIENT` is unset or `age` is missing the script **skips the R2 upload** — it never pushes an unencrypted dump
off-box; the local plaintext copy is still written (the box is already the trust boundary). Restore an R2 backup with the
private key present:

```bash
aws s3 cp s3://lolita-laundry/db-backups/lolita_YYYYMMDD.dump.gz.age . --endpoint-url https://<acct>.r2.cloudflarestorage.com
age -d -i key.txt lolita_YYYYMMDD.dump.gz.age | gunzip | pg_restore -d lolita_laundry
```

> Migration data move was a full `pg_dump`/`pg_restore` from Neon (zero-loss, done during a stop-app window). Neon is
> kept as a hot fallback for ~1 week, then decommissioned. See `VPS-Reboot-Runbook` — the DB now lives on the VPS.

---

## Production Data Seed (item catalogue + unit prices)

The 9 clients and the staff/driver users are created **manually via the app UI**. The **item catalogue
and per-client unit prices** are bulk-loaded from the original Google-Sheets _Unit Price_ CSV by a
**prod-only Flyway repeatable** migration. Because per-client prices are commercially sensitive, the
seed file is **not committed** — it is generated locally, **gitignored**, and deployed onto the VPS
out-of-band; prod Flyway reads it from the **filesystem**, not the JAR.

- File (local, gitignored): `backend/prod-seed/R__prod_price_seed.sql` — 53 items + 425 price rows
  across the 9 prod clients. Clients matched by `client_code`, items by `name`, prices stamped with a
  fixed `effective_date` (`2025-01-01`); idempotent (`ON CONFLICT DO NOTHING`).
- Wiring (committed): `application-prod.yaml` sets
  `spring.flyway.locations: classpath:db/migration,filesystem:${PROD_SEED_DIR:/opt/lolita-laundry/prod-seed}`.
  The `filesystem:` location runs **only** under the prod profile (dev uses `classpath:db/seed`, tests
  use neither). A missing `PROD_SEED_DIR` is ignored (`fail-on-missing-locations=false` default), so the
  app still boots if the file hasn't been copied yet.

**Deploy steps (one-off, at go-live):**

1. Generate locally (if not already): `python backend/scripts/gen_prod_price_seed.py` → writes
   `backend/prod-seed/R__prod_price_seed.sql`. It re-applies the cleaning rules (drop `ptq`/benchmark
   columns, last-occurrence-wins dedup, name normalization) and prints the dedup conflict list.
2. Ensure the dir exists on the VPS and copy the file in:
   ```bash
   ssh ubuntu@43.129.43.205 'sudo mkdir -p /opt/lolita-laundry/prod-seed && sudo chown ubuntu /opt/lolita-laundry/prod-seed'
   scp backend/prod-seed/R__prod_price_seed.sql ubuntu@43.129.43.205:/opt/lolita-laundry/prod-seed/
   ```
   (Set `PROD_SEED_DIR` in `.env.prod` if you use a path other than the default.)
3. Restart the Spring Boot service — Flyway applies the repeatable seed on boot.
4. Verify: `SELECT count(*) FROM item_master;` (~53) and `SELECT count(*) FROM client_price_lists;` (425).

- **Prerequisite:** the 9 clients must already exist with the expected codes
  (`AYI, AND, DOO, CIP, CIW, PBG, FRA, GBR, PBS`) — a price row whose `client_code` is missing is
  silently skipped by the JOIN.
- **PBS** is seeded as `COMBINED` (prices only). Map its items to the 3 departments afterwards in
  _Atur Harga_ and flip it to `PER_DEPARTMENT` via the UI when ready.

### Order history seed (June 2026) — optional, after the price seed

A second gitignored repeatable, `backend/prod-seed/R__prod_order_seed.sql`, loads the **June 2026 order
history** (47 orders, 323 line items) from the two _Order data bulan Juni 2026_ CSVs so dashboards, reports
and monthly billing show June from day one. Orders are seeded **DELIVERED**; it also backfills the per-order
invoices and the (DRAFT) monthly billings, PBS split per department.

**Prerequisites:** the price seed above must already be applied (the clients, items **and** prices it loads
are the join targets), and **PBS must already be `PER_DEPARTMENT` with its 3 departments created** (`ROOM
LINENS`, `GUEST LAUNDY / UNIFORM`, `F&B LINEN`) — PBS lines are tagged by department name.

**Deploy steps (one-off, after the price seed):**

1. Generate locally: `python backend/scripts/gen_prod_order_seed.py` → writes `R__prod_order_seed.sql`.
   It reads `backend/prod-seed/prod_prices.csv` (a gitignored export of the live `client_price_lists`, used
   to freeze `price_at_order`) and **refuses to emit unless every order total reconciles with the CSV's
   stated total** (per-department + grand total for PBS). Regenerate `prod_prices.csv` from prod if the
   catalogue changed.
2. Copy it onto the VPS alongside the price seed:
   ```bash
   scp backend/prod-seed/R__prod_order_seed.sql ubuntu@43.129.43.205:/opt/lolita-laundry/prod-seed/
   ```
3. Restart the Spring Boot service — Flyway applies it on boot.
4. Verify: `SELECT count(*) FROM orders;` (47) and
   `SELECT count(*) FROM monthly_billings WHERE period_year=2026 AND period_month=6;` (one per COMBINED
   client with June orders, three for PBS). Spot-check an order's `SUM(order_line_items.subtotal)` against
   the source CSV total.
5. Billing PDFs are NULL until **"Perbarui Semua PDF"** (regenerate-all) renders them; order-invoice PDFs
   self-heal on first view.

> Idempotent (`NOT EXISTS` on `order_number`/`order_id`) — re-running on the next boot inserts nothing.
> Note June is the live month at go-live: later June orders entered through the app coexist with the seed
> (live billing sync upserts them into the same DRAFT bills the seed created).

---

## Cloudflare R2 Setup

1. Create a free Cloudflare account
2. Enable R2 in the dashboard
3. Create a bucket named `lolita-laundry`
4. Create an R2 API token with read/write access
5. Set access key and secret key in `.env.prod` (the **endpoint** is already in `application-prod.yaml`)
6. R2 endpoint format: `https://YOUR_ACCOUNT_ID.r2.cloudflarestorage.com` — ours:
   `https://2a48f3351e414c179868bf5ef6ca0a50.r2.cloudflarestorage.com`, bucket `lolita-laundry`
