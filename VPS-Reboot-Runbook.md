# VPS Reboot Runbook

How to safely reboot the Sumopod VPS (`ubuntu@43.129.43.205`) that runs the Lolita Laundry backend.

## Why a reboot is low-risk here

- **The database now lives ON the VPS** (self-hosted PostgreSQL 17 at `localhost:5432`, since 2026-07-20 — it
  used to be external Neon). A reboot is still safe: Postgres data is persisted on disk (`/var/lib/postgresql`)
  and the `postgresql` systemd service is **`enabled`**, so it auto-starts on boot; nothing is lost. But the old
  "nothing on the VPS holds primary data" reasoning no longer applies — **primary data is on this box now**, which
  is why nightly off-box backups (`ops/backup-db.sh` → R2) matter. Storage (R2) remains external.
- Both the app (`lolita-laundry`) **and** `postgresql` run as **systemd services** that are `enabled`
  (`Restart=on-failure` on the app), so they **auto-start on boot** and self-heal a transient startup failure.
  The app depends on Postgres being up; on boot both start and the app's Hikari pool connects once PG is ready.
- The prod price seed (`/opt/lolita-laundry/prod-seed/R__prod_price_seed.sql`) is on disk (survives reboot)
  and Flyway's repeatable migration is **idempotent** (`ON CONFLICT DO NOTHING`) — re-scanning it on boot
  never duplicates data.
- A reboot is typically only needed to apply a kernel/library update (`*** System restart required ***`).
  Do it in a quiet maintenance window; it's independent of code deploys.

---

## 1. Pre-reboot checks

Confirm both services will come back on their own:

```bash
systemctl is-enabled lolita-laundry   # want: enabled
systemctl is-enabled postgresql       # want: enabled  (the DB is on the VPS now — must auto-start)
systemctl is-enabled caddy            # want: enabled
```

If any says `disabled`, enable it **before** rebooting:

```bash
sudo systemctl enable lolita-laundry postgresql caddy
```

(Optional) Make sure no deploy is mid-flight — check there's no `app.jar.new` being written and that the
GitHub Actions _Backend Deploy_ run isn't currently running.

---

## 2. Reboot

systemd stops the app cleanly (SIGTERM → Spring Boot graceful shutdown); no need to stop it manually.

```bash
sudo reboot
```

The SSH session will drop — expected. Wait ~30–60 seconds before reconnecting.

---

## 3. Post-reboot verification

```bash
ssh ubuntu@43.129.43.205

systemctl is-active postgresql        # want: active  (DB must be up before the app can connect)
systemctl is-active lolita-laundry    # want: active
systemctl is-active caddy             # want: active
sudo journalctl -u lolita-laundry -n 30 --no-pager   # confirm clean startup, no Flyway errors
```

App + proxy respond:

```bash
curl -sI https://<your-domain> | head -1     # want: HTTP/2 200 (or your login redirect)
```

Data intact (read-only, against the **local** Postgres on the VPS):

```bash
sudo -u postgres psql -d lolita_laundry -c "SELECT count(*) FROM client_price_lists;"   -- 427 as of migration
sudo -u postgres psql -d lolita_laundry -c "SELECT count(*) FROM item_master;"          -- 68 as of migration
```

The `*** System restart required ***` banner clears after boot.

---

## Encrypted backups & restore

Primary data now lives on this box, so the off-box copy is the disaster-recovery crown jewel. Nightly
`ops/backup-db.sh` (cron `30 2 * * *`, deployed at `/home/ubuntu/lolita-laundry/backup-db.sh`) writes a **plaintext**
`pg_dump` to local disk (`/home/ubuntu/backups/`) and an **`age`-encrypted** copy to Cloudflare R2
(`s3://lolita-laundry/db-backups/lolita_YYYYMMDD.dump.gz.age`). The local copy stays plaintext by design — the VPS itself
is the trust boundary — while the R2 copy is encrypted so a leaked R2 key alone can't read it.

### Key management (read this first)

- The keypair was made once with `age-keygen`. The **public** key (`age1…`) lives in `.env.prod` as `AGE_RECIPIENT=…`.
- The **private** key is stored **off the VPS** (owner's password manager + a local copy, e.g.
  `C:\Users\<you>\lolita-backup-key.txt`). It is the only thing that can decrypt R2 backups.
- ⚠️ **Lose the private key → every encrypted R2 backup is unrecoverable.** Steal it *and* an R2 key → full breach.
  Treat it like the DB password.
- Fail-closed: if `AGE_RECIPIENT` is unset or `age` isn't installed, the script **skips the R2 upload entirely** (it
  never pushes an unencrypted dump off-box); the local plaintext copy is still written. So after any `.env.prod` rebuild,
  re-check `sudo grep AGE_RECIPIENT /home/ubuntu/lolita-laundry/.env.prod` and `command -v age`.

### Confirm backups are running (on the VPS)

```bash
ENV_FILE=/home/ubuntu/lolita-laundry/.env.prod
R2_ACCESS_KEY="$(sudo grep '^R2_ACCESS_KEY=' "$ENV_FILE" | cut -d= -f2-)"
R2_SECRET_KEY="$(sudo grep '^R2_SECRET_KEY=' "$ENV_FILE" | cut -d= -f2-)"
AWS_ACCESS_KEY_ID="$R2_ACCESS_KEY" AWS_SECRET_ACCESS_KEY="$R2_SECRET_KEY" AWS_DEFAULT_REGION=auto \
  aws s3 ls s3://lolita-laundry/db-backups/ \
  --endpoint-url https://2a48f3351e414c179868bf5ef6ca0a50.r2.cloudflarestorage.com
```

Every object should end in `.dump.gz.age`. If a bare `.dump.gz` (no `.age`) ever appears — e.g. a run before encryption
was configured — delete it (`aws s3 rm …`): the pruner only manages `.age` files and won't clean plaintext up.

### Restore from an R2 backup (needs the off-box private key)

Run on a machine that has the **private key** and Docker/psql — e.g. the owner's Windows dev box. `<acct>` is the R2
account in the endpoint URL above.

```bash
# 1. download the encrypted backup
aws s3 cp s3://lolita-laundry/db-backups/lolita_YYYYMMDD.dump.gz.age . \
  --endpoint-url https://2a48f3351e414c179868bf5ef6ca0a50.r2.cloudflarestorage.com

# 2. decrypt → gunzip → restore into a SCRATCH DB first (never straight over a live DB)
docker exec lolita-postgres createdb -U lolita lolita_restore_test
age -d -i /path/to/lolita-backup-key.txt lolita_YYYYMMDD.dump.gz.age | gunzip | \
  docker exec -i lolita-postgres pg_restore --no-owner --no-acl -U lolita -d lolita_restore_test

# 3. sanity-check, then delete the decrypted temp/scratch when done
docker exec lolita-postgres psql -U lolita -d lolita_restore_test -c "select count(*) from orders;"
docker exec lolita-postgres dropdb --if-exists -U lolita lolita_restore_test
```

For a real disaster recovery onto the VPS, restore into a fresh DB there and cut the app over once verified — never
`pg_restore` directly onto the live `lolita_laundry`. **A backup you have never test-restored is not a backup** — do a
scratch restore periodically (last verified end-to-end 2026-07-20: decrypt + restore, 0 errors).

> Windows note: if `age` isn't on PATH after `winget install FiloSottile.age`, the binary is at
> `C:\Users\<you>\AppData\Local\Microsoft\WinGet\Packages\FiloSottile.age_*\age\age.exe` — call it by full path.

---

## Troubleshooting

| Symptom                                  | Check / fix                                                                                                                                                              |
| ---------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `lolita-laundry` shows `failed`          | `sudo journalctl -u lolita-laundry -n 50 --no-pager`. Usually it started before `postgresql` was ready → `sudo systemctl restart lolita-laundry` once `systemctl is-active postgresql` is `active`. |
| `postgresql` not `active` after boot     | `sudo systemctl status postgresql`; ensure it's `enabled` (`sudo systemctl enable --now postgresql`). The app can't start without it.                                    |
| Service didn't auto-start                | It was likely not `enabled`: `sudo systemctl enable --now lolita-laundry postgresql`.                                                                                    |
| HTTPS not responding but app is `active` | Check Caddy: `systemctl is-active caddy`, `sudo journalctl -u caddy -n 50 --no-pager`.                                                                                   |
| Prices/items show 0 after boot           | Seed path/permissions issue, unrelated to reboot — see **Deployment → Production Data Seed**. The file must be readable by `ubuntu` at `/opt/lolita-laundry/prod-seed/`. |

---

_Related: [[Deployment]] (systemd unit, CI/CD, production data seed)._
