# Intake: CI for window tests and an uptime monitor

<!-- factory:state {"stage": 2, "epic": null, "pr": null, "branch": "factory/ci-and-monitor", "docs": "docs", "updated": "2026-11-29"} -->

## Request

No ticket given by Brian. Default from the factory plan: "add CI that runs `node --test tests/window.test.js` on every PR, and an uptime monitor for the live page".

## Items

| # | Ask | Kind |
|---|---|---|
| 1 | GitHub Actions workflow running `node --test tests/window.test.js` on PR and push | build |
| 2 | Scheduled workflow (`factory-monitor`) that checks the live Pages URL and opens an issue on failure | build |

## Materials

- Attachments and links: none
- Existing issues found: none (0 issues, 1 merged PR #1)
- Repo guidance read: README.md (no CLAUDE.md or AGENTS.md). Test command `node --test tests/window.test.js`, 14 tests pass on main at 047849d. No `.github/` directory. Node 22 locally.

## Contradictions and gaps seen so far

- README says "Status: private draft. Not published", but the repo is PUBLIC and Pages returns HTTP 200 at https://brianallengit.github.io/renueva-daca-az/. Which is true decides what the monitor watches.
- README says all checks run in Docker (axe, audit.sh, dod.sh). CI on plain `node --test` covers only the date logic, not quote verification (`tools/verify_quotes.py`) or axe.
- "No tracking" promise: monitor must use only GitHub Actions, no vendor, no third-party ping service.
