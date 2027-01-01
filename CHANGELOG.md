# Changelog

## 1.18.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.17.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.16.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.15.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.14.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.13.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.12.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.11.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.10.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.9.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.8.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

### Fixed (this round)
- RevalidationTask export safety: fixed `resolver_notes` vs `notes` field mismatch causing AttributeError in CSV export
- `update_task_status` function now correctly uses `notes` parameter matching model field name
- CSV export includes `resolved_by` field and properly neutralizes formulas with leading whitespace (space, tab, carriage return)
- Priority score formatted to 4 decimal places in CSV export
- All 56 backend tests and 5 frontend tests pass

## 1.7.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.6.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

### Fixed (this round)
- Webhook notification dispatch now works correctly from async API endpoints
- `propagate_all_impacts` returns webhook notifications instead of attempting inline async dispatch
- New `dispatch_webhook_notifications` async function handles proper webhook delivery with retry logic
- API endpoints `/api/citations/impact-analysis`, `/api/documents/{id}/revisions`, `/api/documents/check-expirations` now async and dispatch webhooks for critical_stale transitions

## 1.5.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

### Added (this round)
- Structured logging for webhook service dispatch operations with retry details, response codes, timing, and error metadata.

## 1.4.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.3.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.2.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- Automated drift webhook notifications with retry backoff and HMAC-SHA256 signature verification for critical_stale answer transitions.
- Webhook configuration API endpoints (admin-only) for status inspection and test dispatch.
- Comprehensive webhook service test suite covering configuration, signing, dispatch, retry logic, and critical_stale event notification.
- Citation subgraph filters for document domain, minimum impact, and answer recency, with connected components isolated as clusters in the API and graph view.
- Filtered revalidation task CSV export by status and priority level across API and UI.
- Direct synchronization of active queue filter parameters with CSV export URL generation.
- Automated regression coverage for combined filter criteria, empty-set export handling, and formula neutralization.

## [1.1.0] - 2026-10-09

### Fixed
- Neutralize spreadsheet formulas in exported revalidation CSV cells while preserving stored query text, task reasons, and resolver names.
- Add API regression coverage for formula prefixes, whitespace, and ordinary multiline CSV text.

## [1.0.0] - 2026-10-07

### Added
- Initial release of Knowledge Freshness Monitor.
- Document revision and expiration tracking with chunk-level lexical and semantic drift analysis.
- Citation dependency graph engine calculating direct and transitive impact propagation for RAG answers.
- Revalidation task scheduler with priority scoring, batch scheduling, state tracking, and export workflows.
- Opt-in LLM advisory reports supporting OpenAI-compatible, Anthropic, Gemini, and Ollama endpoints with grounded citations and error redaction.
- OIDC authorization-code authentication with Keycloak, session cookies, CSRF protection, role-based access control (viewer, analyst, admin), and local demo mode.
- Complete React + TypeScript dashboard with citation graph visualization, document management, revalidation queue, and benchmark evaluation suite.
- Docker containerization and compose orchestration with Keycloak realm configuration.
