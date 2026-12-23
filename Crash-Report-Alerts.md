# Crash Report Alerts

The `report-crash` function can alert on new crash error groups through a chat webhook (Slack, Discord, Google Chat), email, or both. Alerts are off until the secrets are set.

- One alert per error group, then a cooldown (`CRASH_ALERT_COOLDOWN_MINUTES`, default 60).
- A regression (new report in a fully resolved group) alerts even during the cooldown.
- Alert failures never block storing the report.
- Alerts hold a short summary and report ID, never the stack trace or user email.
- The Crash Reports page shows the last alert time per group and any alert error.

Setup steps and all secrets: [crash-report-alerts.md](https://github.com/jakej985-rgb/infernal-web/blob/nightly/docs/crash-report-alerts.md)
