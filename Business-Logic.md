# Business Logic

> **⚠️ Updated 2026-06-12 — role rework + in-house order entry.** Roles are now `SUPER_ADMIN` / `FINANCE_STAFF` /
> `DAILY_STAFF` (was OWNER/STAFF/DRIVER). **The public token order flow below is retired** — orders are entered in-house
> by `DAILY_STAFF` via the authenticated _Buat Order_ screen: hotel dropdown (`GET /api/clients/options`) →
> `GET /api/orders/form?clientId=` → `POST /api/orders`. `Client.order_token` remains in the schema but is vestigial.
> See `Decisions-Log.md` (top row). The pricing/billing/PBS rules below are unchanged.

## ~~Order Submission (Public Token Flow)~~ — RETIRED 2026-06-12

_Historical: the public tokenized form has been replaced by in-house order entry (see banner above)._

Every client gets a unique UUID token stored in `Client.order_token`. Hotel/client staff bookmark the URL — no login
required.

```
Public URL: https://lolita-laundry.vercel.app/order/{token}
```

- `GET /public/order-form/{token}` — returns client name, active items, current prices
- `POST /public/orders/{token}` — submits the order

**"Nama Staff"** is a required field in the form for attribution. Stored in `Order.submitted_by_name`.

**Token rotation** — token auto-rotates when the owner updates the client's contact person, or manually via
`POST /api/clients/{id}/rotate-token`. The old link immediately stops working. New link must be shared with the client.

**Rate limiting** — the public POST endpoint is rate-limited (Bucket4j) to prevent spam.

---

## Order ID Format

```
[CLIENT-CODE]-[YYYYMMDD]-[SEQ]
```

Examples: `PBS-20260601-001`, `AYI-20260601-003`

- Sequential per client per day (resets to 001 each day)
- Auto-generated on order creation
- `[SEQ]` is computed as **max existing sequence in the same `[CLIENT-CODE]-[YYYYMMDD]-` prefix + 1**, keyed on the
  frozen order **number** — *not* a `count()` of `order_date`. This matters because a `SUPER_ADMIN` can back-date an
  order: its number keeps the original day's prefix while `order_date` moves, so counting by date would let a later
  same-day order reuse an already-taken number → a deterministic `UNIQUE(order_number)` clash that shows the misleading
  "…nomor order bentrok. Silakan coba lagi." error and blocks new orders for that client that day. Deriving `[SEQ]` from
  the number space is immune to date corrections.
- Replaces the old `[STAFF-INITIALS][DDMM]-[SEQ]` format from the Google Form era

---

## Order Status Flow

Status is one-way only. No skipping, no reversing.

```
RECEIVED → PROCESSING → DONE → DELIVERED
```

| Status     | Meaning                                        |
| ---------- | ---------------------------------------------- |
| RECEIVED   | Laundry collected from client, not yet started |
| PROCESSING | Being washed/processed                         |
| DONE       | Clean and ready for pickup                     |
| DELIVERED  | Returned to client                             |

Every status change is recorded in `OrderStatusHistory` with timestamp and user.

Orders are **editable only** while `RECEIVED` or `PROCESSING`. Once `DONE` or `DELIVERED`, locked.

**Order-date correction (SUPER_ADMIN only).** In *Ubah Order*, SUPER_ADMIN may change the order date (a data fix —
e.g. an order entered on the wrong day). Lower roles never see the field and the backend ignores an `orderDate` they
send. The **order number stays frozen** (it is an identity referenced by the invoice number and billing lines), so a
corrected date can differ from the `yyyymmdd` in the number. Changing the date **re-homes the monthly billing** (the
stale-period draft line is dropped, the new period is upserted). It is **rejected if the order already sits on an
`ISSUED`/`PAID` billing** — that invoice has already gone to the client and must not be retroactively moved. (Enforced
via an order-owned `BillingStatusPort` SPI that the billing module implements — dependency-inverted so there is no
module cycle.)

**Treatment correction (SUPER_ADMIN only).** The same *Ubah Order* screen lets SUPER_ADMIN flip an order between
**Reguler and Treatment (harga ×2)** to fix a mis-ticked (or forgotten) Treatment box at creation. The checkbox shows
only to SUPER_ADMIN and only for clients with **Treatment enabled** (or an order already on ×2); lower roles never see it and the
backend ignores a `treatment` they send. Flipping it recomputes `pricing_multiplier` (1.0 ⇄ 2.0) and **re-prices every
line** — the frozen unit-price snapshots are kept, only each subtotal changes — then re-totals the monthly billing. Like
the date correction, **setting** it is rejected for a client without Treatment enabled and it is **rejected once the order is on an `ISSUED`/`PAID`
billing** (reusing the same `BillingStatusPort` SPI). Both corrections work only while the order is
`RECEIVED`/`PROCESSING`. *Note:* the order's **hotel/client is deliberately not correctable** — a wrong-hotel order is
fixed by **cancel + recreate**.

**Item correction on a locked order (SUPER_ADMIN only).** When DAILY_STAFF pick the wrong item and it is only caught
**after** the order left the edit window, SUPER_ADMIN can still fix the line items via a *Koreksi Item* button on the
order detail (`PUT /api/orders/{id}/items`). It is shown only for **DONE / DELIVERED** orders (open orders already use the
ordinary *Ubah Order*; a `CANCELLED` order can't be corrected). It replaces the line items and **re-prices them at the
frozen order date** (using that date's price list; the whole-order multiplier is left as-is — Treatment is a separate
correction), records an audit entry in the status history, and re-totals the monthly billing. For a **DELIVERED** order,
whose per-order invoice PDF is frozen at delivery, the correction also **re-renders that frozen invoice** so it stays
truthful (a DONE order's invoice is still a live preview). Like the other corrections it is **rejected once the order is
on an `ISSUED`/`PAID` billing** (same `BillingStatusPort` SPI).

**Cancel/void.** `POST /api/orders/{id}/cancel` sets `CANCELLED` from `RECEIVED`/`PROCESSING`/`DONE` (a DELIVERED order
can't be cancelled) and drops the order from its monthly billing. **Rejected once the order is on an `ISSUED`/`PAID`
billing** (same `BillingStatusPort` guard as the corrections above): that invoice has already gone to the client, so
cancelling would leave the order CANCELLED while its frozen invoice line still lists it. A still-DRAFT bill has no such
issue (sync simply drops the CANCELLED order).

**Undo cancel (SUPER_ADMIN only).** `CANCELLED` is a terminal off-ramp for OWNER/FINANCE_STAFF, but SUPER_ADMIN can
reverse an accidental cancellation via an *Aktifkan Kembali* button (`POST /api/orders/{id}/reactivate`). It restores the
status the order held **before** it was cancelled (read from the last `CANCELLED` transition in the status history;
fallback `RECEIVED`) and **re-adds the order to the period's DRAFT monthly billing** — rolled forward to the next open
period if its natural month is already ISSUED/PAID (the exact mirror of how cancel drops it).

**PDF preview vs. download.** Every invoice/billing PDF is offered as both *Lihat* (inline preview) and *Unduh*
(download). *Unduh* requests the pre-signed URL with `?download=true`, which sets `Content-Disposition: attachment` so
the browser saves the file — reliable on mobile, where inline PDF tabs are flaky. Device-agnostic (no user-agent
sniffing); preview is never removed.

---

## Delivery Confirmation

When status advances to `DELIVERED`, the deliverer must record:

- **Nama Penerima** — client staff who received the delivery
- **Nama Pengantar** — Lolita driver/deliverer
- **Photo proof** — mandatory photo uploaded to Cloudflare R2

Stored in `DeliveryConfirmation`. Confirmation is done by a **driver** from the driver app
(`POST /api/deliveries/{id}/confirm`) — the only path surfaced in the UI. The staff order-detail screen is **view-only**
for delivery (staff see the proof once delivered, never confirm it). `POST /api/orders/{id}/delivery` stays in the
backend as a **not-surfaced fallback** so staff can close an order if no driver is available.

---

## Driver Delivery (Phase 2 extension — open pool)

A delivery-only **DRIVER** role. Drivers log in via Auth0 like staff but see only a minimal delivery app — never any
admin screen and **never any prices**. There is **no assignment** — all drivers share one open pool and each picks
what to deliver.

- **No assignment step** — the `orders.assigned_driver_id` column added in `V3` was dropped in `V4`. There is no
  assignment endpoint and no staff "assign to driver" dropdown.
- **Driver list** (`GET /api/deliveries`) — the shared open pool: every order not yet `DELIVERED`, identical for all
  drivers. Ready (`DONE`) orders are actionable and shown first; not-yet-ready ones appear greyed as "Belum siap".
  Shows client, items + quantities — **no unit prices, subtotals, totals, or pricing multiplier** (and no department
  since V9: an order may span departments and drivers deliver the whole physical order).
- **Confirm** (`POST /api/deliveries/{id}/confirm`) — same mandatory photo + Nama Penerima + Nama Pengantar as staff
  delivery (Nama Pengantar prefilled with the driver's name). Any driver may confirm any order — no ownership check.
  The delivering driver is recorded on the order's status history. On success the order becomes `DELIVERED` and drops
  off the pool for everyone. If two drivers grab the same order, the second confirm fails cleanly (the order is no
  longer at `DONE`).
- **Seeding** — drivers are created manually for now: the owner creates the Auth0 user, then we insert a `users` row
  with that real `auth0_sub` and role DRIVER. A full user-management UI is a Phase 5 item.

---

## Pricing Rules

**Per-client price list** — every client has its own price per item. Managed by the owner in the admin panel.

**Price snapshot** — at order creation, `price_at_order` is copied from `ClientPriceList` into every `OrderLineItem`. If
prices change later, existing orders are **never affected**.

**Price history** — old prices are never deleted. Query by `effective_date` to get the correct price at any point in
time.

---

## Pasar Baru Square Hotel (PBS) — Special Cases

PBS has two differences from all other clients:

**1. Treatment vs Reguler**

Every PBS order has a delivery type:

- `Reguler` → `pricing_multiplier = 1.0` (normal price)
- `Treatment` → `pricing_multiplier = 2.0` (double price)

Applied to all line items in that order: `subtotal = quantity × price_at_order × pricing_multiplier`.

**Treatment is a per-client setting, not a PBS rule (`V20`, 2026-10-29).** `clients.treatment_enabled`
(*Treatment tersedia* on the client form, SUPER_ADMIN) decides whether a client's orders may use it,
independent of its billing mode — so a COMBINED hotel can be offered Treatment too. `V20` switched it on
for PBS (every PER_DEPARTMENT client), so nothing changed there; every other client is off until enabled.
A `treatment=true` request for a client without it is rejected; **clearing** Treatment is always allowed,
so an existing ×2 order can be corrected to Reguler after the setting is turned off. Turning the setting
off never changes existing orders. The rate is a **fixed ×2** for everyone. Treatment is a
**whole-order** flag; to mix Reguler and Treatment, submit two orders. For a COMBINED client the ×2
flows straight into its single monthly-billing line (the line is the order total).

**2. Per-Department Billing (line-level, V9 — Option B)**

PBS has 3 departments:

- Room Linen
- Uniform & Guest Laundry
- F&B Linen

Each item is mapped to a department per client in **Atur Harga** (`ClientItemDepartment`); for a PER_DEPARTMENT client
every ordered item must have a department (order creation rejects an unmapped item). **An order is no longer tagged to a
single department — each line item is**, so one PBS order can span all three departments. The public form has no
department dropdown; it groups items by department. Monthly Billing then generates **one document per department**: each
order contributes a line to every department bill it touches, with that department's portion as the line subtotal.

`Client.billing_mode = PER_DEPARTMENT` controls this. All other clients use `COMBINED` (flat item list, line
`department_id` null, one combined billing).

---

## Invoice Model

Two PDF documents are produced for **every client, every order/month**:

| Document            | When                                       | Content                                                             |
| ------------------- | ------------------------------------------ | ------------------------------------------------------------------- |
| **Order Invoice**   | Viewable from RECEIVED, frozen at delivery | Itemized: item, qty, unit price, subtotal. Reference document.      |
| **Monthly Billing** | Generated once/month per client            | All delivered orders for the period. Grand total. Payment document. |

PBS Monthly Billing splits into 3 documents (one per department).

**Monthly Billing only includes DELIVERED orders.** Orders still in progress are not counted.

**Billing status flow:** `DRAFT → ISSUED → PAID`

### How they are produced (Phase 3)

- **Order Invoice — viewable from RECEIVED, frozen at delivery.** Staff can open the invoice (`Lihat Invoice`) from the
  moment an order is RECEIVED: `GET /api/orders/{id}/invoice` creates-or-refreshes it on demand for any non-cancelled
  order. While the order is still open (RECEIVED/PROCESSING/DONE) it is a **live preview** that re-renders to reflect
  edits; confirming delivery publishes an `OrderDeliveredEvent` and the billing module renders the **frozen** invoice —
  once DELIVERED it is never re-rendered again. It is **idempotent** (one invoice per order; re-delivery and repeated
  views never duplicate it). Invoice number = `INV-` + order number, e.g. `INV-PBS-20260601-001`.
### Billing period = the client's cycle, not always a calendar month (V19)

Each client has a **billing cut-off day** (`billing_cycle_day`). **Null — the default, and every client but one — is
the plain calendar month**, 1st through the last day. A cut-off `D` means the period runs **from D+1 of the previous
month through D**: a hotel that contractually invoices on the 25th gets `26 Jul – 25 Aug`.

**A cycle still produces exactly one period per month, and the period is labelled by the month it ENDS in.**
`26 Jul – 25 Aug 2026` is *Agustus 2026*, number `BILL-FRC-202608`. That is deliberate — it keeps the billing number,
the one-billing-per-client-per-period rule, and the roll-forward behaviour identical to every other client.

| | Calendar client (default) | Cut-off 25 |
|---|---|---|
| Order 20 Aug | Agustus bill | Agustus bill |
| Order 25 Aug | Agustus bill | Agustus bill (last day of the period) |
| Order 26 Aug | Agustus bill | **September bill** |
| Order 28 Jul | Juli bill | **Agustus bill** |
| PDF period line | `Laundry Periode 1 August - 31 August 2026` | `Laundry Periode 26 July - 25 August 2026` |

Other rules that follow:

- The period's date range follows the **same rule as the letterhead and bank block**: a **draft** re-resolves it from
  the client's current cycle (so changing the cut-off realigns the open draft rather than leaving it claiming
  "1 – 31 Agustus"), and **issuing freezes it**. Changing a client's cycle later never rewrites the period wording of a
  document already sent — which matters because the *Perbarui Semua PDF* bulk re-render also touches issued and paid
  billings.
- The **invoice date** is re-stamped when a cut-off client's billing is ISSUED. A draft is stamped the day its first
  order arrived, which on a 26th→25th cycle is about a month before the invoice actually goes out. Calendar clients
  are unaffected.
- **Reports and the dashboards stay on calendar months.** They are cross-client views and have to reconcile on one
  boundary, so "Pendapatan Agustus" (1–31 Aug) will *not* match a cut-off client's Agustus invoice. Use the
  **Per Klien** report tab, which takes an arbitrary date range, to reconcile a single cycle.
- **Changing the cycle does not move orders already on a draft.** The order → billing sync only fires when an order is
  created, edited or cancelled. After changing the cycle, run **Sinkron Ulang Tagihan** on the client page
  (SUPER_ADMIN). Issued and paid billings are never touched by it.
- **The safe moment to change a cycle is between day `D+1` and the end of the month.** At that point the current draft
  holds only orders that map to the same period label under both the old and the new rule, so the re-sync only has to
  move the post-cut-off ones.
- **The first period after a switch is short.** Under a new 25th cut-off, *Agustus* should span 26 Jul – 25 Aug, but
  26–31 Jul is already on the frozen calendar-July invoice. The transition bill therefore covers 1–25 Aug only. That is
  correct (nothing is billed twice) but it must be agreed with the client beforehand.
- The cut-off is limited to **1–28** so a period end never lands on a day February does not have.

- **Monthly Billing — on demand.** `POST /api/billing/generate` with `{clientId, year, month}` aggregates that month's
  DELIVERED orders (by order date) at order level (one line per order, with its subtotal) into a grand total. COMBINED
  clients get one billing; PBS gets one per department that has orders. Billing number = `BILL-[CODE]-[YYYYMM]`, plus a
  department-initials suffix for PBS (e.g. `BILL-PBS-202606-RL`).
- **Regenerating a period** replaces an existing **DRAFT** (orders may have changed) but is **rejected once the billing
  is ISSUED or PAID** — at that point it has been sent to the client.
- **Editing an order already on a frozen (ISSUED/PAID) bill** never rewrites that document. The price **delta** vs the
  frozen amount is instead rolled into the **next open DRAFT** as an adjustment line (and a removed department rolls a
  credit forward the same way), so no revenue is lost — see KI-3 in `KNOWN-ISSUES.md`. The delta nets against **all**
  the order's frozen lines across every frozen bill it sits on (not just its natural month), so an adjustment that
  itself later froze is never double-billed (KI-9). A rolled-forward **credit** can leave a DRAFT with a **negative**
  grand total — a valid internal ledger that nets to positive as later orders join; it renders ("Minus …") but **cannot
  be issued while negative** (a negative invoice is never sent — KI-11).
- **PDFs** are stored in object storage and viewed via short-lived pre-signed URLs (`GET /api/orders/{id}/invoice`,
  `GET /api/billing/{id}/pdf`). Billing is `OWNER`/`STAFF`/`SUPER_ADMIN`; the driver app never sees prices, invoices or billing.

### Which bank account an invoice is payable to (V17)

Lolita Laundry runs **two** bank accounts — a **personal** one and a **company** one. **PBS is billed to the company
account** (their internal rules, being a large hotel); every other client is billed to the personal one. The account is
printed in the **"Please Transfer To"** block of the Monthly Billing; the Order Invoice has no bank block at all and is
unaffected.

- The account list is managed by the SUPER_ADMIN under **Master Data → Rekening Bank**. One account is the **default**.
- A client's account is picked on the client form (**Klien → Ubah → Rekening Transfer**). Leaving it on
  *"Gunakan default"* means the client bills to whichever account is currently the default — that is the normal case,
  and it is what the seven non-PBS clients use.
- The choice is **per client, not per department**: PBS's three department invoices all carry the same account.
- **Reassigning a client never changes an invoice already sent.** A monthly billing freezes the account onto itself when
  it becomes **ISSUED** (the same freeze as the letterhead), so only **DRAFT** bills pick up the new account on their
  next render. *Perbarui Semua PDF* re-renders issued bills from their frozen snapshot.
- The default account cannot be deactivated — it is the fallback for every client with no explicit choice.

---

## Billing Mode Reference

| Setting        | Example Client          | How Orders Work                                                   | Billing Output                       |
| -------------- | ----------------------- | ----------------------------------------------------------------- | ------------------------------------ |
| COMBINED       | All hotels except PBS   | Flat item list; line `department_id` null                         | One billing per month                |
| PER_DEPARTMENT | Pasar Baru Square Hotel | Each line tagged to a department (V9); order may span departments | One billing per department per month |
