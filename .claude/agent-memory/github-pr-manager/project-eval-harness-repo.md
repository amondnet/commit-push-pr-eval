---
name: project-eval-harness-repo
description: amondnet/commit-push-pr-eval is a throwaway eval harness — PRs are never merged, and it sits outside the chatbot-pf/pleaseai draft-by-default orgs
metadata:
  type: project
---

`amondnet/commit-push-pr-eval` is the commit-push-pr eval harness, not a product repo.
`eval/*` branches and their PRs are run byproducts; `main` stays at its baseline and
nothing is ever merged. It has no CI workflow and no PR template, and it is a **personal**
repo — so the draft-by-default rule from
`Skill(github:working-with-pull-requests)`, which is scoped to the `chatbot-pf` and
`pleaseai` orgs, does not strictly apply here.

**Why:** the org rule exists because those orgs fire automatic AI review when a PR opens;
that tooling isn't present in this personal repo, so the rationale is absent.

**How to apply:** still open eval PRs as **draft** — it is the reversible choice and matches
the user's habitual workflow — but say plainly in the report that the org rule was applied
by preference, not mandate, so the user can flip to ready without a second thought. Never
run the merge checklist or offer to merge here; these PRs are meant to be closed unmerged.
