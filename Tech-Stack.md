# Tech Stack

## Backend

| Layer         | Choice                              | Notes                                                                                                                                                                                                                                                                                                                                                                                       |
| ------------- | ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Framework     | Spring Boot 4.0.x                   | Latest stable as of June 2026                                                                                                                                                                                                                                                                                                                                                               |
| Architecture  | Spring Modulith + Hexagonal         | Modular monolith, enforced boundaries                                                                                                                                                                                                                                                                                                                                                       |
| JDK           | Eclipse Temurin 25                  | Standard OpenJDK, official ARM64 builds                                                                                                                                                                                                                                                                                                                                                     |
| Build         | Gradle Kotlin DSL                   | Type-safe, full IDE autocomplete                                                                                                                                                                                                                                                                                                                                                            |
| Auth          | Auth0                               | Auth0 issues JWT access tokens; Spring validates them via `spring-boot-starter-oauth2-resource-server` (JWKS). No custom token generation. Login uses the **branded Auth0 Universal Login** (Google social + email/password) — a custom in-app login form is ruled out (Google needs the redirect flow). Provisioning is **self-register → SUPER_ADMIN approve** (no Auth0 Management API). **Tokens:** SPA uses refresh tokens with tenant **Refresh Token Rotation + reuse detection** (see [[Deployment]] for values); revoke is via short access-token TTL + a per-request `User.isActive` check (deactivated → 403 `account_deactivated`, no server-side deny-list); **logout is federated** (ends the Google IdP session too). |
| ORM           | Spring Data JPA + Hibernate         | Standard Spring Boot JPA setup                                                                                                                                                                                                                                                                                                                                                              |
| Migrations    | Flyway                              | `flyway-database-postgresql`                                                                                                                                                                                                                                                                                                                                                                |
| PDF           | JasperReports 7.x                   | Reports built **programmatically** via the `JasperDesign` API (not `.jrxml`) — JR7's template loader rejected hand-authored classic templates. Deps: `jasperreports` + `jasperreports-pdf` + `jasperreports-jdt`.                                                                                                                                                                           |
| Excel export  | Apache POI                          | For report exports                                                                                                                                                                                                                                                                                                                                                                          |
| Rate limiting | Bucket4j                            | Public order form endpoint                                                                                                                                                                                                                                                                                                                                                                  |
| Validation    | Spring Validation (Bean Validation) |                                                                                                                                                                                                                                                                                                                                                                                             |

## Frontend

| Layer        | Choice                   | Notes                                                          |
| ------------ | ------------------------ | -------------------------------------------------------------- |
| Framework    | React 19 + Vite          | Latest stable                                                  |
| Hosting      | Vercel (free tier)       | Auto-deploys from GitHub on push to `main`                     |
| Server state | TanStack Query           | Caching, loading/error states                                  |
| Forms        | React Hook Form          | Order input (dynamic item rows)                                |
| Charts       | Recharts                 | Analytical dashboard (Phase 5); lazy-loaded into its own chunk |
| Styling      | Tailwind CSS + shadcn/ui |                                                                |

## Infrastructure

| Component    | Choice                      | Notes                                          |
| ------------ | --------------------------- | ---------------------------------------------- |
| Compute      | Sumopod VPS                 | Ubuntu 24.04 LTS, x86_64 (Indonesian provider) |
| Database     | Self-hosted PostgreSQL 17   | On the Sumopod VPS (`localhost:5432`); was Neon.tech until 2026-07-20 |
| File storage | Cloudflare R2               | 10GB free, S3-compatible                       |
| Proxy        | Caddy                       | Auto HTTPS via Let's Encrypt                   |
| CI/CD        | GitHub Actions              | Test on PR, deploy on merge to `main`          |
| Domain (MVP) | `lolita-laundry.vercel.app` | Register `lolita.co.id` for production         |

## Dev Environment

| Component    | Dev                                            | Production        |
| ------------ | ---------------------------------------------- | ----------------- |
| Database     | Docker `postgres:17-alpine` → `localhost:5432` | Self-hosted PostgreSQL 17 on the VPS (`localhost:5432`) |
| File storage | Docker `minio/minio` → `localhost:9000`        | Cloudflare R2     |
| Auth         | Auth0 `lolita-laundry.jp.auth0.com`            | same tenant (free plan = 1 tenant for dev + prod) |

---

## Ruled Out — Do Not Revisit

| Option                               | Reason                                                                                |
| ------------------------------------ | ------------------------------------------------------------------------------------- |
| GraalVM / Native Image               | No memory pressure; PDF/Hibernate friction; slow builds                               |
| Microservices                        | One VM, one developer, five users                                                     |
| Kubernetes                           | Same as above                                                                         |
| Supabase                             | Pauses after 1 week inactivity                                                        |
| ~~Self-hosted PostgreSQL on the app VM~~ | **REVERSED 2026-07-20** — prod DB is now self-hosted PG17 on the VPS. Neon's free tier (100 CU-hrs/mo compute) couldn't sustain daily use and took prod down; self-hosting is quota-free + flat-cost. See Deployment / Decisions-Log. |
| Neon.tech managed PostgreSQL (prod)  | Ruled out 2026-07-20 — free tier undersized for daily use; self-hosting on the already-paid VPS is cheaper/quota-free |
| Oracle Cloud Always Free ARM (host)  | Switched to a Sumopod VPS at go-live — Oracle's ARM "out of capacity" + card friction |
| MinIO in production                  | Cloudflare R2 is sufficient                                                           |
| Custom JWT                           | Auth0 handles it                                                                      |
| Vanilla JS / Thymeleaf frontend      | React 19 + Vite confirmed                                                             |
| Full monolith (no module boundaries) | Packages tangle over time                                                             |
| Vertical slice architecture          | Entity-centric domain fits hexagonal better                                           |
