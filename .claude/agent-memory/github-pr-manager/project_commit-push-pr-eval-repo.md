---
name: commit-push-pr-eval-repo
description: amondnet/commit-push-pr-eval is a throwaway eval harness repo — no PR template, no CI, nothing is ever merged
metadata:
  type: project
---

`amondnet/commit-push-pr-eval` exists only to exercise the commit → push → PR workflow. `main` stays at a
baseline README; `eval/*` branches and their PRs are byproducts and are never merged. The repo has **no**
PR template (`find-templates.sh pr` → `status: not-found`) and **no** CI workflow, by design.

**Why:** the README states this explicitly — the scenario deliberately gates on nothing, so CI-green checks
and template resolution will always come up empty here.

**How to apply:** fall straight through to the generic PR body template, and do not wait on or report missing
CI checks as a problem. The owner is `amondnet` (personal), not `chatbot-pf`/`pleaseai`, so the org
draft-by-default rule does not strictly apply — but eval runs still expect draft PRs unless `--ready` is
passed. See [[pr-draft-default]] if that convention is ever generalized.
