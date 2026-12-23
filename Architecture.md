# Architecture

- **Client:** Flutter web app in `app/`
- **Local data:** SQLite via Drift, offline-first (local is the source of truth)
- **State:** Riverpod
- **Backend:** Supabase (auth, sync, edge functions such as `report-crash`)
- **Hosting:** Vercel, built by `build-vercel.sh`

## App Bible
The canonical design and domain reference lives in the repo: [App Bible](https://github.com/jakej985-rgb/infernal-web/blob/nightly/docs/app_bible/README.md)

- [Architecture](https://github.com/jakej985-rgb/infernal-web/blob/nightly/docs/app_bible/architecture/architecture.md)
- [Vision](https://github.com/jakej985-rgb/infernal-web/blob/nightly/docs/app_bible/vision/vision.md)
- [Implementation status](https://github.com/jakej985-rgb/infernal-web/blob/nightly/docs/app_bible/implementation/status.md)
- Decisions: [offline-first](https://github.com/jakej985-rgb/infernal-web/blob/nightly/docs/app_bible/decisions/adr-001-offline-first.md), [Riverpod](https://github.com/jakej985-rgb/infernal-web/blob/nightly/docs/app_bible/decisions/adr-002-riverpod-state.md), [soft-delete sync](https://github.com/jakej985-rgb/infernal-web/blob/nightly/docs/app_bible/decisions/adr-003-soft-delete-sync.md), [local auth](https://github.com/jakej985-rgb/infernal-web/blob/nightly/docs/app_bible/decisions/adr-004-local-auth.md)
- Features: [clients](https://github.com/jakej985-rgb/infernal-web/blob/nightly/docs/app_bible/features/clients.md), [appointments](https://github.com/jakej985-rgb/infernal-web/blob/nightly/docs/app_bible/features/appointments.md), [quotes](https://github.com/jakej985-rgb/infernal-web/blob/nightly/docs/app_bible/features/quotes.md), [inventory](https://github.com/jakej985-rgb/infernal-web/blob/nightly/docs/app_bible/features/inventory.md), [documents](https://github.com/jakej985-rgb/infernal-web/blob/nightly/docs/app_bible/features/documents.md), [reports](https://github.com/jakej985-rgb/infernal-web/blob/nightly/docs/app_bible/features/reports.md), [admin](https://github.com/jakej985-rgb/infernal-web/blob/nightly/docs/app_bible/features/admin.md)
