# Architecture Overview

## Style: Spring Modulith + Hexagonal (Ports & Adapters)

**Spring Modulith** enforces module boundaries within a single deployable JAR. Each top-level package is a module.
Module internals are package-private. `ApplicationModuleTest` (per module) and `ModuleStructureTest` (whole app,
`ApplicationModules.verify()`) check boundaries at test time and fail the build on violations.

**Cross-module communication** uses two sanctioned channels — never direct imports of another module's internals:

1. **Spring Application Events** — for notifications and write-side reactions. **In use since Phase 3**: order delivery
   publishes `OrderDeliveredEvent` and the `billing` module reacts to generate the per-order invoice. The event type
   lives in an exposed named interface (`order::events`, package `order/domain/event` — Modulith's `verify()` fails if a
   consumer listens for a module-internal type). Backed by `spring-modulith-starter-jpa`: publications are **persisted
   ** (`event_publication` table, `V5`) and retried, and the listener is `@ApplicationModuleListener` (async + new
   transaction + after-commit). Decoupled — billing never imports order internals.
2. **Exposed query ports (named interfaces)** — for _synchronous reads_ a module needs to do its job. A provider module
   marks the inbound query ports it wants to share with a Spring Modulith `@NamedInterface` (on the `domain/port/in`
   `package-info`). The consumer never imports the provider's domain types — the query ports return self-contained
   record DTOs.

The consuming module keeps strict hexagonal purity by defining its **own** outbound "gateway" ports (returning its own
snapshot records) and a thin adapter that delegates to the provider's named-interface port. Example: `order` reads
clients/prices/items/users via `ClientGateway`, `PricingGateway`, `CatalogGateway` (its own ports); the adapters in
`order/adapter/out/gateway` call `client::api` (`ClientDirectoryQuery`, `ClientPricingQuery`), `catalog::api` (
`CatalogQuery`), and `user::api` (`UserDirectoryQuery` — `idForAuth0Sub` for action attribution). Photo storage goes
through `order`'s `PhotoStoragePort` → `storage::api` (`StoragePort`).

> The `@NamedInterface` annotation is the one permitted `org.springframework.*` import inside a `domain` package — it is
> compile-time metadata only (like Lombok), so the domain stays framework-free at runtime. `ModuleStructureTest`
> explicitly excepts `org.springframework.modulith..` from the no-Spring-in-domain rule.

**Hexagonal architecture** is applied inside every module — domain is completely free of Spring and JPA annotations,
controllers call inbound port interfaces only, JPA entities live in the adapter layer.

---

## Module Structure

```
id.co.lolita.laundry
├── client/      ← Client, Department, PriceList (exposes client::api query ports)
├── catalog/     ← ItemMaster + reference data (exposes catalog::api)
├── order/       ← Order, OrderLineItem, OrderStatusHistory, DeliveryConfirmation
│                  + public order form & rate limiting (no separate public module)
├── user/        ← User, Auth0 security (exposes user::api for action attribution)
├── billing/     ← OrderInvoice + MonthlyBilling (Phase 3); listens for order::events, reads order::api/client::api/storage::api/settings::api; PDFs via JasperDesign (logo + watermark)
├── settings/    ← CompanyProfile singleton (editable letterhead) + BankAccount list (per-client transfer accounts, V17)
│                  exposes settings::api CompanyProfileQuery + BankAccountQuery
├── report/      ← Dashboard + reports (Phase 4, DONE); read-only, no entities — reads order::api (OrderReportQuery) + client::api via own gateways
├── storage/     ← StoragePort → S3Adapter (MinIO dev / R2 prod), exposed as storage::api
└── shared/      ← framework-free Page / PageQuery / NotFoundException
```

> The tokenized public order endpoints live in `order/adapter/in/web` (`PublicOrderController`),
> not in a separate `public` module — they are an inbound adapter of the order module.

---

## Hexagonal Layout Per Module

```
order/
├── domain/
│   ├── Order.java                        ← aggregate root, business logic here
│   ├── OrderStatus.java                  ← value object (enum)
│   ├── OrderLineItem.java                ← entity
│   ├── Money.java                        ← value object
│   ├── OrderDeliveredEvent.java          ← domain event (cross-module)
│   └── port/
│       ├── in/                           ← inbound ports (use case interfaces)
│       │   ├── CreateOrderUseCase.java
│       │   ├── UpdateOrderStatusUseCase.java
│       │   └── DeliverOrderUseCase.java
│       └── out/                          ← outbound ports
│           └── OrderRepository.java
├── application/
│   └── OrderService.java                 ← implements all inbound ports
└── adapter/
    ├── in/web/
    │   ├── OrderController.java          ← calls inbound ports only
    │   └── PublicOrderController.java
    └── out/persistence/
        ├── OrderJpaAdapter.java          ← implements OrderRepository port
        └── OrderJpaEntity.java           ← JPA @Entity lives here, NOT in domain
```

---

## Hard Rules

- Business logic → **domain entities**, not application services
- Application services → **orchestrate only** (load → call domain method → save → publish event)
- Controllers → call **inbound port interfaces** only, never application service directly
- `@Entity` classes → `adapter/out/persistence/`, **never** in `domain/`
- Domain → **no** `import org.springframework.*` or `import jakarta.persistence.*` (sole exception: `@NamedInterface`
  metadata on a port `package-info`)
- Cross-module → **events** (write/notify) or **exposed named-interface query ports via own gateway ports** (sync read);
  never import another module's internals

---

## Domain Event Flow Example

```
PublicOrderController
  → CreateOrderUseCase.create(command)       ← inbound port (interface)
      → OrderService (implements port)
          → Order.create(...)                ← business logic on aggregate
          → OrderRepository.save(order)      ← outbound port
          → publish OrderCreatedEvent

OrderController
  → DeliverOrderUseCase.deliver(command)
      → OrderService
          → order.deliver(recipient, photo)  ← business logic on entity
          → OrderRepository.save(order)
          → publish OrderDeliveredEvent
              → BillingEventListener         ← billing module, zero order imports
```

---

## Repository Structure

```
lolita-laundry/
├── backend/                    ← Spring Boot 4.0.x, Temurin JDK 25, Gradle Kotlin DSL
│   ├── src/main/java/id/co/lolita/laundry/
│   │   ├── client/
│   │   ├── order/
│   │   ├── billing/
│   │   ├── report/
│   │   ├── storage/
│   │   ├── public/
│   │   └── LolitaLaundryApplication.java
│   ├── src/main/resources/
│   │   ├── db/migration/       ← Flyway SQL migrations
│   │   ├── application.yaml
│   │   ├── application-dev.yaml
│   │   └── application-prod.yaml
│   └── build.gradle.kts
├── frontend/                   ← React 19 + Vite → Vercel
├── docker-compose.yml          ← PostgreSQL + MinIO for dev
└── .gitignore
```
