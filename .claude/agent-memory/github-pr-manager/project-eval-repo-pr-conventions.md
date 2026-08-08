---
name: eval-repo-pr-conventions
description: PR conventions for amondnet/commit-push-pr-eval — draft-first despite being outside chatbot-pf/pleaseai, no PR template, no CI
metadata:
  type: project
---

`amondnet/commit-push-pr-eval` PRs are created as **draft** with a generic body from
`github:working-with-pull-requests`, and are never merged.

**Why:** The repo is an eval harness for the commit-push-pr workflow. It sits under the
personal `amondnet` org, so the skill's chatbot-pf/pleaseai draft-by-default rule does not
literally apply — but callers direct draft-first anyway, and drafting is the reversible
choice (a ready PR can trigger AI review). It has no PR template (`find-templates.sh` →
`status: not-found`) and no CI workflow by design, so there are no checks to gate on.

**How to apply:** Create with `--draft`, generic Summary/Changes/Test Plan body, no issue
link (eval branches are not issue-linked), and do not wait on or report CI status.
