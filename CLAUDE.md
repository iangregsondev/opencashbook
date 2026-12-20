# opencashbook

## Workflow

For every change to files in this repo:

1. Open a GitHub issue first.
2. Work in a worktree, on a branch from `origin/main` numbered after the issue, such as `chore/1-short-name`.
3. Leave changes uncommitted until the maintainer has reviewed them. Commit, push and open a PR only after they say so.

## Agent skills

### Issue tracker

Issues and specs live in this repo's GitHub Issues, managed with the `gh` CLI. See `docs/agents/issue-tracker.md`.

### Triage labels

The five default labels: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human` and `wontfix`. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: one `GLOSSARY.md` and `docs/adr/` at the repo root, created when first needed. See `docs/agents/domain.md`.
