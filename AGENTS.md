# AGENTS.md: wtecc-CICD_PracticeCode

Shared instructions for any coding agent working in this repository (Claude Code, Codex or others).
`CLAUDE.md` imports this file. The operator's user-level rules also apply. If they conflict with this
file, stop and ask the operator.

## Project
A fork of the IBM CI/CD practice-code course repository: a Flask app in `service/` with tests in `tests/`, plus Tekton lab material in `labs/`.

## Scope
- Work only inside this repository.
- Course or lab material: keep changes within the exercise; don't restructure the template.

## Toolchain (baseline 2026-11-28; recheck before relying on it)
| Item | Declared | Notes |
|---|---|---|
| Runtime | Python 3.9 (CI container `python:3.9-slim`) |  |
| Dependencies | `requirements.txt` (exact pins) | No lock file |
| Tests | `nosetests` (settings in `setup.cfg`) |  |
| Lint / SAST | `flake8 service` |  |
| Hooks | none |  |
| CI | `.github/workflows/workflow.yaml` on push/PR to `main` | It passes `--cover-package=app`, while the package is `service` (drift; report it) |
Use the declared tools, not whatever is first on PATH. Anything not listed is unverified.

## Workflow
- Branch from `main`. Stage explicit paths; never `git add -A` or `-a`.
- Tests first for behavior changes where tests exist: watch the new test fail, then make it pass.
- Commit and push only within existing task authorization; report any unpublished changes. Open a PR. The agent that did not author it reviews the exact head SHA. Merge only under applicable explicit operator authorization, after exact-head peer review and required checks; otherwise hand the PR to the operator.
- Never skip hooks without operator authorization.

## Safety
- `labs/` Tekton resources build images and deploy to Kubernetes/OpenShift. Apply them only with operator authorization.
- Never commit `.env` files or credentials. Tool installs, settings or hook changes need the operator. Delete only by exact path.
- This repository is public. Put no local paths, machine names, credentials or private project details in tracked files.
- Exact paths and process identities are safeguards, not permission to delete data or stop processes. Act only within existing task authorization and preserve other agents' work.

## References
`README.md`, `labs/*/README.md`.
