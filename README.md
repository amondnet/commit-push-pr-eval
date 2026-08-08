# commit-push-pr-eval

Sandbox repository for the `github:commit-push-pr` skill measurement harness
(`benchmarks/skill-evals/commit-push-pr/` in `chatbot-pf/engineering-standards`).

Each run starts from a fresh clone, creates a local `eval/*` branch with an
**uncommitted, docs-only** change, and lets the measured session commit, push, and open
the PR. The runner then reads the outcome from the GitHub API and closes the PR again.

There is no CI workflow here on purpose — nothing in the scenario gates on checks.

Lines below this one are appended by eval runs; `eval/*` branches and closed PRs are
eval byproducts. Nothing is ever merged, so `main` stays at this baseline.

- eval run 20260808-231235-A-10
