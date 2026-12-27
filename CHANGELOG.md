# Changelog

All notable changes to IntelliFAQ are documented in this file.

Official stable [**v1.0.0**](https://github.com/HariN999/IntelliFAQ/releases/tag/v1.0.0) was published on 2026-12-27 from commit `bb21c12d8f1cb7371817df4c81a330d1500f0158`. The earlier February 2026 `8f0e449` local-only tag reference in historical engineering notes is **not** the official published release; do not move or reuse the immutable official tag.

## [Unreleased]

No changes recorded since the first stable release.

## [1.0.0] — 2026-12-27 (first public stable release)

Official free, MIT-licensed, self-hosted release for Linux AMD64; compatible with Windows Docker Desktop in Linux-container mode. Released via [GitHub Releases](https://github.com/HariN999/IntelliFAQ/releases/tag/v1.0.0) and public `ghcr.io/harin999/intellifaq:1.0.0`.

- Self-contained Docker Compose installation with authenticated MongoDB, interactive setup and independent persistent identity; checksummed backups, isolated restoration and CLI-only administrator recovery.
- FastAPI semantic FAQ search with local MiniLM embeddings, approved/published answers, isolated projects, drafts, inbox review, and floating/inline widgets.
- React admin UI, static documentation/website, GitHub Actions release publishing, and optional privacy-preserving stable-release checks (manual upgrades only).
- RC.2 polish: up-front password length guidance, cleaner widget headers, clearer update states, recovery instructions and Windows/Linux installation documentation.
- Independent installation and recovery issue [#123](https://github.com/HariN999/IntelliFAQ/issues/123) closed on maintainer confirmation; separate public-host HTTPS validation is deployment-specific and not asserted by this changelog.

### Development history consolidated into v1.0.0

### Added
- Dedicated **Test Your FAQs** sidebar page and read-only `POST /admin/projects/{project_id}/test-search` endpoint (`PR #157`, `PR #158`).
- Secure project deletion (`DELETE /admin/projects/{project_id}`) with cascade cleanup and typed confirmation dialog (`PR #162`).
- Official static product website (`website/`) with Concept D design, tabbed admin dashboard showcase, illustrative keyword demo, favicon, social/theme metadata, skip links, and 3-column documentation with screenshots and HTML-free search (`PR #163`, `PR #164`, `PR #166`, `PR #167`).
- Community and maintenance files: `CHANGELOG.md`, `.editorconfig`, `.github/ISSUE_TEMPLATE/`, `.github/pull_request_template.md`, and `docs/release-readiness.md`.

### Changed
- Default `/` and `/index.html` routes redirect to `/admin/` for administrator login while preserving `/widget/?project_id=...` for standalone project search (`PR #157`, `PR #161`).
- Redesigned inline widget card to match Concept D (`PR #159`).
- Removed duplicate widget-settings form from **Settings** so **Integration** is the single widget configuration workspace (`PR #165`).
- Exposed `Retry-After` on public CORS responses (`backend/browser_security.py`).
- Added justified length limits on administrator project/FAQ/draft write schemas (`100` / `1000` / `4000` chars) and matching frontend `maxLength` attributes.
- Moved historical engineering snapshots (`d0-audit.md`, `phase-7-closeout.md`, `phase-8-closeout.md`, `product-roadmap.md`) into `docs/history/` with updated relative links.
- Replaced deprecated `model.get_sentence_embedding_dimension()` call with `model.get_embedding_dimension()` in `backend/chatbot.py`.
- Reconciled `.dockerignore` to explicitly allowlist all required `backend/*.py` runtime and CLI modules and remove obsolete SVG entries.

### Fixed
- Guarded `localStorage` and `sessionStorage` access in `adminSession.js` so restricted browsers do not crash on initialization.
- Fixed Troubleshooting `reset-password` command, added `POST /admin/projects/{project_id}/test-search` to the REST API Reference, fixed docs search HTML-tag matching, and updated `README.md` and `docs/operations.md` (`PR #166`).
- Fixed heading focus outline noise (`PR #160`), docs heading anchor wrapping on narrow screens, and homepage `h1 → h3` heading skip (`PR #167`).

### Removed
- Outdated pre-Concept-D screenshots (`screenshots/Admin.png`, `Swagger.png`, `User.png`).
- Unused Vite starter files (`App.css`, `react.svg`, `vite.svg`) and obsolete provisional mark (`intellifaq-mark.svg`).
- Legacy unscoped seed script and SaaS sample data (`backend/seed_db.py`, `backend/data/seed_faqs.json`).
- Unused direct dependencies `flask` and `gunicorn` from `backend/requirements.txt`.

## Earlier local tag note

A February 2026 local-only `v1.0.0` tag (`8f0e449ead4899e2c3f11ea6a05efc44a347f3c4`) appeared in engineering notes. It is not the GitHub `v1.0.0` stable release published on 2026-12-27. Preserve local history without pushing or overwriting the official tag.
