# Design: CI and uptime monitor

## Central string

Every pull request to renueva-daca-az runs the window tests and the quote verification in GitHub Actions, a scheduled GitHub Actions check opens a plain issue (and pages no one) when the live page stops answering, and the README says the site is live.

## Decisions (from docs/intake.md, Brian's answers)

- CI: `.github/workflows/ci.yml`, on pull_request and on push to main. Runs `node --test tests/window.test.js` and `python3 tools/verify_quotes.py`. No Docker (stdlib only). `permissions: contents: read`.
- Monitor: `.github/workflows/monitor.yml`, scheduled hourly plus manual. `curl` the live URL and check the page still has the expected H1 text. On failure, open one issue labeled `monitor` unless one is open. `permissions: contents: read, issues: write`. No third-party service.
- Every action pinned to a full commit SHA with the version in a comment. No `latest`.
- README: Status line says the site is live at https://brianallengit.github.io/renueva-daca-az/, Deploy section and Checks section mention CI and the monitor. Docs that say "not live" are updated to match.
- Privacy promise unchanged: the monitor only requests the public page from GitHub's runners and stores nothing.

## Out of scope

axe, Lighthouse and screenshots stay local in Docker.
