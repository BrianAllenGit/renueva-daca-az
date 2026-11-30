# Plan: CI and uptime monitor

Spec: docs/specs/2026-11-30-ci-and-monitor-design.md

### Task 1: CI workflow for window tests and quote verification

Add `.github/workflows/ci.yml` running `node --test tests/window.test.js` and `python3 tools/verify_quotes.py` on pull_request and push to main. Pinned actions, `permissions: contents: read`, a job timeout, and a concurrency group.

### Task 2: Uptime monitor workflow

Add `.github/workflows/monitor.yml`: hourly schedule plus workflow_dispatch, curl the live URL and check expected text, open one `monitor` issue on failure only. Pinned actions (none needed if no action is used), `permissions: contents: read, issues: write`.

### Task 3: README and docs say the site is live

Replace "private draft, not published" with the live status and address. Document CI and the monitor in the Checks section. Fix "planned"/"not live" wording in docs/DEFINITION-OF-DONE.md.
