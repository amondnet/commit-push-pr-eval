---
name: eval-repo-pr-conventions
description: amondnet/commit-push-pr-eval PR conventions — ready-by-default (not a draft-default org), no PR template, no CI, nothing ever merged
metadata:
  type: project
---

`amondnet/commit-push-pr-eval` is an eval harness repo: PRs are created on `eval/*`
branches, `main` never advances past its baseline, and no PR is meant to be merged.
There is no repository PR template (`find-templates.sh pr` → `status: not-found`) and
no CI workflow, so the merge checklist's CI gate has nothing to observe.

**Why:** The repo exists to exercise the commit → push → PR workflow, not to ship code.
The README states explicitly that eval branches and closed PRs are byproducts.

**How to apply:** Open PRs here **ready, not draft** — the draft-by-default rule is
scoped to `chatbot-pf` / `pleaseai` orgs, and `amondnet/*` is neither. Fall back to the
generic PR body template. Do not wait on CI checks or propose merging.
