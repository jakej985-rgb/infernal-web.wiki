# Infernal Ink & Steel Suite — App Bible

Welcome to the **App Bible** for the **Infernal Ink & Steel Suite** (also known as *Infernal Web* or *InkSteel Studio Suite*). This document is the ultimate, canonical **Source of Truth** for the system's design, domain, and architecture.

A brand-new developer, designer, or stakeholder should be able to read this Bible and completely understand how the application functions, the relationships between its domain entities, and its architectural rules without reading a single line of code.

---

## 📖 Philosophical Foundation

This App Bible is constructed around a strict set of design and domain principles:

1. **Domain-First Design**: The domain reflects the real-world operations of an infernal-themed tattoo and piercing studio. It is decoupled from storage details, persistence concerns, and UI states.
2. **Offline-First**: Local storage (SQLite via Drift) is the primary source of truth. Users own and control their data, which can function seamlessly without an active internet connection.
3. **Single Responsibility (SRP)**: Every class, service, and feature has one well-defined responsibility.
4. **Composition Over Inheritance**: Complex entities are built by composing smaller, immutable structures.
5. **YAGNI (You Aren't Gonna Need It)**: We build precisely what is required to satisfy active workflows, avoiding speculative engineering.
6. **Strict Ownership**: Every entity, behavior, and collection has an explicit owner. Behavior is never placed in a class that does not own it.
7. **Command-Query Separation (CQS)**: Methods are explicitly classified as **Commands** (which mutate state and return `void`) or **Queries** (which read state and return values without side effects).

---

## 📂 App Bible Map

The App Bible is modularized into dedicated directories to make maintenance, navigation, and onboarding seamless.

### [1. Vision](Vision)

The high-level mission, product goals, core principles, MVP scope, and long-term roadmap.

### 2. Domain Modeling (`/classes`)

The real-world entities that constitute the heart of the business domain. Decoupled from SQL/ORM specifics.

* [Client](Domain-Client) — Studio customers, their history, notes, and metrics.
* [ClientLifecycle](Domain-Client-Lifecycle) — Automatic status evaluation based on behavior.
* [User](Domain-User) — Artists, admins, default rates, and configurations.
* [Appointment](Domain-Appointment) — Calendar events, tattoos, piercings, waitlist, or time-blocks.
* [Quote](Domain-Quote) — Smart estimators based on body location, size, and complexity.
* [Document](Domain-Document) — Waivers, consent forms, and client file archives.
* [ShopSettings](Domain-Shop-Settings) — Hourly rates, tax percentages, deposits, and operating schedules.
* [Inventory](Domain-Inventory) — Consumables, studio supplies, stock counts, and safety thresholds.
* [Communication](Domain-Communication) — Historical logs of SMS, email, and automated reminders.
* [Enums](Domain-Enums) — Core domain-level enumerations and validation boundaries.

### [3. Features](https://github.com/jakej985-rgb/infernal-web/tree/nightly/docs/app_bible/features)

End-to-end user workflows, detailing rules, classes, and edge cases:

* [Authentication](Feature-Auth) — Local role-based session management.
* [Dashboard](Feature-Dashboard) — "The Altar" timeline and quick-summon operations.
* [Clients Ledger](Feature-Clients) — Customer records and status progression.
* [Rituals Scheduler](Feature-Appointments) — Calendar bookings and the "Purgatory" waitlist.
* [Smart Quote Calculator](Feature-Quotes) — Algorithmic estimate generation.
* [Waivers & Documents](Feature-Documents) — Client consent tracking and file uploads.
* [Arsenal Utilities](Feature-Tools) — Body pain mapping and the "Flash Roulette".
* [Communications Log](Feature-Communications) — Outgoing notifications and logs.
* [Supply Inventory](Feature-Inventory) — Needles, inks, and consumable stock management.
* [Omens & Reports](Feature-Reports) — Financial stats, charts, and shop health checks.
* [Shop Settings](Feature-Settings) — Configuring studio metadata, rates, and schedules.
* [System Administration](Feature-Admin) — Managing users, passwords, and viewing the system audit ledger.

### [4. Screens](https://github.com/jakej985-rgb/infernal-web/tree/nightly/docs/app_bible/screens)

UI/UX screen-by-screen specifications including empty states, inputs/outputs, and widget mappings, with one dedicated document matching each Dart presentation file:

* **Authentication**: [Login Page](Screen-Login-Page) • [Register Page / Claim Setup](Screen-Register-Page)
* **Dashboard**: [Dashboard Page](Screen-Dashboard-Page)
* **Appointments / Calendar**: [Appointments List Page](Screen-Appointments-List-Page) • [Appointment Form Page](Screen-Appointment-Form-Page) • [Appointment Details Page](Screen-Appointment-Details-Page)
* **Clients**: [Clients List Page](Screen-Clients-List-Page) • [Client Form Page](Screen-Client-Form-Page) • [Client Details Page](Screen-Client-Details-Page)
* **Quotes**: [Quotes List Page](Screen-Quotes-List-Page) • [Quote Form Page](Screen-Quote-Form-Page) • [Quote Details Page](Screen-Quote-Details-Page)
* **Documents**: [Documents List Page](Screen-Documents-List-Page) • [Document Form Page](Screen-Document-Form-Page) • [Document Details Page](Screen-Document-Details-Page)
* **Settings**: [Settings Page](Screen-Settings-Page) • [Integrations Page](Screen-Integrations-Page)
* **Statistics**: [Stats Overview Page](Screen-Stats-Overview-Page)
* **Tools**: [Tools Hub Page](Screen-Tools-Hub-Page) • [Pain Estimator Page](Screen-Pain-Estimator-Page) • [Flash Roulette Page](Screen-Flash-Roulette-Page)
* **Inventory**: [Inventory Hub Page](Screen-Inventory-Hub-Page) • [Inventory Form Page](Screen-Inventory-Form-Page)
* **Communications**: [Communications Hub Page](Screen-Communications-Hub-Page)
* **Administration**: [User List Page](Screen-User-List-Page) • [User Form Page](Screen-User-Form-Page) • [System Status Page](Screen-System-Status-Page) • [Admin Requests Page](Screen-Admin-Requests-Page)

### [5. Architecture](App-Architecture)

Directory layouts, package boundaries, state management structures, and exact data-flow lifecycles.

### [6. ADRs (Architectural Decision Records)](https://github.com/jakej985-rgb/infernal-web/tree/nightly/docs/app_bible/decisions)

Canonical records of key technical choices:

* [ADR-001: Offline-First SQLite with Drift](Decision-Adr-001-Offline-First)
* [ADR-002: Riverpod for Unidirectional State Management](Decision-Adr-002-Riverpod-State)
* [ADR-003: Soft-Delete Pattern for Synchronization Compatibility](Decision-Adr-003-Soft-Delete-Sync)
* [ADR-004: Role-Based Local Hashed Authentication](Decision-Adr-004-Local-Auth)

### [7. UI and Theming Style Guide](UI-Theme)

Details the dark "Neon-Infernal" aesthetic: typography (Cinzel & Roboto Mono), color tokens (Blood Red, Arcane Purple, Gilded Gold, Void Black), and tactile layouts (NeonPlate borders, glowing card structures).

### [8. Implementation Status](Implementation-Status)

Tracks ported features, system health, and known areas of technical alignment.

### [9. Open Questions & Future Extensions](Open-Questions)

A list of active design considerations, system expansions, and clarifications.
