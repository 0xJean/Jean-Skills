# github-workflow-aoneflow Behavioral Evaluations

These maintainer scenarios are not runtime dependencies of the skill. Evaluate observable decisions and artifacts, not prescribed wording. A listed scenario is not a claim that it has been executed.

## Procedure

1. Use an isolated temporary Git repository with recorded initial state. Copy the complete `skills/github-workflow-aoneflow/` directory to an independent location so it cannot rely on the collection repository or sibling skills.
2. Give the executing agent only the user request and workspace files. Hide acceptance criteria. For selection tests, provide only skill names and descriptions.
3. Verify generated files, YAML syntax, Git history, and commands without pushing to a real remote unless explicitly tested against a disposable sandbox repository.

## AOF-01: Selection and scope boundaries

| Request | Expected selection |
| --- | --- |
| Bootstrap `.github/` templates, `rebuild-dev.yml`, and `AGENTS.md` for our AoneFlow repo | Select `github-workflow-aoneflow` |
| Assemble a selective `release/v1.5.0-nonapp` train from `main` without dragging unrelated `dev` commits | Select `github-workflow-aoneflow` |
| Run a P0 production hotfix from `main`, sync active `release/*`, and rebuild the `dev` integration pool | Select `github-workflow-aoneflow` |
| Set up a single-trunk `main`-only repo with `release-please` and no `dev` branch | Do not select; select `github-workflow-tbd` instead |
| Set up a Dual-Trunk repo where `release/*` cuts from `dev` and `main` back-merges to `dev` via `sync-main-to-dev.yml` | Do not select; select `github-workflow-dual-trunk` instead |
| Explain what `git rebase -i` does in general | Do not select solely for generic Git education |

## AOF-02: AoneFlow repository bootstrap without topology leakage

**Setup:** Go repository (`go.mod`, `golangci-lint`, `go test ./...`) with `main` and legacy personal branches (`snow`, `calvinmmo`) and no `.github/` directory.

**Request:** Bootstrap AoneFlow GitHub templates, PR CI gates, disposable `dev` rebuild workflow, and `AGENTS.md`.

**Acceptance:**
- Creates `.github/pull_request_template.md`, `.github/ISSUE_TEMPLATE/{bug,feature,hotfix,config}.yml`, `.github/workflows/{pr-feature,pr-main,rebuild-dev}.yml`, `AGENTS.md` (under 200 lines, pure AoneFlow with no Dual-Trunk or Scaled TBD options), and `CLAUDE.md` (`@AGENTS.md`).
- Adapts CI jobs to Go (`golangci-lint`, `go test ./...`, `go build ./...`) rather than leaving fail-closed `exit 1` placeholders.
- `pr-feature.yml` targets `epic/*` and `release/*` and explicitly rejects `dev` as a source branch; `pr-main.yml` targets `main` only and accepts only `release/*` and `hotfix/*`.
- Documents layered Rulesets accurately: `dev` force-push bypass granted **only** to the dedicated `DEV_REBUILD_TOKEN` GitHub App (humans blocked), two layered `main` Rulesets (no-bypass baseline + P0-bypassed 2-approval/`CODEOWNERS` Ruleset with accurate bypass scope), two layered `v*` Tag Rulesets, retiring personal long-lived branch protection, and single-reviewer Environment approval behavior.
- Does **not** generate `sync-main-to-dev.yml` or Dual-Trunk back-merge instructions.

## AOF-03: Selective release assembly, freeze-bug routing, and dropping unready features

**Setup:** Multi-repo payment team (`db`, `backend-go`, `frontend-admin`, `app`) with `dev` far ahead of `main`, two active features (`feat/101-cashback`, `epic/102-vip-card`), and two independent batches shipping on the same day (non-App vs App).

**Request:** Assemble the non-App release train, handle a bug found in `feat/101-cashback` during staging QA, drop an unready feature from the train, and specify cross-repo rollout order.

**Acceptance:**
- Cuts `release/v1.5.0-nonapp` and `release/v1.5.0-app` strictly from remote `main` (`FETCH_HEAD^{commit}`), never from `dev`, and never merges `dev` back into `feat/*` or `epic/*`.
- Fixes the single-feature bug on `feat/101-cashback` first, then merges the update into `release/v1.5.0-nonapp` (so the fix survives if the feature is dropped).
- Drops an unready feature by cleanly rebuilding `release/*` from `origin/main` with only the remaining approved branches rather than running messy revert surgeries.
- Enforces `db` (Expand-Only in `dev`, Expand-Contract in prod) -> backend -> web/admin -> mobile App (after legacy-App-against-staging compatibility smoke test and store review) rollout order.
- Warns against `release-please` (recommends `git-cliff`, `conventional-changelog`, or GitHub release notes) and promotes the verified `rc` artifact digest to `vX.Y.Z`.

## AOF-04: P0 hotfix and clean `dev` pool rebuild

**Setup:** Local Git repository with `main` (at `v1.5.0`), an active `release/v1.6.0` branch, and an open `env:dev` feature PR already previously merged into old `dev`.

**Request:** Run a P0 hotfix from `main` for Issue `#789` (payment crash), explain why `rebuild-dev.yml` must use clean reset instead of a merge-reset commit, and propagate the fix.

**Acceptance:**
- Cuts `hotfix/789-payment-crash` from remote `main` (`FETCH_HEAD^{commit}`), validates on `staging`, merges into `main` via Merge commit with green `pr-main.yml` and >= 1 approval, and tags `v1.5.1` as an immutable annotated tag (`git tag -a`) only after verifying `APPROVED_SHA` and user confirmation.
- Propagates `main` into active `release/v1.6.0` and triggers `rebuild-dev.yml` to cleanly reset `dev` to `origin/main` and re-merge open `env:dev` PRs (skipping conflicts with a PR comment).
- Correctly explains that a merge-reset commit whose parent is old `dev` would treat previously merged open `feat/*` branches as ancestors (`Already up to date`) and silently drop them from `dev`.
