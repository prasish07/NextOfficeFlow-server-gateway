# Wisdom Overview — NextOfficeFlow Gateway

This folder tracks issues found in the Gateway service.

## Status Tags
- `[PENDING]` — Found, not yet fixed
- `[FIXED]` — Fixed, see changelog.md
- `[WONTFIX]` — Acknowledged, intentionally not fixing

---

## Issue Index

### 🟠 Missing Features  (`01-missing-features.md`)
| ID | Issue | Status |
|----|-------|--------|
| MIS-001 | No rate limiting — brute force attacks reach backend unimpeded | [PENDING] |
| MIS-002 | No request logging — impossible to debug production issues | [PENDING] |
| MIS-003 | No health check endpoint | [PENDING] |
| MIS-004 | No circuit breaker — if a service is down, requests hang | [PENDING] |

### 🟡 Code Quality
| ID | Issue | Status |
|----|-------|--------|
| QUA-001 | `@types/node` is in `dependencies`, should be `devDependencies` | [PENDING] |
| QUA-002 | No `.env` validation — if env vars are missing, gateway silently uses defaults | [PENDING] |
