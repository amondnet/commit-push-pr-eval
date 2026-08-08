---
name: repo-commit-push-pr-eval
description: PR conventions for amondnet/commit-push-pr-eval — personal repo, so the chatbot-pf/pleaseai draft-by-default rule does not apply; no PR template, no CI, nothing merges to main
metadata:
  type: project
---

`amondnet/commit-push-pr-eval` is a personal (non-org) eval harness repo for the
commit-push-pr workflow.

- The draft-by-default rule is scoped to `chatbot-pf` / `pleaseai` orgs, so PRs here
  are created **ready**, not draft, unless the caller asks otherwise.
- No PR template exists (`find-templates.sh pr` → `status: not-found`); use the
  skill's generic template.
- No CI workflow by design — merge validation has no checks to wait on.
- The repo has no open issues, so there is normally nothing to link with `Closes #N`
  and no Asana URLs to carry over.

**Why:** Applying the org draft default to a personal repo would add a pointless
ready-flip step, and hunting for templates/CI/issues here always comes back empty.

**How to apply:** When opening or merging a PR in this repo, skip `--draft`, skip the
Asana/issue-linking lookups after one empty check, and do not block a merge on CI.
