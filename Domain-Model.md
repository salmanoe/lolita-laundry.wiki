# Domain Model

> **⚠️ Updated 2026-06-12.** `User.role` is now `SUPER_ADMIN | FINANCE_STAFF | DAILY_STAFF` (migration `V14` remapped
> OWNER→SUPER_ADMIN / STAFF→FINANCE_STAFF / DRIVER→DAILY_STAFF and tightened the CHECK). `Client.order_token` is
> retained but **vestigial** — the public tokenized order form was retired; order entry is in-house. See
> `Decisions-Log.md`.

## Entities

### Client

```
id
name
client_code          ← short code used in Order ID, e.g. "PBS", "AYI"
client_type_id       ← FK → ClientType lookup (reference data, DB-managed)
contact_person
phone
address
billing_mode         ← COMBINED | PER_DEPARTMENT (fixed enum — drives billing logic)
order_token          ← UUID, used in public order submission URL
bank_account_id      ← FK → BankAccount, nullable (V17); NULL = bill to the default account
treatment_enabled    ← BOOLEAN NOT NULL DEFAULT false (V20); orders may use Treatment ×2 — independent of billing_mode
active
created_at
```

### Department _(belongs to Client)_

```
id
client_id
name                 ← e.g. "Room Linen", "Uniform & Guest", "F&B Linen"
active
```

### ItemMaster

```
id
name                 ← e.g. "Sheet King", "Bath Towel"
unit_id              ← FK → ItemUnit lookup (reference data, DB-managed)
active
```

_`category_id` removed in V9 — item grouping is the per-client department (see `ClientItemDepartment`), not a global
category._

### Reference data (lookup tables) — `ItemUnit`, `ClientType`

```
id
code                 ← stable identifier, immutable (e.g. PCS, HOTEL)
display_name         ← editable label shown in the UI (e.g. "Pcs", "Hotel")
sort_order
active
```

OWNER-managed via the Master Data screen. Items/clients reference these by id. Seeded with
the original enum values in migration `V2`. `BillingMode` is **not** a lookup — it stays a
fixed enum because it drives billing logic. _`ItemCategory` was a lookup here too until V9 removed it._

### ClientPriceList

```
id
client_id
item_id
price_per_unit       ← in IDR (Rupiah), no tax
effective_date       ← append-only history, never delete old rows
```

### ClientItemDepartment _(per-client item→department mapping; PER_DEPARTMENT clients only — V9)_

```
id
client_id
item_id
department_id        ← which of the client's departments this item belongs to
                       (UNIQUE(client_id, item_id); not time-versioned — replaced in place)
```

Set in "Atur Harga" alongside the price (`POST /api/clients/{id}/prices` with `departmentId`).
Required for PER_DEPARTMENT clients, rejected for COMBINED. Snapshotted onto each
`OrderLineItem.department_id` at order creation, and used to split the monthly billing per department.

### Order

```
id
order_number         ← auto-generated: [CLIENT-CODE]-[YYYYMMDD]-[SEQ]  e.g. PBS-20260601-001
client_id
order_date
due_date
status               ← RECEIVED | PROCESSING | DONE | DELIVERED | CANCELLED
pricing_multiplier   ← default 1.0, Treatment = 2.0 (whole-order; client must have treatment_enabled)
submitted_by_name    ← "Nama Staff" captured from the public form
notes
created_by           ← nullable (null if submitted via public token)
created_at
```

_No `department_id` — department is line-level since V9 (an order may span departments). No `assigned_driver_id` —
drivers
share an open pool (the `V3` column was dropped in `V4`)._

### OrderLineItem _(immutable after creation)_

```
id
order_id
item_id
quantity
price_at_order       ← SNAPSHOT of price at time of order. NEVER changes.
subtotal             ← quantity × price_at_order × pricing_multiplier
department_id        ← nullable SNAPSHOT of the item's department (PER_DEPARTMENT clients only; V9)
```

### OrderStatusHistory

```
id
order_id
from_status
to_status
changed_by
changed_at
notes
```

### DeliveryConfirmation

```
id
order_id
delivered_at
recipient_name       ← "Nama Penerima" — hotel/client staff who received
deliverer_name       ← "Nama Pengantar" — Lolita driver
photo_url            ← Cloudflare R2 object key
notes
```

### OrderInvoice _(one per order)_

```
id
invoice_number       ← auto-generated
order_id
client_id
invoice_date
subtotal
company_name/address/phone  ← letterhead snapshot, frozen at creation (V10)
pdf_url              ← Cloudflare R2 key
```

### MonthlyBilling _(one per client per period; PBS: one per department per period)_

```
id
billing_number       ← auto-generated
client_id
department_id        ← nullable (set for PBS per-department billing)
department_name      ← nullable, denormalized for the PDF (V7)
period_year          ← the period's identity + label: the month the cycle ENDS in
period_month
period_start         ← first date the period covers, from the client's billing cycle (V19)
period_end           ← last date it covers; 1st→last day for a calendar client,
                       26 Jul→25 Aug for a client with cut-off 25.
                       A draft re-resolves these on every sync; ISSUE freezes them.
invoice_date         ← stamped at draft creation; re-stamped at ISSUE for cut-off clients
total
status               ← DRAFT | ISSUED | PAID
company_name/address/phone + bank_beneficiary/name/account/holder  ← company snapshot, frozen at ISSUE; null while DRAFT (V10)
pdf_url              ← Cloudflare R2 key
notes
```

### MonthlyBillingLine

```
id
billing_id
order_id
order_number
order_date
subtotal
```

### User _(Lolita staff + drivers — hotel/client staff use public token links)_

```
id
auth0_sub            ← Auth0 'sub' claim, e.g. "auth0|abc123" — no password column
email                ← nullable (V16); copied from the approved pending row, null for manual create
full_name
role                 ← SUPER_ADMIN | OWNER | STAFF | DRIVER  (CHECK widened in V12; column widened to VARCHAR(20) in V13)
active
created_at
```

**Duplicate-identity guard on approval:** `email` backs a check in `UserService.approve` — approval is rejected
when the pending row's email already belongs to a provisioned user. That signals the same person returning under a
second Auth0 `sub` (Google vs email+password); approving anyway would create a `users` row for a `sub` they aren't
logged in as, leaving them stuck on the _Menunggu Persetujuan_ screen (their live `sub` never changes, so refresh /
"Periksa Lagi" can't fix it). The proper root fix is **Auth0 account linking** (link accounts sharing a verified
email → one person = one `sub`), set in the Auth0 tenant. The pending screen also auto-polls `/api/me` so an
approval lands without a manual refresh.

Roles:

- **SUPER_ADMIN** — top admin. Both dashboards (operational + analytics), all config screens
  (Pengguna / Master Data / Item) and billing adjustments. Manages users; the lock-out guard
  protects the last active SUPER_ADMIN.
- **OWNER** — business/analytics viewer. Analytics dashboard + clients/orders/billing/reports;
  **no** operational (daily) dashboard, **no** config screens.
- **STAFF** — day-to-day ops. Operational (daily) dashboard + clients/orders/billing/reports;
  no analytics, no config screens.
- **DRIVER** — delivery-only: sees the shared open pool of undelivered orders and confirms
  delivery, with no admin access and no prices.

Users are provisioned by **self-register → SUPER_ADMIN approve** (a Google `sub` doesn't exist until
first login, so it can't be pre-pasted). First login queues a `pending_users` row via
`POST /api/me/register`; the SUPER_ADMIN approves it with a role under _Permintaan Akses_, which creates
the `users` row. Manual `POST /api/users` (paste `sub` + role) stays as a fallback for dashboard-created
database accounts. No Auth0 Management API.

### PendingUser _(table: `pending_users` — V15)_

```
id
auth0_sub            ← Auth0 'sub' claim — unique
email                ← nullable; from the Auth0 ID-token profile
full_name            ← nullable; from the Auth0 ID-token profile
requested_at
```

A self-registered login awaiting approval. Carries **no role** — the role is chosen at approval time, which
promotes it into a `users` row and deletes the pending entry (rejecting just deletes it).

### CompanyProfile _(singleton — the `settings` module; V10)_

```
id                   ← always 1 (one row)
company_name
address
phone
```

The SUPER_ADMIN-editable **letterhead** printed on every invoice and monthly-billing
PDF (`GET`/`PUT /api/company-profile`). `billing` reads it through the `settings::api`
`CompanyProfileQuery`. Because the values can change mid-business, each document **freezes** the
profile it was issued with (see Key Data Rules) so a later edit never rewrites a paid document.

> **V17 moved the bank columns out.** `bank_beneficiary` / `bank_name` / `bank_account` /
> `bank_holder` used to live here. They now live in `BankAccount` below, because the account to
> print is chosen **per client**, not once for the whole company.

### BankAccount _(table `bank_accounts` — the `settings` module; V17)_

```
id
label                ← internal name, e.g. "Rekening Pribadi" / "Rekening Perusahaan" (not printed)
beneficiary          ← "Penerima"
bank_name
account_number
account_holder       ← "Nama Pemilik Rekening"
is_default           ← the account used by any client with no explicit assignment
active
sort_order
```

The company's bank accounts, printed in the **"Please Transfer To"** block of a monthly billing
INVOICE. (The order invoice has no bank block.) Managed by the SUPER_ADMIN under *Rekening Bank* on
the Master Data screen (`/api/bank-accounts`).

**At most one row may set `is_default`** — enforced by a partial unique index
(`uq_bank_accounts_default ... WHERE is_default`) plus `BankAccountService.setDefault`, which clears
the previous default in the same transaction. The default **cannot be deactivated**: it is the
fallback every unassigned client bills to. Accounts are **soft-deactivated, never deleted** —
clients reference them by FK and frozen invoices name them.

Which account a client uses is `clients.bank_account_id` (nullable). See
**Per-client bank account** in Key Data Rules.

---

## Key Data Rules

**Price snapshot** — `price_at_order` on `OrderLineItem` is copied from `ClientPriceList` at order creation and **never
updated**. If prices change, existing orders are unaffected.

**Price history** — `ClientPriceList` is append-only **per effective date**: a new date appends a row; re-saving a price
on an existing date corrects that row in place (upsert on `UNIQUE(client_id, item_id, effective_date)` — what "Ubah
Harga" does with the date unchanged). To get the price at a given date:

```sql
SELECT price_per_unit
FROM client_price_list
WHERE client_id = ?
  AND item_id = ?
  AND effective_date <= :order_date
ORDER BY effective_date DESC LIMIT 1
```

**Company snapshot (freeze issued, live drafts; V10)** — the letterhead + bank details on a PDF come from the editable
`CompanyProfile`, but documents freeze the values they were issued with. An **order invoice** snapshots the letterhead
at
creation. A **monthly billing** renders from the **live** profile while DRAFT, then freezes a full snapshot (
letterhead +
bank) when it becomes **ISSUED**, keeping it through PAID. So editing the company profile updates DRAFTs but never
rewrites a document a client already paid against; `regenerate-all-pdfs` honours this (snapshot for ISSUED/PAID, live
for
DRAFT).

**Per-client bank account (V17)** — Lolita Laundry runs two accounts (a personal one and a company one). **PBS is
billed to the company account**; every other client to the personal one. `clients.bank_account_id` is a **nullable** FK
to `bank_accounts`, and **null means "use the default account"** — so the clients that never change need no
configuration and a new client just works. The assignment is **per client, not per department**: PBS's three
per-department invoices all carry its one account.

Resolution lives in one place, `BankAccountQuery.resolve(bankAccountId)`:

```
assigned account   (if it exists AND is active)
      ↓ otherwise
the default account (is_default = true)
      ↓ otherwise
BankAccount.defaults()   ← built-in constants; never empty, so a PDF is never blank
```

Deactivating an account a client still points at is **deliberately not blocked** — that guard would need
`settings → client` and would close a dependency cycle against the new `client → settings` edge. Instead `resolve`
degrades to the default and logs a warning, and the client picker only offers active accounts.

This needed **no new snapshot columns**: `monthly_billings` already freezes its own `bank_*` block at ISSUE (above),
so reassigning a client never rewrites an invoice already sent — only DRAFTs re-resolve on their next render.

**Order status** — one-way only: `RECEIVED → PROCESSING → DONE → DELIVERED`. No skipping, no going backward.

**Order edit window** — orders are editable only while status is `RECEIVED` or `PROCESSING`. Once `DONE` or `DELIVERED`,
no editing. The **order date** is mutable but editable by `SUPER_ADMIN` only (a data correction); the **order number
stays frozen**, the change re-homes the monthly billing to the corrected period, and it is rejected once the order is on
an `ISSUED`/`PAID` bill.

**Department (line-level since V9)** — relevant only when `Client.billing_mode = PER_DEPARTMENT` (currently only Pasar
Baru Square Hotel). Each item is mapped to a department per client in Atur Harga (`ClientItemDepartment`); that mapping
is
snapshotted onto every `OrderLineItem.department_id`. An order may span several departments, and the monthly billing
splits it per department. COMBINED clients leave line `department_id` null.

**Billing** — Monthly Billing is auto-built from non-canceled orders in the period (by order date); for PER_DEPARTMENT
clients each order is split across its line-items' departments (one line per department bill, subtotal = that
department's portion).

---

## Item Grouping (per-client department, not a global category)

`ItemCategory` was removed in V9. There is no global item-category taxonomy; for PER_DEPARTMENT clients items are
grouped
by the per-client `ClientItemDepartment` mapping (e.g. PBS: Room Linen / Uniform & Guest / F&B Linen), and COMBINED
clients use a flat item list. The seed item names live in migration `R__dev_seed.sql` / the briefing.

> **Curtain / Black Out** and **Vitrage** are billed per m² (`unit = m²`).
