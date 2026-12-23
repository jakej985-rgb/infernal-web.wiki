# Architecture

- **Client:** Flutter web app in `app/`
- **Local data:** SQLite via Drift, offline-first (local is the source of truth)
- **State:** Riverpod
- **Backend:** Supabase (auth, sync, edge functions such as `report-crash`)
- **Hosting:** Vercel, built by `build-vercel.sh`

Detail: [[App Architecture|App-Architecture]], [[Vision]], [[Implementation Status|Implementation-Status]], [[UI Theme|UI-Theme]], [[Open Questions|Open-Questions]], [[App Bible|App-Bible]].

Decisions:
- [[Decision Adr 001 Offline First|Decision-Adr-001-Offline-First]]
- [[Decision Adr 002 Riverpod State|Decision-Adr-002-Riverpod-State]]
- [[Decision Adr 003 Soft Delete Sync|Decision-Adr-003-Soft-Delete-Sync]]
- [[Decision Adr 004 Local Auth|Decision-Adr-004-Local-Auth]]

Per-file code docs for `app/lib` remain in the repo: https://github.com/jakej985-rgb/infernal-web/tree/nightly/docs/app_bible/lib
