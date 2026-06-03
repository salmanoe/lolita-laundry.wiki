# Development Setup

## Prerequisites

- Docker Desktop with WSL2 (Windows)
- Eclipse Temurin JDK 25
- Node.js 22+
- IntelliJ IDEA (recommended for Spring Boot + Gradle Kotlin DSL)

---

## Start Backing Services

Spring Boot and React run natively on your machine. Docker Compose provides PostgreSQL and MinIO (local S3/R2
replacement).

```bash
cd lolita-laundry
docker compose up -d
```

Services started:

| Service        | URL                     | Credentials                                    |
| -------------- | ----------------------- | ---------------------------------------------- |
| PostgreSQL     | `localhost:5432`        | `lolita` / `lolita_dev` / db: `lolita_laundry` |
| MinIO (S3 API) | `localhost:9000`        | `minioadmin` / `minioadmin`                    |
| MinIO Console  | `http://localhost:9001` | `minioadmin` / `minioadmin`                    |

MinIO bucket `lolita-laundry` is created automatically on first start.

---

## Run Backend

```bash
cd backend
./gradlew bootRun
```

Spring Boot starts on `http://localhost:8080` with the `dev` profile active by default.

`application-dev.yaml` points to:

- PostgreSQL → `localhost:5432`
- MinIO → `localhost:9000` (S3-compatible, path-style access)
- Security → **open** (`DevSecurityConfig`, permits all requests — no JWT enforced)

### Dev seed data

Under the `dev` and `authdev` profiles, Flyway also runs `classpath:db/seed/R__dev_seed.sql`
(added to `spring.flyway.locations`), which inserts the 8 real clients, a representative
item catalogue, PBS's 3 departments, and one `OWNER` user for local auth testing. It is
idempotent (`ON CONFLICT DO NOTHING`) and **never runs under `prod`** (prod uses only
`classpath:db/migration`).

---

## Run Frontend

```bash
cd frontend
npm install
npm run dev
```

React starts on `http://localhost:5173`.

---

## Spring Profiles

| Profile         | Database                           | Storage                       | Security                                  | When                                |
| --------------- | ---------------------------------- | ----------------------------- | ----------------------------------------- | ----------------------------------- |
| `dev`           | Docker PostgreSQL `localhost:5432` | Docker MinIO `localhost:9000` | **Open** (`DevSecurityConfig`)            | Day-to-day local development (set by `bootRun`) |
| `authdev`       | Docker PostgreSQL `localhost:5432` | Docker MinIO `localhost:9000` | **Auth0 JWT enforced** (`SecurityConfig`) | Testing the real auth chain locally |
| `prod`          | Self-hosted PostgreSQL 17 on the VPS (`localhost:5432`, via `DB_URL`) | Cloudflare R2       | Auth0 JWT enforced                        | Sumopod VPS (Ubuntu 24.04, x86_64)  |

Security is selected purely by profile name: `dev` activates `DevSecurityConfig`
(`@Profile("dev")`); every other profile activates `SecurityConfig` (`@Profile("!dev")`).
There is **no** property toggle (`app.security.disabled` was removed).

**The packaged JAR has NO default active profile — a deliberate fail-closed choice.** With no
profile, `SecurityConfig` is active but can't build a `JwtDecoder` (no `issuer-uri` outside the
prod profile), so the app refuses to boot rather than serve the API unauthenticated. So: local dev
is opted into `dev` by the Gradle `bootRun` task (no env var needed); production **must** set
`SPRING_PROFILES_ACTIVE=prod`; tests pin `test` via their own classpath config. `DevSecurityConfig`
also logs a loud WARN banner whenever its permit-all chain is wired.

Switch profile: `./gradlew bootRun -Pprofile=authdev` (or `SPRING_PROFILES_ACTIVE=authdev ./gradlew bootRun`)
locally, or set `SPRING_PROFILES_ACTIVE=prod` on the Sumopod VPS.

---

## Auth0

Auth0 issues JWT access tokens; Spring Boot only validates them (via JWKS) — no token is
generated in the app. **Roles are NOT carried in the JWT.** The token only proves identity
(the `sub` claim); `Auth0JwtAuthenticationConverter` then looks `sub` up in our `users`
table and grants `ROLE_OWNER` / `ROLE_STAFF` from the `role` column. A logged-in user with
no matching `users` row authenticates but has no authorities (every `/api/**` route is
denied until an OWNER provisions them).

**Auth flow:**

```
React → Auth0 Universal Login → Auth0 issues JWT (aud = API identifier)
      → React sends Authorization: Bearer <token>
      → Spring validates signature/issuer/audience via JWKS
      → converter loads role from users table by sub
```

### Tenant (single tenant — used for both dev and prod)

| Item                      | Value                                                               |
| ------------------------- | ------------------------------------------------------------------- |
| Domain / issuer           | `lolita-laundry.jp.auth0.com`                                       |
| SPA Client ID             | `GHnUrEscLVwv5UtkxLhjKX1EiDmd7N7t`                                  |
| API identifier (audience) | `https://api.lolita-laundry.com`                                    |
| Client **secret**         | unused — SPA uses PKCE, backend uses JWKS. Keep it out of the repo. |

The free plan allows only **one tenant**, so this single tenant serves both local dev (authdev
profile) and production (prod profile). The SPA application's Allowed Callback / Logout / Web Origin
URLs must therefore include **both** `http://localhost:5173` **and** the Vercel production URL.

### Frontend config

Real values live in `frontend/.env.local` (gitignored). `.env.example` is the template:

```
VITE_AUTH_MOCK=false
VITE_AUTH0_DOMAIN=lolita-laundry.jp.auth0.com
VITE_AUTH0_CLIENT_ID=GHnUrEscLVwv5UtkxLhjKX1EiDmd7N7t
VITE_AUTH0_AUDIENCE=https://api.lolita-laundry.com
```

Set `VITE_AUTH_MOCK=true` to bypass Auth0 entirely (works only against the open `dev`
backend) — useful for pure UI work.

### Backend config & local testing

- `dev` profile: security open, JWT ignored — no Auth0 needed.
- `authdev` profile: validates JWTs against the tenant above and enforces roles. The dev
  seed provisions one `OWNER` (`auth0|6a20cc8b4ae1221e278dacaa`). Run with
  `SPRING_PROFILES_ACTIVE=authdev ./gradlew bootRun`, then log in at `localhost:5173`.
- `prod` profile: `issuer-uri` set in `application-prod.yaml`; audience comes from the
  `AUTH0_AUDIENCE` env var. The **first OWNER must be inserted manually** (no seed in prod) —
  `INSERT INTO users (auth0_sub, full_name, role) VALUES ('<your-sub>', '<name>', 'OWNER');`

---

## Module Verification

Run Spring Modulith boundary tests:

```bash
./gradlew test
```

`ApplicationModuleTest` runs automatically and fails the build if any module imports another module's internals.

---

## Stopping Services

```bash
docker compose down        # stop containers, keep data
docker compose down -v     # stop containers, wipe data (fresh start)
```
