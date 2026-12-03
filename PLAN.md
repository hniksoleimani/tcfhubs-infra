# tcfhubs-infra: plan

## Goal

Turn the already-running tcfhubs.com into a production case study: document how it runs today, close the operational gaps (backups, monitoring, zero-downtime deploys, hardening), and measure the results.

## Context

tcfhubs.com is live. The app repo (`tcf-practice`) already has a Dockerfile, `docker-compose.yml` (postgres + web), a GitHub Actions deploy workflow pushing to GHCR, and a `cloud-config.yaml` (ufw, fail2ban). Cloudflare proxies the domain. This project builds on that rather than starting over.

## Decisions

- Public repo for infrastructure and docs only; the app code stays private in `tcf-practice`.
- Changes to the live server are made through the app repo's pipeline or documented runbooks, never by hand without notes.
- Backups go to off-site object storage (Cloudflare R2 proposed: no egress fees, already on Cloudflare).

## Workflow

Every feature follows the same steps. Nothing starts until Hani says "go".

1. **Agree:** confirm the "Done when" for the feature.
2. **Branch:** `git switch <branch>` (already created from `main`).
3. **Build:** only that feature; keep notes in `NOTES.md`.
4. **Check:** it runs from a clean state with the documented commands.
5. **Review:** Hani checks it; repeat 3–4 until approved.
6. **Merge:** merge into `main`, mark the feature Done below.

## Features

| # | Feature | Branch | Done when | Status |
|---|---|---|---|---|
| 0 | Current state | `docs/current-state` | Architecture diagram, inventory (server, DNS, images, pipeline, secrets handling), known gaps listed | Planned |
| 1 | Backups & restore | `feature/backups` | Nightly Postgres dumps to R2 with retention; a tested restore runbook with measured restore time | Planned |
| 2 | Monitoring & alerts | `feature/monitoring` | Uptime checks plus host/container metrics; alerts reach Hani (Telegram or email) | Planned |
| 3 | Zero-downtime deploys | `feature/zero-downtime` | Health checks and a rollout that keeps the site up during deploys; rollback documented | Planned |
| 4 | Hardening | `feature/hardening` | SSH, OS (CIS-style) and Docker hardening; Cloudflare WAF and rate-limit rules; before/after scan | Planned |
| 5 | Case study | `docs/case-study` | Write-up with diagram and numbers (deploy time, restore time, uptime), ready for the portfolio | Planned |

## Portfolio deliverables

- Portfolio card: "Running a live exam-prep platform"
- Case-study page with architecture diagram and before/after numbers
- Link to this public repo

## Open questions

- [ ] VPS provider and size?
- [ ] Is the current deploy downtime-free today?
- [ ] Are any backups already running?
- [ ] Which alert channel: Telegram or email?
