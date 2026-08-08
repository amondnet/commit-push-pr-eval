---
name: commit-push-pr-eval-repo
description: PR conventions for amondnet/commit-push-pr-eval — ready-by-default (not a chatbot-pf/pleaseai org repo), no PR template, no CI, nothing ever merged
metadata:
  type: project
---

`amondnet/commit-push-pr-eval` is an eval harness repo: `eval/*` branches and their PRs are
byproducts, `main` never advances past the baseline, and there is no CI workflow.

- PRs here are created **ready**, not draft — the org draft-by-default rule covers only
  `chatbot-pf` and `pleaseai` repos, and this one is personal-org.
- No repository PR template exists (`find-templates.sh pr` → `status: not-found`), so the
  generic skill template is the correct fallback.
- No stacked-PR tool tracks the repo (`detect-stack-tool.sh` is silent) — plain `gh`/`gh please`.
- The review plugin's `check-review-before-pr` hook fires on PR creation here in warn mode; it
  emits a notice but does not block, and `gh please pr create` succeeds silently (no stdout),
  so verify with `gh pr list --head <branch>` rather than assuming failure.

**Why:** The repo exists to exercise the commit → push → PR workflow, so its defaults differ
from the org repos this agent usually handles.
**How to apply:** When opening PRs here, skip `--draft`, skip issue linking (there are no open
issues), and confirm PR creation by listing rather than trusting empty command output.
