# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working in this repository.

## Project

**tcfhubs-infra**: the infrastructure and operations case study for tcfhubs.com, a live Django exam-prep platform.

Owner: Hani Niksoleimani, Senior DevOps Engineer. This is a portfolio project: it is shown as a card and case study on Hani's portfolio site (`~/hani/repositories/hani-portfolio`), so the README, diagrams and notes matter as much as the code.

`PLAN.md` is the source of truth for scope, milestones and status. Read it before any work and update the status column as features move.

## How to work here

- **Don't start anything (code, branches, cloud resources, installs) until Hani says "go".** Propose the next step, wait.
- One feature per branch (`feature/<name>`, labs use `lab/<name>`). The branches listed in PLAN.md already exist; check one out, build only that feature, then Hani reviews before it is merged into `main`.
- Keep a running `NOTES.md` per feature: problems hit, fixes, numbers (times, costs, latency). These become the write-up.
- Prefer small, finished steps over big unfinished ones.

## Safety

- **Never commit secrets**: no `.env`, kubeconfigs, Terraform state, private keys, tokens or passwords. Use the `.gitignore` here, and scan with `gitleaks` before making the repo public.
- Ask before anything that costs money (cloud resources, GPUs) or touches live systems.
- **Privacy:** never put Hani's phone number, date of birth or certificate documents in this repo.

## Related repos

- App code (private): `~/hani/repositories/5-tcf-practice` → `hniksoleimani/tcf-practice`. Read it for context; change it only when a feature needs it, and say so first.
