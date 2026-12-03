# tcfhubs-infra

Infrastructure, delivery and operations for **tcfhubs.com**, a live TCF exam-preparation platform: documented, hardened and measured.

> Status: planning. See [PLAN.md](PLAN.md) for milestones.

## What this is

The application code lives in the private repo `hniksoleimani/tcf-practice`. This repo is the **public** side: architecture, deployment, backups, monitoring and security, written up as a production case study. No application code, user data or secrets live here.

## Current stack

- Django 6 + Gunicorn, PostgreSQL 16
- Docker Compose on a single VPS, images in GHCR (`ghcr.io/hniksoleimani/tcf-web`)
- GitHub Actions: lint, migration checks, build, push, deploy
- cloud-init provisioning with ufw and fail2ban
- Cloudflare DNS and proxy in front

## Architecture

_Diagram to come in feature 0._
