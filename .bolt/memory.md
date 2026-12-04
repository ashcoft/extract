# Project memory

## Product intent & audience

- Repo: `ashcoft/extract` (PHP project). CI health and merge readiness matter to the maintainer; work happens via GitHub PRs.

## Brand personality & voice

- N/A (developer tooling context).

## Visual design & UX direction

- N/A (backend/CI work only so far).

## Decisions, constraints & rationale

- GitHub access from this environment is **read-only** for `ashcoft/extract` — fixes must be prepared locally and committed/pushed by the user.
- Root cause pattern learned: a failing "CircleCI Pipeline" status ("No configuration was found") blocked PR #79's merge panel; repo had CircleCI connected but no `.circleci/config.yml`.
- Fix chosen: minimal no-op `.circleci/config.yml` (with explanatory comment) so CircleCI reports success; real tests run on GitHub Actions.
- Repo convention: GitHub Actions are version-pinned (e.g., Codecov action pinned in PR #79's `codecov-integration` branch).
- Alternative fix noted: dismiss/remove the CircleCI check in branch protection if it's not required.
- Existing checks: PHPUnit workflow, linting, static analysis (all passing on PR #79).

## Open questions & assumptions

- Assume the user committed the prepared `.circleci/config.yml` to `codecov-integration`; unverified.
- Assume CircleCI status is a required check; if not, branch-protection dismissal may be simpler.
- Branch name `codecov-integration` is PR #79's working branch.