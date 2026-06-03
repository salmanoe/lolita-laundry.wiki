# Infrastructure Sign-up Guide (Phase 6 — Go-Live)

The whole stack runs on **always-free** tiers. This page is the one-time account-provisioning checklist before
deployment. Follow it top-to-bottom — the order is dependency-aware (each step produces a value a later step needs).

> 🌏 **Region rule of thumb (Bandung, Indonesia):** always pick **Singapore (`ap-southeast-1`)** or **Jakarta** when a
> provider asks for a region — lowest latency for our users. Set the _same_ home region everywhere;
> you usually **cannot change it later**.

> 💳 **Cloudflare R2 needs a credit/debit card** for identity verification (it won't charge under the free tier). The
> compute host is a **Sumopod VPS** (Indonesian provider) — billed on its own low-cost plan, not a free tier, and it is
> **already provisioned**. (Indonesian Visa/Mastercard debit cards generally work for R2; a Jenius/JagoCard/bank virtual
> card is fine.)

---

## At-a-glance: what each account gives us

| #   | Service           | Free tier (what we use)                                       | Card?   | Produces these config values                                                |
| --- | ----------------- | ------------------------------------------------------------- | ------- | --------------------------------------------------------------------------- |
| 0   | **GitHub**        | repo + Actions CI/CD minutes                                  | No      | (CD secrets live here)                                                      |
| 1   | **Neon.tech**     | PostgreSQL 0.5 GB, always-on                                  | No      | `DB_URL`, `DB_USERNAME`, `DB_PASSWORD`                                      |
| 2   | **Cloudflare R2** | 10 GB storage, **zero egress fees**, 1M/10M ops               | **Yes** | `R2_ACCESS_KEY`, `R2_SECRET_KEY`, account-ID (endpoint), bucket             |
| 3   | **Auth0**         | 25,000 MAU, unlimited logins                                  | No      | `issuer-uri`, `AUTH0_AUDIENCE`, SPA client-id, the OWNER/STAFF/DRIVER users |
| 4   | **Vercel**        | Hobby: frontend hosting + `*.vercel.app` domain + auto-deploy | No      | `lolita-laundry.vercel.app`, frontend env vars                              |
| 5   | **Sumopod VPS**   | Ubuntu 24.04 LTS x86_64 (Indonesian provider, paid plan)      | —       | the VM host (Spring Boot + Caddy run here) — `43.129.43.205`                |

> ✅ **The Sumopod VPS (step 5) is already provisioned** (`43.129.43.205`, Ubuntu 24.04, SSH user `ubuntu`). We chose a
> Sumopod VPS over Oracle's free ARM tier because Oracle's free ARM is chronically "out of capacity" and its sign-up
> needs a card hold — a small paid VPS is simpler and predictable. Steps 1–4 are the remaining cloud accounts.

---

## 0. GitHub (probably already done)

The repo is already a git repo. You only need GitHub for the remote + **GitHub Actions** (CI on every push, CD to the
the Sumopod VPS on merge to `main`).

- Account: <https://github.com/signup> (free).
- Push this repo if it isn't already: create a repo, `git remote add origin …`, `git push -u origin main`.
- CD secrets are added **later** (step 5), for the Sumopod VPS: repo → **Settings → Secrets and variables →
  Actions**.

---

## 1. ~~Neon.tech — PostgreSQL~~ → SUPERSEDED (prod DB is now self-hosted on the VPS)

> **⚠️ Superseded 2026-07-20.** Production PostgreSQL is now **self-hosted on the Sumopod VPS** (`localhost:5432`),
> not Neon. Neon's free tier bills **compute-hours** (100 CU-hrs/mo), and daily business use exhausted the quota
> mid-month, taking login down — so we migrated the DB onto the VPS itself. For new/rebuild setup, follow
> **Deployment → "PostgreSQL on the VPS"** instead of this section. The steps below are kept for historical
> reference only. (`DB_URL` is now `jdbc:postgresql://localhost:5432/lolita_laundry`, `DB_USERNAME=lolita`.)

Our production database. Free tier is 0.5 GB and stays reachable (scale-to-zero resumes on the next connection in well
under a second — fine for us; this is why we ruled out Supabase, which fully pauses after a week).

1. Sign up: <https://neon.tech> → **Sign up with GitHub** (fastest).
2. **Create a project**:
   - Name: `lolita-laundry`
   - Postgres version: **17**
   - Region: **Singapore (`ap-southeast-1`)**.
3. Neon shows a **connection string**. Copy it. It looks like:
   ```
   postgresql://lolita_owner:npg_XXXXXXXX@ep-cool-name-12345.ap-southeast-1.aws.neon.tech/lolita_laundry?sslmode=require
   ```
4. **Convert it to the three values our prod profile wants** (`application-prod.yaml`):
   - `DB_USERNAME` = the part before `:` → `lolita_owner`
   - `DB_PASSWORD` = the part between `:` and `@` → `npg_XXXXXXXX`
   - `DB_URL` = **prefix `jdbc:` and drop the credentials**:
     ```
     jdbc:postgresql://ep-cool-name-12345.ap-southeast-1.aws.neon.tech/lolita_laundry?sslmode=require
     ```
5. Keep these three for the Sumopod VPS's environment (step 5). **Flyway will create the schema (V1–V11) on first boot.**

> Tip: Neon's dashboard has a **SQL Editor** and **branching** — handy for inspecting data after seeding, and for a
> throwaway branch to test the CSV import before touching the real DB.

---

## 2. Cloudflare R2 — object storage → `R2_ACCESS_KEY`, `R2_SECRET_KEY`, endpoint, bucket

Stores the delivery photos and the rendered invoice/billing PDFs. **Free: 10 GB storage and zero egress fees** (the
reason we chose R2 over plain S3).

1. Sign up: <https://dash.cloudflare.com/sign-up> (email + password).
2. In the dashboard, open **R2 Object Storage** → **Enable**. ⚠️ This is where it asks for a **credit/debit card** (free
   tier still requires it; you won't be billed under the limits).
3. **Create a bucket**:
   - Name: **`lolita-laundry`** (must match `app.storage.bucket` in `application-prod.yaml`).
   - Location: **Asia-Pacific (APAC)**.
4. **Account ID → endpoint.** On the R2 overview page copy your **Account ID**. Your endpoint is:
   ```
   https://<ACCOUNT_ID>.r2.cloudflarestorage.com
   ```
   Put this into `application-prod.yaml` → `app.storage.endpoint` (it currently has the placeholder
   `https://YOUR_ACCOUNT_ID.r2.cloudflarestorage.com`).
5. **Create an API token** (this gives the access/secret keys): R2 → **Manage R2 API Tokens** → **Create API token**:
   - Permissions: **Object Read & Write**.
   - Scope: **Apply to specific buckets only → `lolita-laundry`** (least privilege).
   - Create → it shows **Access Key ID** and **Secret Access Key** **once** — copy both now.
   - `R2_ACCESS_KEY` = Access Key ID, `R2_SECRET_KEY` = Secret Access Key.

> We use the AWS S3 SDK v2 with `path-style-access: true` and `region: auto` (already set in prod config) — no extra
> CORS setup needed because the backend signs the URLs and the browser only fetches short-lived pre-signed links.

---

## 3. Auth0 — authentication → `issuer-uri`, `AUTH0_AUDIENCE`, SPA client-id, the users

Logs in Lolita staff and drivers (clients use tokenized public links, no account). Free tier: **25,000 monthly active
users** — vastly more than our ~5.

> **Single tenant for everything (2026-06-13).** The Auth0 free plan now allows only **one tenant**, so the old
> auto-generated `dev-…` default tenant was **replaced** by a purpose-named tenant — **`lolita-laundry.jp.auth0.com`**
> — that serves **both** local dev (authdev profile) and production (prod profile). All configs already point at it.
> Because it's shared, its SPA app's Allowed Callback / Logout / Web Origin URLs must include **both**
> `http://localhost:5173` and the Vercel production URL.

1. Sign up: <https://auth0.com/signup>. Choose **Region** closest to you and an account/tenant.
2. The current tenant is **`lolita-laundry.jp.auth0.com`** (Japan region). One tenant covers dev + prod — there is no
   separate dev tenant.
3. **Create the API** (this defines the _audience_ the backend validates):
   - **Applications → APIs → Create API**.
   - Name: `Lolita Laundry API`. **Identifier**: `https://api.lolita-laundry` (any URI string — it does not need to
     resolve, but it must match exactly). Signing alg: **RS256**.
   - → This Identifier is **`AUTH0_AUDIENCE`** on the VM. The tenant domain (e.g.
     `https://lolita-laundry-prod.us.auth0.com/`) is the **`issuer-uri`** in `application-prod.yaml` (update it if you
     made a prod tenant).
4. **Create the SPA application** (the React frontend):
   - **Applications → Applications → Create Application** → **Single Page Web Applications**.
   - In its **Settings**, set (using the Vercel URL from step 4):
     - **Allowed Callback URLs**: `https://lolita-laundry.vercel.app, http://localhost:5173`
     - **Allowed Logout URLs**: `https://lolita-laundry.vercel.app, http://localhost:5173`
     - **Allowed Web Origins**: `https://lolita-laundry.vercel.app, http://localhost:5173`
   - Copy the **Client ID** and the **Domain** — the frontend needs them (step 4 env vars).
5. **Enable the login connections** (Authentication → connections), then **brand the login page**:
   - **Database** → keep **Username-Password-Authentication** enabled (email+password accounts).
   - **Social → Google** → enable the **google-oauth2** connection (use Auth0's dev keys for testing; for production
     create your own Google OAuth client). Enable it for the SPA application.
   - **Branding → Universal Login** → upload the Lolita logo, set the primary color (logo navy `#001f4d`), optional
     background. Optionally set a **Custom Domain** (e.g. `login.lolita-laundry…`) and point `VITE_AUTH0_DOMAIN` +
     backend `issuer-uri` at it. (We use the branded Universal Login, not a custom in-app form — Google social login
     needs the redirect flow.)
6. **Provisioning is self-service** — there is **no manual `sub` paste** for normal users and **no Auth0 Management API**:
   - A new staff member just logs in (Google or email+password). On first login the app queues them under **Pengguna →
     Permintaan Akses**; a **SUPER_ADMIN approves** the request and assigns a role. Done.
   - **Bootstrap the first SUPER_ADMIN** (chicken-and-egg — nobody can approve the first admin): have that person log in
     once (creates a `pending_users` row), then promote them directly via Neon SQL — `INSERT` their `auth0_sub` into
     `users` with `role='SUPER_ADMIN'` and delete the matching `pending_users` row (or just insert the `users` row before
     they log in). After that, all further users are approved in-app.
   - The manual **Create User** (Database connection) + paste-`sub` path on **Pengguna** still works as a fallback for
     dashboard-created accounts, but is no longer the primary flow.

> The app reads the caller's role from `GET /api/me`, resolved from its own `users` row keyed by `auth0_sub` — the JWT
> need not carry a role claim, so **no Auth0 Action/Rule is required**.

---

## 4. Vercel — frontend hosting → `lolita-laundry.vercel.app`

Auto-builds and serves the React app, and gives us the free MVP domain.

1. Sign up: <https://vercel.com/signup> → **Continue with GitHub** (so it can import the repo).
2. **Add New… → Project** → import this repo.
   - **Root Directory**: `frontend`
   - **Framework Preset**: **Vite** (auto-detected).
   - Build command `npm run build`, output `dist` (defaults are correct).
3. **Project name** `lolita-laundry` → gives the domain **`https://lolita-laundry.vercel.app`** (confirm it's free; if
   taken, pick a variant and use it consistently in the Auth0 callback URLs above and the backend CORS allow-list).
4. **Environment Variables** (Project → Settings → Environment Variables) — these are the exact names from
   `frontend/.env.example`:
   - `VITE_AUTH_MOCK` = **`false`** (must be false in prod — `true` bypasses Auth0 entirely; it's only for local dev)
   - `VITE_API_BASE_URL` = the backend's public URL (your Caddy HTTPS domain on the Sumopod VPS, step 5)
   - `VITE_AUTH0_DOMAIN` = the Auth0 tenant domain, e.g. `lolita-laundry-prod.us.auth0.com` (no `https://`)
   - `VITE_AUTH0_CLIENT_ID` = the SPA Client ID (step 3)
   - `VITE_AUTH0_AUDIENCE` = `https://api.lolita-laundry` (must equal the Auth0 API Identifier)
5. Every push to `main` now auto-deploys the frontend. No GitHub Action needed for the frontend (the backend CD Action
   handles the VM only).

---

## 5. Sumopod VPS — the host that runs Spring Boot + Caddy

Hosts the backend JAR (systemd service) behind Caddy (auto-HTTPS). **Already provisioned** — a Sumopod VPS running
**Ubuntu 24.04 LTS (x86_64)** at **`43.129.43.205`**, SSH user `ubuntu`. (We picked a small paid Sumopod VPS over
Oracle's free ARM tier because Oracle's free ARM is chronically "out of capacity" and the sign-up needs a card hold —
predictability won.)

1. **SSH in:** `ssh ubuntu@43.129.43.205`. The VPS currently uses **password** auth — first thing, harden it: add your
   SSH public key (`ssh-keygen -t ed25519` locally, then `ssh-copy-id`), then disable password login in
   `/etc/ssh/sshd_config` (`PasswordAuthentication no`) once key login works.
2. **Firewall:** enable `ufw` and allow only **22 / 80 / 443**:
   ```bash
   sudo ufw allow 22 && sudo ufw allow 80 && sudo ufw allow 443 && sudo ufw enable
   ```
   (Spring Boot stays on `:8080` bound to localhost; Caddy fronts it on 443.)
3. **DNS:** the frontend is on `lolita-laundry.vercel.app` (Vercel-managed, nothing to do). The **backend** needs a
   hostname for Caddy's Let's Encrypt cert — point a domain's **A record** at `43.129.43.205` (or use a free dynamic-DNS
   hostname). Set that hostname as `VITE_API_BASE_URL` in Vercel (step 4).
4. **Then deploy** per **[[Deployment]]**: install JDK 25 + Caddy, add the systemd service, set the **environment
   variables** from steps 1–3 (`DB_URL/USERNAME/PASSWORD`, `AUTH0_AUDIENCE`, `R2_ACCESS_KEY/SECRET_KEY`; the R2 endpoint
   is already in `application-prod.yaml`), run with `SPRING_PROFILES_ACTIVE=prod`, and add the GitHub Actions CD secrets
   (`DEPLOY_HOST` / `DEPLOY_USER` / `DEPLOY_SSH_KEY`) so merges to `main` restart the service.

---

## Final checklist before flipping go-live

- [x] Neon project up (`ap-southeast-1`); `DB_URL/USERNAME/PASSWORD` captured.
- [x] R2 bucket `lolita-laundry` created; access/secret keys + account-ID endpoint captured; `application-prod.yaml`
      endpoint filled (`2a48f3351e414c179868bf5ef6ca0a50`).
- [x] Auth0 API (audience `https://api.lolita-laundry.com`) + SPA app created on the **single tenant
      `lolita-laundry.jp.auth0.com`** (dev + prod; free plan = one tenant); `issuer-uri` + `VITE_AUTH0_*` updated to match.
      Users now self-register + are approved in-app (no pre-noted `auth0_sub`s). **Remaining:** enable Google + database
      connections, add the Vercel + Sumopod URLs to the SPA Allowed Callback/Logout/Web Origins, and bootstrap the first
      SUPER_ADMIN via Neon SQL after their first login.
- [ ] Vercel project deployed at `lolita-laundry.vercel.app` with the `VITE_*` env vars.
- [ ] Sumopod VPS (Ubuntu 24.04, `43.129.43.205`) hardened (SSH key, `ufw` 22/80/443), JDK 25 + Caddy installed, prod
      env vars set, `SPRING_PROFILES_ACTIVE=prod`, boots clean (Flyway V1–V11 apply, `ddl-auto: validate` passes).
- [ ] First OWNER row seeded so you can reach **Pengguna** and register everyone else.
- [ ] Real data entered **manually via the app UI** by the owner (clients, departments, items, price list) — CSV bulk-seed ruled out.
- [ ] Smoke test the live app: public order form → staff status flow → driver delivery → billing PDF.

---

_See **[[Deployment]]** for the on-VM install + systemd + Caddy + GitHub Actions CD detail,
and **[[Development-Setup]]**
for the local Docker-Compose equivalents of these services. **Security is chosen by Spring profile, not a property:**
the `dev` profile activates `DevSecurityConfig` (permit-all, no JWT — for local work before users exist); the `prod`
profile activates `SecurityConfig` (Auth0 JWT required). So running the VM with **`SPRING_PROFILES_ACTIVE=prod`** is
what enforces real auth — there is no "disable" flag to worry about, just never run prod under the `dev` profile._
