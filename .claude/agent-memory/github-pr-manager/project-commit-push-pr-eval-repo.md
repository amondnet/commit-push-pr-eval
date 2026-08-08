---
name: commit-push-pr-eval-pr-conventions
description: PR conventions for amondnet/commit-push-pr-eval — no PR template, no CI, non-org repo so PRs open ready (not draft)
metadata:
  type: project
---

`amondnet/commit-push-pr-eval` is an eval harness sandbox repo. PRs here open **ready, not draft**, and use the skill's generic PR body template.

**Why:** The draft-by-default rule is scoped to `chatbot-pf` / `pleaseai` org repos (they run automatic AI review on PR open). This repo is under the personal `amondnet` owner, so that rule does not apply. It also ships no repository PR template (`find-templates.sh pr` → `status: not-found`) and deliberately has no CI workflow, so there are no checks to gate a merge on. Branch content is docs-only by construction and nothing is ever merged — `main` stays at its baseline.

**How to apply:** Skip the `--draft` flag and the `/github:mark-pr-ready` follow-up line here; go straight to the generic template body. Do not wait for CI checks when validating a merge — there are none. Expect the review plugin's `check-review-before-pr` hook to emit a warn-level notice (no local review recorded) on `gh pr create`; it warns without blocking.
