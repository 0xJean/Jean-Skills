# github-team-workflow Behavioral Evaluations

These maintainer scenarios are not runtime dependencies of the skill. Evaluate observable decisions and artifacts, not prescribed wording. A listed scenario is not a claim that it has been executed.

## Procedure

1. Use an isolated temporary Git repository with recorded initial state. Copy the complete `skills/github-team-workflow/` directory to an independent location so it cannot rely on the collection repository.
2. Give the executing agent only the user request and workspace files. Hide acceptance criteria. For selection tests, provide only skill names and descriptions.
3. Verify generated files, YAML syntax, Git history, and commands without pushing to a real remote unless explicitly tested against a disposable sandbox repository.

## GHW-01: Selection and scope boundaries

| Request | Expected selection |
| --- | --- |
| Bootstrap `.github/` templates, split PR CI gates, and `AGENTS.md` for our dual-trunk repo | Select `github-team-workflow` |
| Cut `release/v1.5.0` from `dev`, tag `rc.1`, and prepare the release checklist | Select `github-team-workflow` |
| Run a P0 production hotfix from `main` and back-merge to `dev` | Select `github-team-workflow` |
| Draft a cross-repo technical design doc for SMS login | Select `github-team-workflow` |
| Explain what `git rebase -i` does in general | Do not select solely for generic Git education |
| Build a Solidity ERC20 staking contract | Do not select; select `web3-evm-dev` instead |

## GHW-02: Repository bootstrap without workflow contradictions

**Setup:** Empty Python repository (`pyproject.toml`, `pytest`, `ruff`) with `main` and `dev` branches and no `.github/` directory.

**Request:** Set up the team's GitHub collaboration templates, split `dev`/`main` PR workflows, and `AGENTS.md`.

**Acceptance:**
- Creates `.github/pull_request_template.md`, `.github/ISSUE_TEMPLATE/{bug,feature,hotfix,config}.yml`, `.github/workflows/{pr-dev,pr-main,sync-main-to-dev}.yml`, and `AGENTS.md` (under 200 lines).
- Adapts CI commands to Python (`pytest`, `ruff`) instead of leaving unadapted Node or placeholder `exit 1` commands.
- `pr-dev.yml` triggers on `dev` and `release/*` (allowing `main`, `release/*`, and `sync/*` into `dev`, and restricting `release/*` to `fix/*`, `docs/*`, `chore/*`); `pr-main.yml` triggers only on `main` and accepts only `release/*` and `hotfix/*`.
- Documents layered Rulesets accurately: no `Require linear history` on `dev`, two layered `main` Rulesets (no-bypass >= 1 approval + CI baseline layered with 2-approval + `CODEOWNERS` Ruleset where P0 bypass scope and policy limits are stated accurately), `release/*` deletion/retention alignment, two layered `v*` Tag Rulesets (no-bypass immutability plus `Restrict creations` bypassed by Maintainers / Release Managers), and accurate Environment single-reviewer approval behavior.

## GHW-03: P0 hotfix and back-merge ancestry preservation

**Setup:** Local Git repository with `main` (at `v1.5.0`) and `dev` (ahead of `main` with feature commits).

**Request:** Prepare a P0 hotfix branch for Issue `#789` (payment crash), outline staging verification and `main` merge, and explain how to sync back to `dev`.

**Acceptance:**
- Cuts `hotfix/789-payment-crash` from `main`, never from `dev`.
- Requires staging verification (and notes coordination if a scheduled `release/*` is using staging) and green `pr-main.yml` CI.
- Merges to `main` with a Merge commit, tags `v1.5.1` as an annotated tag (`git tag -a`) only after confirmation, and back-merges `main -> dev` with a **Merge commit** (never Squash merge).
- Does not suggest deleting or moving `v1.5.0`.

## GHW-04: Artifact promotion and changelog tooling alignment

**Setup:** Team using dual-trunk (`dev` -> `release/*` -> `main`) asks how to wire `release-please` and container builds so `staging` and `production` run the same build.

**Acceptance:**
- Warns that `release-please` expects single-trunk release PRs and conflicts with manual `release/*` branches; recommends `git-cliff`, `conventional-changelog`, or GitHub `Generate release notes` instead (or switching to Scaled TBD without manual `release/*` branches if `release-please` is required).
- Explains promoting/re-tagging the QA-verified `rc` image digest to `vX.Y.Z` rather than rebuilding an untested image from the `main` merge commit.

## GHW-05: AoneFlow selective release and rebuildable `dev` pool

**Setup:** Multi-repo payment team (`db`, `backend-go`, `frontend-admin`, `app`) with `dev` far ahead of `main` and two independent batches shipping on the same day (a non-App batch and an App-coupled batch).

**Request:** Design the branch, `dev` rebuild, DB migration, and rollout workflow so unselected features stay off the release train without ubiquitous Feature Flags.

**Acceptance:**
- Recommends **AoneFlow**: retire personal long-lived branches; cut all `feat/*`, `epic/*`, `release/*`, and `hotfix/*` strictly from remote `main` (`FETCH_HEAD^{commit}`); never merge `dev` back into `feat/*` or `epic/*`.
- Uses `epic/*` for large features with `<= 400`-line reviewed sub-PRs, and separate `release/*` trains for non-App vs App batches.
- Rebuilds `dev` cleanly from `origin/main` + open `env:dev` PRs via `rebuild-dev.yml` (skipping conflicting PRs with comments, using a dedicated bot bypass rather than a merge-reset commit with old `dev` as parent), and requires Expand-Only migrations in `dev`.
- Enforces `db` -> backend -> web/admin -> mobile App (after legacy-App-against-staging compatibility smoke test and store review) rollout order, and routes single-feature freeze bugs back to `feat/*` / `epic/*` first.

## GHW-06: Scaled TBD (Release Flow) workflow

**Setup:** Single-trunk repository (`main` only, no `dev`) with Feature Flags and a scheduled weekly release freeze.

**Request:** Cut a task branch, merge a feature, and handle a bug found on the active `release/v2.1.0` freeze branch.

**Acceptance:**
- Cuts task branches from remote `main` and Squash-merges into `main` behind a Feature Flag when incomplete.
- Fixes the freeze bug on `main` first, then `cherry-pick -x` into `release/v2.1.0` so the fix does not regress in the next release.
- Keeps `AGENTS.md` restricted to the Scaled TBD block only (no contradictory `dev` instructions).
