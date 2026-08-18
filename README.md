# dpc-dpa-claude-ads-audit

Paid-media audit project for Dent-Par / Dentopar (Google Ads + Meta Ads), run
with Claude Ads.

## Structure

```
.claude-ads/            # internal state (hidden) — not for direct reading
  setup/setup-profile.json   # business, objective, platforms, mutation authority, data lifecycle
  runs/<run-id>/              # per-run machine-readable JSON bundle (manifest, snapshot, audit, action plan)

reports/                 # human-facing deliverables (visible)
  <run-id>/
    report.md
    report.html          # optional
    report.pdf           # optional
```

`.claude-ads/` holds the machine-readable state Claude Ads reads and writes
internally — the versioned JSON bundles the scoring engine and workers operate
on. `reports/` holds the rendered output meant to be read, shared, or reviewed
by people, generated from that JSON.

## Data policy

- No raw account exports, customer lists, credentials, cookies, or tokens are
  ever written to this repo. `account-snapshot.json` holds normalized,
  source-attributed metrics only.
- Credentials are never stored here. `setup-profile.json` records only
  presence/status of a data source (e.g. `"status": "available"`), never a
  secret value. Real credentials live in environment variables, an OS
  keychain, or a secret manager.
- Data here is classified per `.claude-ads/setup/setup-profile.json#/data_lifecycle`
  (currently `confidential`, 90-day retention, FileVault-verified at-rest
  encryption on this machine).
