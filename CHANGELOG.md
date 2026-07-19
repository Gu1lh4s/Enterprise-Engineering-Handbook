# Changelog

All notable changes to this handbook are documented here.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

---

## [0.2.0] — 2026-07-19

### Added
- `docs/12-API/01-api-design.md` (v1.1.0) — Edge-layer (reverse proxy) rate limiting subsection under Rate Limiting: Traefik token-bucket example, and why fixed-window limits mis-fire on legitimate high-frequency traffic like debounced form autosave.
- `docs/09-Database/01-postgresql-patterns.md` (v1.1.0) — "A Docker Named Volume Is Not a Backup" anti-pattern under Backup and Recovery: cron + `pg_dump` + retention for self-hosted containers with no managed PITR, plus the restore-drill step most setups skip.

## [0.1.0] — 2026-06-27

### Added
- Initial repository structure with 36 directories
- `README.md` — project overview and structure
- `CONTRIBUTING.md` — contribution guidelines and quality bar
- `GOVERNANCE.md` — versioning and review process
- `ai-system/AI_SYSTEM_RULES.md` — core AI operating rules (PRE, CQ, SEC, ARC, COM, OUT, DENY)
- `ai-system/SECURITY_REVIEW_SYSTEM.md` — 10-step security review methodology
- `ai-system/CODE_REVIEW_SYSTEM.md` — Principal Engineer code review system
- `ai-system/ARCHITECT_REVIEW_SYSTEM.md` — Software Architect review system
- `ai-system/SAAS_REVIEW_SYSTEM.md` — SaaS-specific architecture review system
- Full `docs/` directory structure (sections 00-27)
