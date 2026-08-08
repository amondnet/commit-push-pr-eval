---
name: gh-please-pr-create-silent
description: gh please pr create can succeed while printing nothing — verify with gh pr list instead of retrying
metadata:
  type: project
---

`gh please pr create` in this environment exits 0 and prints **no output** (no PR URL) on success.

**Why:** Observed on 2026-08-08 creating PR #4 in `amondnet/commit-push-pr-eval`; the PR existed even though the command emitted nothing. Treating the silence as a failure and re-running risks a duplicate PR or a confusing error.

**How to apply:** After `gh please pr create`, confirm with
`gh pr list --head <branch> --state all --json number,url,isDraft,state`
and report the URL from there. Never retry creation based on empty stdout alone.
