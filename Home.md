# Lolita Laundry — Project Wiki

Web-based SaaS replacing Google Form + AppSheet + Google Sheets for **Lolita Laundry**, a laundry vendor in Bandung,
Indonesia serving hotels, restaurants, spas, and other clients.

> UI language: **Bahasa Indonesia**. All labels, messages, and copy are in Indonesian.

---

## Pages

| Page                                           | What's inside                                             |
| ---------------------------------------------- | --------------------------------------------------------- |
| [Tech Stack](Tech-Stack)                       | All technology decisions with rationale                   |
| [Architecture Overview](Architecture-Overview) | Spring Modulith + Hexagonal, module structure, event flow |
| [Domain Model](Domain-Model)                   | Entities, relationships, key data rules                   |
| [Business Logic](Business-Logic)               | Pricing, billing, order flow, PBS special cases           |
| [API Design](API-Design)                       | All REST endpoints                                        |
| [Development Setup](Development-Setup)         | Docker Compose, running locally, Spring profiles          |
| [Infra Sign-up Guide](Infra-Signup-Guide)      | Phase 6 go-live: create all the always-free accounts      |
| [Deployment](Deployment)                       | Sumopod VPS, Caddy, Vercel, GitHub Actions                |
| [VPS Reboot Runbook](VPS-Reboot-Runbook)       | How to safely reboot the VPS + post-reboot checks         |
| [Decisions Log](Decisions-Log)                 | Every confirmed decision in one place                     |
| [Out of Scope](Out-of-Scope)                   | What is not being built (now or ever in this migration)   |

---

## Quick Overview

**Who uses this?** (3 roles, all log in via Auth0 — there are no client/hotel accounts)

| Role          | Access                                                                                                     |
| ------------- | ---------------------------------------------------------------------------------------------------------- |
| SUPER_ADMIN   | Full access: both dashboards, all config screens, billing adjustments, client CRUD, order entry            |
| FINANCE_STAFF | Operational/finance dashboard, clients (read), orders (full), billing, reports; no analytics/config        |
| DAILY_STAFF   | In-house operator: enter orders, manage orders (price-free), confirm deliveries. No billing/reports/config |

> The public tokenized hotel order form was **retired (2026-06-12)** — orders are now entered in-house by DAILY_STAFF.
> See [Decisions Log](Decisions-Log) and [Business Logic](Business-Logic).

**Core workflow:**

1. DAILY_STAFF enters a laundry order in-house (pick the hotel → items → submit)
2. Staff process the order → DAILY_STAFF confirm delivery (shared open pool)
3. On delivery: mandatory photo proof + recipient/deliverer name recorded
4. Orders are auto-billed into the client's monthly billing as they arrive; FINANCE_STAFF/SUPER_ADMIN issue it and mark paid when settled

**Current clients (9):** Are You and I Hotel, Andalucia Hotel, Doorman Guesthouse, Hotel Cipaganti 3, Ciwulan 36
Guesthouse, Pasar Baru Square Hotel (PBS), Frances Hotel, Gua Bandung Resort, Sans Alexander Hotel (SAX).

---

## Documentation Update Rule

Every confirmed decision or scope change must be reflected in **all three places**:

1. `CLAUDE.md` — local project briefing (autoloaded by Claude each session)
2. `ARCHITECTURE.md` — local detailed architecture doc
3. The relevant Wiki page(s) in this repo

If a decision is made in a session, update the docs before closing it. If a feature is removed, strike it from the docs
and add it to [Out of Scope](Out-of-Scope).
