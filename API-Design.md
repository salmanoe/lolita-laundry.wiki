# API Design

Base URL (production): the Sumopod VPS Caddy HTTPS domain (or its public IP `43.129.43.205`).

> **⚠️ Updated 2026-06-12 — role rework + in-house order entry.** Roles: `SUPER_ADMIN` / `FINANCE_STAFF` /
> `DAILY_STAFF`. The **`/public/**`order endpoints were removed.** New/changed:`GET /api/clients/options`(DAILY_STAFF-readable hotel dropdown) and`GET /api/orders/form?clientId=`(authenticated order-form payload) feed`POST /api/orders`. Order reads/create allow DAILY_STAFF; order mutations + billing/reports/dashboard are
FINANCE_STAFF/SUPER_ADMIN; analytics, client CRUD, PDF regen, and all config screens are SUPER_ADMIN only. Delivery
endpoints (`/api/deliveries`) are DAILY_STAFF/SUPER_ADMIN. Per-endpoint role notes below may still say OWNER/STAFF —
read them as FINANCE_STAFF (and OWNER-only → SUPER_ADMIN). Canonical: `ARCHITECTURE.md` §6.

---

## Public Endpoints (No Auth)

These endpoints serve the tokenized client order form. No JWT required.

```
GET    /public/order-form/{token}    ← client name/code, perDepartment, treatmentAvailable,
                                        active departments, and ONLY the client's priced items
                                        (Daftar Harga) — name + unitName + departmentId
                                        (items grouped by department for PER_DEPARTMENT clients).
                                        Prices are NOT exposed (hotel staff submit qty, not price).
POST   /public/orders/{token}        ← submit order; returns the created order (201)
```

`POST` body: `{ submittedByName (required), treatment (bool), notes?, items: [{ itemId, quantity }] }`.
No `departmentId` (V9) — each item's department comes from the client's item→department mapping; the server resolves it
per line. Same server-side pricing/treatment rules as the authenticated create endpoint.

Rate-limited via Bucket4j — in-memory per-IP token bucket (20 requests/minute) on `/public/**`,
returns `429` with a Problem Detail body when exceeded.

---

## Authenticated Endpoints (Auth0 JWT Required)

### Auth

```
# Login and logout handled by Auth0 — no /api/auth/* endpoints needed
```

### Clients

```
GET    /api/clients?page=0&size=10&sort=name&direction=asc   ← paged (see Page shape below)
POST   /api/clients
GET    /api/clients/{id}
PUT    /api/clients/{id}
POST   /api/clients/{id}/rotate-token      ← invalidates old order link
GET    /api/clients/{id}/departments
POST   /api/clients/{id}/departments
PUT    /api/clients/{id}/departments/{deptId}
GET    /api/clients/{id}/prices            ← current effective prices (+ each item's departmentId for PER_DEPARTMENT)
POST   /api/clients/{id}/prices            ← set price (new history row) + item→department mapping
                                             (body: itemId, pricePerUnit, effectiveDate?, departmentId?
                                              — departmentId required for PER_DEPARTMENT, rejected for COMBINED)
DELETE /api/clients/{id}/prices/{itemId}   ← OWNER/SUPER_ADMIN — remove an item from the client
                                             (drops all its price-history rows + dept mapping; existing
                                              orders keep their frozen price snapshot)
```

### Items

```
GET    /api/items?page=0&size=10&sort=name&direction=asc&search=     ← SUPER_ADMIN only — paged (backs the Item screen); optional case-insensitive name filter
GET    /api/items/options                                    ← OWNER/STAFF/SUPER_ADMIN — unpaged active items, for dropdowns
POST   /api/items                                            ← SUPER_ADMIN only
PUT    /api/items/{id}                                       ← SUPER_ADMIN only
```

The Item management screen is **SUPER_ADMIN-only**; OWNER/STAFF keep `/options` because order editing and price-setting need to
resolve item names/units. Items reference `unitId` (FK → reference data below), not enum strings. _(Item category was
removed in V9 — item
grouping is the per-client department set in `POST /api/clients/{id}/prices`.)_

### Reference data (Master Data)

Dynamic lookup tables — managed by the SUPER_ADMIN. The **Master Data screen is SUPER_ADMIN-only**, but the
list/`options` reads stay OWNER/STAFF (+ SUPER_ADMIN) because OWNER/STAFF screens (Klien, order editing, price-setting)
resolve type/unit labels from them. Only the mutations are SUPER_ADMIN. Same shape for each:

```
GET    /api/item-units            ← OWNER/STAFF/SUPER_ADMIN   POST /api/item-units   (SUPER_ADMIN)   PUT /api/item-units/{id}   (SUPER_ADMIN)
GET    /api/client-types          ← OWNER/STAFF/SUPER_ADMIN   POST /api/client-types (SUPER_ADMIN)   PUT /api/client-types/{id} (SUPER_ADMIN)
GET    /api/{kind}/options        ← OWNER/STAFF/SUPER_ADMIN — active entries only, for dropdowns
```

_`/api/item-categories` was removed in V9 (item category dropped)._

Entry: `{ id, code, displayName, sortOrder, active }`. `code` is immutable after create
(POST sets it; PUT updates displayName/sortOrder/active). Items reference `unitId`;
clients reference `clientTypeId`. `BillingMode` stays a fixed enum (drives billing logic).

**Paged response shape** (`GET /api/clients`, `GET /api/items`): a framework-free
`Page` — `{ "content": [...], "page": 0, "size": 10, "totalElements": 33, "totalPages": 4 }`.
`page` is 0-based; `size` is capped at 100; `sort` is an entity property (unknown → 400).
The domain ports use a neutral `PageQuery`/`Page` (in the `shared` module); persistence
adapters translate to/from Spring Data's `Pageable`, keeping the domain framework-free.

### Orders (Phase 2 — implemented)

```
GET    /api/orders?clientId=&status=&from=&to=&page=&size=&sort=&direction=
                                          ← paged summary (Page shape); default sort createdAt desc
GET    /api/orders/{id}                    ← full detail incl. line items + total
POST   /api/orders                         ← staff-created order (clientId in body)
PUT    /api/orders/{id}                     ← edit notes/dueDate/items, only while RECEIVED or PROCESSING
                                            (orderDate field honored for SUPER_ADMIN only — data correction; order number frozen,
                                             billing re-homed to the new period, rejected if order already on an ISSUED/PAID bill)
PUT    /api/orders/{id}/items             ← SUPER_ADMIN item correction on a LOCKED order (DONE/DELIVERED); body = [{itemId, quantity}]
                                            (fixes a wrong item after the edit window; re-prices at the frozen order date, keeps the
                                             multiplier, re-syncs billing, re-freezes the invoice if DELIVERED; rejected if CANCELLED
                                             or already on an ISSUED/PAID bill. Open orders use PUT /api/orders/{id}.)
PATCH  /api/orders/{id}/status            ← advance ONE step; DELIVERED is rejected here
POST   /api/orders/{id}/reactivate        ← SUPER_ADMIN undo cancel; restores the pre-cancel status (from history) + re-adds to billing
GET    /api/orders/{id}/history            ← OrderStatusHistory entries (oldest first)
POST   /api/orders/{id}/delivery          ← staff delivery confirm — backend-only fallback, NOT surfaced in UI
                                            (drivers confirm via /api/deliveries; multipart: recipientName, delivererName, notes?, photo required)
GET    /api/orders/{id}/delivery           ← delivery confirmation (404 if not yet delivered; view-only on staff screen)
GET    /api/orders/{id}/delivery/photo-url ← short-lived (15 min) pre-signed URL to view the photo
GET    /api/orders/{id}/invoice[?download=true]  ← per-order invoice: {invoiceNumber, invoiceDate, subtotal, pdfUrl (pre-signed)}
                                            (Phase 3; created/refreshed on demand — live preview from RECEIVED, frozen once DELIVERED; 404 if order cancelled/unknown)
                                            (download=true → pdfUrl carries Content-Disposition: attachment for a reliable mobile "Unduh"; default is inline preview)
```

### User directory (Phase 2 extension)

```
GET    /api/me                            ← current user {id, fullName, role}; 204 if unauthenticated/unprovisioned
POST   /api/me/register                   ← first-login self-register into the pending queue; sub from JWT, {email, fullName} from body; idempotent; 204
```

### User management (Phase 5 — SUPER_ADMIN role only)

```
GET    /api/users                          ← list users (name-sorted) {id, auth0Sub, fullName, role, active, createdAt}
POST   /api/users                          ← register {auth0Sub, fullName, role} (manual fallback); rejects a duplicate auth0Sub (400)
PUT    /api/users/{id}                      ← edit {fullName, role}; auth0_sub immutable; rejects demoting last active SUPER_ADMIN (400)
PATCH  /api/users/{id}/status              ← {active: bool} activate/deactivate; rejects deactivating last active SUPER_ADMIN (400)
GET    /api/users/pending                  ← self-registered logins awaiting approval (oldest-first) {id, auth0Sub, email, fullName, requestedAt}
POST   /api/users/pending/{id}/approve     ← {role} create the users row with this role + clear the pending entry
DELETE /api/users/pending/{id}             ← reject (discard) a pending registration (204)
```

**Provisioning = self-register → approve (no Auth0 Management API).** A new user logs in via the (branded) Auth0
Universal Login — **Google social or email+password**. A Google `sub` does not exist until that first login, so nothing
can be pre-pasted; instead the frontend calls `POST /api/me/register` (the `sub` is taken from the verified JWT, never
the body) which queues a `pending_users` row, and the SUPER_ADMIN approves it with a role under _Permintaan Akses_. The
manual `POST /api/users` path remains as a fallback for accounts created directly in the Auth0 dashboard. The whole
`/api/users` controller is `@PreAuthorize hasRole('SUPER_ADMIN')`; `/api/me/register` only needs an authenticated caller
(the unprovisioned user has no role yet). A last-active-SUPER_ADMIN lock-out guard blocks deactivating or demoting the
only remaining active super admin.

### Driver delivery app (Phase 2 extension — DRIVER role only, price-free, open pool)

```
GET    /api/deliveries                    ← shared open pool: every order not yet DELIVERED, ready (DONE) first
POST   /api/deliveries/{id}/confirm       ← multipart: recipientName, delivererName, notes?, photo (required)
                                            any driver (no ownership check); marks the order DELIVERED
```

There is no assignment — every driver sees the same pool and picks what to deliver. Concurrency is handled by the
`DONE` precondition: a second driver confirming an already-delivered order fails cleanly. The delivering driver is
recorded on the status-history entry.

Both driver endpoints are `@PreAuthorize hasRole('DRIVER')` and carry **no monetary fields** — drivers never see
unit prices, subtotals, totals, or the pricing multiplier. The delivery list returns item names + quantities only.

Order line prices are **resolved server-side** from the client's effective price list at the
order date and snapshotted into `OrderLineItem.priceAtOrder` — the request never sends prices.
`treatment=true` (2× multiplier) is accepted **only for clients with `treatmentEnabled`** (`V20`; PBS has it
on, everyone else opt-in) and rejected otherwise; `GET /api/orders/form` reports it as `treatmentAvailable`. **Department is per line, not per order (V9):** there is no
order-level `departmentId`; for a `PER_DEPARTMENT` client each line's department is resolved server-side from the
client's item→department mapping (creation rejects an unmapped item), so an order may span departments. `DELIVERED` is
reachable only via `POST /{id}/delivery` (which requires a mandatory photo), never via `PATCH /{id}/status`.

### Billing (Phase 3 — OWNER/STAFF/SUPER_ADMIN)

```
GET    /api/billing?clientId=&year=&month= ← monthly billings, newest period first
POST   /api/billing/generate              ← { clientId, year, month } → list of billings (201)
                                            COMBINED: one; PBS: one per department with delivered orders
GET    /api/billing/{id}                  ← billing detail incl. order lines + hasPdf
GET    /api/billing/{id}/pdf[?download=true]  ← { url } short-lived pre-signed PDF URL
                                            (download=true → Content-Disposition: attachment for a reliable mobile "Unduh"; default inline preview)
PATCH  /api/billing/{id}/status           ← { status } advance one step DRAFT → ISSUED → PAID
POST   /api/billing/regenerate-all-pdfs   ← OWNER/SUPER_ADMIN — re-render every billing + invoice PDF (layout-only)
POST   /api/billing/resync/{clientId}?from=  ← SUPER_ADMIN — re-run the order→billing sync for the client's orders
                                             from a date onward (default: start of last month). Needed after changing
                                             a client's billing cycle, since the sync is event-driven. Frozen
                                             (ISSUED/PAID) billings are untouched. → { resyncedOrders }
```

Monthly billing aggregates the period's **DELIVERED** orders (by order date), one line per order. Regenerating a period
**replaces a DRAFT** but is **rejected once ISSUED/PAID** (400). Per-order invoices are **not** created here — they are
created/refreshed on demand by `GET /api/orders/{id}/invoice` (live preview from RECEIVED) and frozen by the
`OrderDeliveredEvent` → billing listener at delivery, idempotently.

### Company profile (Phase 3 — the `settings` module)

```
GET    /api/company-profile               ← SUPER_ADMIN only — the letterhead (backs the Master Data screen)
PUT    /api/company-profile               ← SUPER_ADMIN only — edit the singleton profile
```

The editable company letterhead on every invoice/billing PDF. Reads fall back to built-in defaults
until first saved. Each document freezes the profile it was settled with (order invoice → at delivery; monthly billing →
at ISSUE), so a later edit updates open previews/DRAFTs but never rewrites a settled document.

> Bank-transfer details left this endpoint in **V17** — they are chosen per client now. See below.

### Bank accounts (V17 — the `settings` module)

```
GET    /api/bank-accounts                 ← SUPER_ADMIN only — full accounts incl. transfer details
GET    /api/bank-accounts/options         ← FINANCE_STAFF/SUPER_ADMIN — {id, label, defaultAccount, active}
POST   /api/bank-accounts                 ← SUPER_ADMIN only — create (the first account becomes the default)
PUT    /api/bank-accounts/{id}            ← SUPER_ADMIN only — edit label + transfer details
POST   /api/bank-accounts/{id}/default    ← SUPER_ADMIN only — promote to default, clearing the previous one
PATCH  /api/bank-accounts/{id}/status     ← SUPER_ADMIN only — { active } — deactivating the default is rejected (400)
```

The company's bank accounts, printed in the transfer block of a monthly billing INVOICE. `/options` is deliberately
label-only and readable by FINANCE_STAFF, because the client screens render and pick a client's account — the same
reasoning that keeps `/api/item-units` and `/api/client-types` readable. Inactive accounts are included in `/options`
so an existing assignment still shows a name; filter on `active` when building a picker.

A client's assignment rides on the existing client endpoints: `POST`/`PUT /api/clients/{id}` accept a nullable
`bankAccountId`, and `ClientResponse` returns it. **Null = bill to the default account.** An explicit id that does not
exist → `404`; one that is inactive → `400`.

The same endpoints carry `treatmentEnabled` (`V20`): `POST` treats null as `false`, `PUT` treats null as "leave
unchanged", and `ClientResponse` returns it. It gates Treatment (×2) on that client's orders.

### Reports & Dashboard (Phase 4 — the `report` module)

```
GET    /api/dashboard/summary                ← STAFF/SUPER_ADMIN (NOT OWNER) — orders today, in-progress, ready-for-delivery, revenue this month
GET    /api/dashboard/analytics?from=&to=    ← OWNER/SUPER_ADMIN (NOT STAFF) — range KPIs (totalRevenue/totalOrders/avgOrderValue/bestMonth),
                                               ranked hotels[], months[] (revenue + per-hotel slices + partial flag)
GET    /api/reports/daily?date=              ← per-client order counts + totals for a day (default: today)
GET    /api/reports/monthly?year=&month=     ← per-client totals for a month (default: current month) + grand total
GET    /api/reports/hotel/{id}?from=&to=     ← one client's billable orders + per-item breakdown over a range
```

Read-only aggregates served by the `report` module (reads `order::api` + `client::api` through its own gateways).
**Money basis = billable orders by order date** — every non-CANCELLED order whose order date falls in the period
(multiplier-inclusive), **not** coupled to billing status. The analytical dashboard (OWNER/SUPER_ADMIN) is composed
in `ReportService.analytics()` from the same `billableByClient`/`billableRevenue` gateway (one call per month) — no
order-module change; the React view renders it with Recharts (lazy-loaded). Reports themselves are
OWNER/STAFF/SUPER_ADMIN; the dashboard `/summary` and `/analytics` are split by role (see Role Access).

**Excel export (Phase 5):** each Reports tab has an _Unduh Excel_ button → `GET /api/reports/daily/export?date=`,
`GET /api/reports/monthly/export?year=&month=`, `GET /api/reports/hotel/{id}/export?from=&to=` (OWNER/STAFF/SUPER_ADMIN),
streaming an `.xlsx` (`Content-Disposition: attachment`, generated on the fly via Apache POI, not stored in R2).

---

## Role Access

| Endpoint group                                                                              | SUPER_ADMIN | OWNER | STAFF     | DRIVER |
| ------------------------------------------------------------------------------------------- | ----------- | ----- | --------- | ------ |
| Client management                                                                           | ✓           | ✓     | ✗         | ✗      |
| Item management (Item screen — `GET /api/items`, POST, PUT)                                 | ✓           | ✗     | ✗         | ✗      |
| Master Data (reference-data mutations + `GET`/`PUT /api/company-profile`)                   | ✓           | ✗     | ✗         | ✗      |
| Reference-data reads (`GET /api/item-units`, `/client-types`, `/items/options`) — dropdowns | ✓           | ✓     | ✓         | ✗      |
| Price management                                                                            | ✓           | ✓     | ✗         | ✗      |
| Order list & detail                                                                         | ✓           | ✓     | ✓         | ✗      |
| Order status update                                                                         | ✓           | ✓     | ✓         | ✗      |
| Undo cancel (`POST /orders/{id}/reactivate`)                                                | ✓           | ✗     | ✗         | ✗      |
| Item correction on locked order (`PUT /orders/{id}/items`)                                  | ✓           | ✗     | ✗         | ✗      |
| Delivery confirmation (staff `/orders/{id}/delivery`) — backend-only fallback, not in UI    | ✓           | ✓     | ✓         | ✗      |
| Driver delivery app (`/api/deliveries`, price-free) — normal confirm path                   | ✗           | ✗     | ✗         | ✓      |
| Invoice / Billing                                                                           | ✓           | ✓     | view only | ✗      |
| Reports (`/api/reports/*`)                                                                  | ✓           | ✓     | ✓         | ✗      |
| Operational (daily) dashboard (`/api/dashboard/summary`)                                    | ✓           | ✗     | ✓         | ✗      |
| Analytical dashboard (`/api/dashboard/analytics` — range KPIs + charts)                     | ✓           | ✓     | ✗         | ✗      |
| User management                                                                             | ✓           | ✗     | ✗         | ✗      |
| `GET /api/me`                                                                               | ✓           | ✓     | ✓         | ✓      |
| `POST /api/me/register` (first-login self-register)                                         | ✓           | ✓     | ✓         | ✓      |

---

## Notes

- All responses in JSON
- Pagination: `?page=0&size=20` on list endpoints
- Dates in ISO 8601: `2026-06-01`
- Money in IDR integer (Rupiah), no decimal: `{ "price": 2000 }`
- File uploads (delivery photo) via `multipart/form-data`
- PDF endpoints return a signed Cloudflare R2 URL or binary stream
