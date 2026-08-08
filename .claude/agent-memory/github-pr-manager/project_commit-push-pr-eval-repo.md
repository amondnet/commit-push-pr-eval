---
name: commit-push-pr-eval-repo
description: PR conventions for amondnet/commit-push-pr-eval — no PR template, no CI, no stack tool, ready-by-default PRs
metadata:
  type: project
---

`amondnet/commit-push-pr-eval` is a personal-account eval harness repo: no repository PR template
(`find-templates.sh pr` → `kind: none`), no CI workflow, no stacked-PR tool tracking it, and nothing
is ever merged (`main` stays at baseline; `eval/*` branches and closed PRs are byproducts).

**Why:** it is not a `chatbot-pf`/`pleaseai` org repo, so the draft-by-default rule (those orgs run
automatic AI review on PR open) does not apply here.

**How to apply:** open PRs here **ready** (not draft) unless the user asks otherwise, fall back to the
generic skill PR body template, and do not expect CI checks when running the merge checklist.

Also note: `gh please pr create` succeeded here but printed nothing to stdout — verify with
`gh pr view <branch> --json number,url,isDraft` rather than trusting empty output as failure.
