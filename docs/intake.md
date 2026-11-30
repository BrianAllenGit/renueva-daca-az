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

## Stage 2: Orient (answers recorded 2026-11-29)

**Central string:** Every pull request to renueva-daca-az runs the window tests and the quote verification in GitHub Actions, a scheduled GitHub Actions check opens a plain issue (and pages no one) when the live page stops answering, and the README says the site is live.

**Fit check**

- Conflicts: no `.github/`, no open issues, one merged PR. No conflict.
- Conventions to follow: no CI convention exists yet. `package.json` has `"test": "node --test tests/window.test.js"`. No analytics or third-party services (README privacy promise), so Actions only. Conventional commit prefixes (`feat:`, `docs:`) per git log.
- Access and tools: `gh` has `repo` scope. No `monitor` label exists; the monitor workflow creates it (`issues: write`). `tools/verify_quotes.py` uses only the Python standard library, so CI needs no Docker (README says all checks run in Docker; that is true for axe and Lighthouse only).
- Contradictions inside the intake: README "private draft, not published" against a public repo with Pages returning HTTP 200.

**Brian's answers (2026-11-30)**

1. The site is live: fix the README. Same PR.
2. The ticket default stands: CI runs window tests on PR, plus a GitHub Actions uptime monitor.
3. CI also runs `tools/verify_quotes.py`.
4. Clean-room denylist at `~/.config/factory-cleanroom/denylist.txt`.
5. Run to completion, including public issues and the PR. Merge stays with Brian (PIN card).

**Constraints from Brian:** pinned action versions, least-privilege `permissions:`, the monitor opens an issue on failure and nothing more (no paging, no third-party service).
