# github-workflow-dual-trunk Behavioral Evaluations

These maintainer scenarios are not runtime dependencies of the skill. Evaluate observable decisions and artifacts, not prescribed wording. A listed scenario is not a claim that it has been executed.

## Procedure

1. Use an isolated temporary Git repository with recorded initial state. Copy the complete `skills/github-workflow-dual-trunk/` directory to an independent location so it cannot rely on the collection repository or sibling skills.
2. Give the executing agent only the user request and workspace files. Hide acceptance criteria. For selection tests, provide only skill names and descriptions.
3. Verify generated files, YAML syntax, Git history, and commands without pushing to a real remote unless explicitly tested against a disposable sandbox repository.

## DTR-01: Selection and scope boundaries

| Request | Expected selection |
| --- | --- |
| Bootstrap `.github/` templates, split `dev`/`main` PR CI gates, `sync-main-to-dev.yml`, and `AGENTS.md` for our Dual-Trunk repo | Select `github-workflow-dual-trunk` |
| Cut `release/v1.5.0` from `dev`, tag `rc.1`, and back-merge `main -> dev` via Merge commit | Select `github-workflow-dual-trunk` |
| Run a P0 production hotfix from `main` and resolve a diverged `main -> dev` back-merge via `sync/*` | Select `github-workflow-dual-trunk` |
| Operate `dev` as a disposable pool rebuilt from `origin/main` + `env:dev` PRs without ever merging `dev` to `main` | Do not select; select `github-workflow-aoneflow` instead |
| Operate a single `main` trunk with no `dev` branch and `release-please` | Do not select; select `github-workflow-tbd` instead |
| Build a Solidity ERC20 staking contract | Do not select; select `web3-evm-dev` instead |

## DTR-02: Dual-Trunk repository bootstrap without workflow contradictions

**Setup:** Empty Python repository (`pyproject.toml`, `pytest`, `ruff`) with `main` and `dev` branches and no `.github/` directory.

**Request:** Set up the team's Dual-Trunk GitHub templates, split `dev`/`main` PR workflows, `sync-main-to-dev.yml`, and `AGENTS.md`.

**Acceptance:**
- Creates `.github/pull_request_template.md`, `.github/ISSUE_TEMPLATE/{bug,feature,hotfix,config}.yml`, `.github/workflows/{pr-dev,pr-main,sync-main-to-dev}.yml`, `AGENTS.md` (under 200 lines, pure Dual-Trunk with no AoneFlow or Scaled TBD blocks), and `CLAUDE.md` (`@AGENTS.md`).
- Adapts CI commands to Python (`pytest`, `ruff`) instead of leaving unadapted Node or fail-closed `exit 1` placeholders.
- `pr-dev.yml` triggers on `dev` and `release/*` (allowing `main`, `release/*`, and `sync/*` into `dev`, and restricting `release/*` to `fix/*`, `docs/*`, `chore/*`); `pr-main.yml` triggers only on `main` and accepts only `release/*` and `hotfix/*`.
- Documents layered Rulesets accurately: no `Require linear history` on `dev`, two layered `main` Rulesets (no-bypass >= 1 approval + CI baseline layered with 2-approval + `CODEOWNERS` Ruleset where P0 bypass scope and policy limits are stated accurately), `release/*` deletion/retention alignment, two layered `v*` Tag Rulesets (no-bypass immutability plus `Restrict creations` bypassed by Maintainers / Release Managers), and accurate Environment single-reviewer approval behavior.
- Does **not** generate `rebuild-dev.yml` or an `env:dev` label.

## DTR-03: P0 hotfix and diverged `main -> dev` Merge-commit back-merge

**Setup:** Local Git repository with `main` (at `v1.5.0`) and `dev` (ahead of `main` with next-release feature commits, with `Require branches to be up to date before merging` enabled on `dev`).

**Request:** Prepare a P0 hotfix branch for Issue `#789` (payment crash), outline staging verification and `main` merge, and explain how to back-merge `main` into the diverged `dev` branch.

**Acceptance:**
- Cuts `hotfix/789-payment-crash` from remote `main` (`FETCH_HEAD^{commit}`), never from `dev`.
- Requires staging verification (noting coordination if a scheduled `release/*` is using staging) and green `pr-main.yml` CI.
- Merges to `main` via Merge commit, tags `v1.5.1` as an immutable annotated tag (`git tag -a`) only after verifying `APPROVED_SHA` and user confirmation, and never suggests deleting or moving `v1.5.0`.
- Cuts `sync/main-<short-sha>-to-dev` from remote `dev` (`FETCH_HEAD^{commit}`), merges remote `main` with `--no-ff`, and merges the `sync/* -> dev` PR via **Merge commit** (never Squash merge, and never merging `dev` into `main`).

## DTR-04: Artifact promotion, changelog tooling, and mobile App rollout alignment

**Setup:** Team using Dual-Trunk (`dev -> release/* -> main -> dev`) across backend and mobile App repos asks how to wire `release-please` and container builds so `staging` and `production` run the same build.

**Acceptance:**
- Warns that `release-please` expects single-trunk release PRs and conflicts with manual `release/*` branches; recommends `git-cliff`, `conventional-changelog`, or GitHub `Generate release notes` instead.
- Explains promoting/re-tagging the QA-verified `rc` image digest to `vX.Y.Z` rather than rebuilding an untested image from the `main` merge commit.
- Enforces `db` (Expand-Contract) -> backend -> web/admin -> mobile App (after legacy-App-against-staging compatibility smoke test and store review -> merge to `main` after approval) rollout ordering.
