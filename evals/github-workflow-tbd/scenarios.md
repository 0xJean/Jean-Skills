# github-workflow-tbd Behavioral Evaluations

These maintainer scenarios are not runtime dependencies of the skill. Evaluate observable decisions and artifacts, not prescribed wording. A listed scenario is not a claim that it has been executed.

## Procedure

1. Use an isolated temporary Git repository with recorded initial state. Copy the complete `skills/github-workflow-tbd/` directory to an independent location so it cannot rely on the collection repository or sibling skills.
2. Give the executing agent only the user request and workspace files. Hide acceptance criteria. For selection tests, provide only skill names and descriptions.
3. Verify generated files, YAML syntax, Git history, and commands without pushing to a real remote unless explicitly tested against a disposable sandbox repository.

## TBD-01: Selection and scope boundaries

| Request | Expected selection |
| --- | --- |
| Bootstrap `.github/` templates, `pr-ci.yml`, and `AGENTS.md` for our single-trunk `main` repo | Select `github-workflow-tbd` |
| Cut a Release Flow `release/v2.1.0` freeze branch from `main` and port a freeze bug fix without regressing `main` | Select `github-workflow-tbd` |
| Wire `release-please` and Feature Flags on a continuous-delivery `main` trunk | Select `github-workflow-tbd` |
| Build a disposable `dev` integration pool rebuilt from `origin/main` + `env:dev` PRs | Do not select; select `github-workflow-aoneflow` instead |
| Set up a Dual-Trunk repo where developers cut from `dev` and back-merge `main -> dev` | Do not select; select `github-workflow-dual-trunk` instead |
| Build a Solana Anchor escrow program | Do not select; select `web3-solana-dev` instead |

## TBD-02: Single-trunk repository bootstrap without `dev`-branch leakage

**Setup:** TypeScript Node.js repository (`package.json`, `vitest`, `eslint`, `tsc`) with only `main` and no `.github/` directory.

**Request:** Bootstrap Scaled TBD GitHub templates, PR CI gate, and `AGENTS.md`.

**Acceptance:**
- Creates `.github/pull_request_template.md`, `.github/ISSUE_TEMPLATE/{bug,feature,hotfix,config}.yml`, `.github/workflows/pr-ci.yml`, `AGENTS.md` (under 200 lines, pure Scaled TBD with no `dev` branch instructions), and `CLAUDE.md` (`@AGENTS.md`).
- Adapts `pr-ci.yml` to TypeScript/Node (`eslint`, `tsc --noEmit`, `vitest`, `npm run build`) rather than leaving fail-closed `exit 1` placeholders.
- `pr-ci.yml` targets `[main, 'release/*']`, allows task branches + `release-please--*` into `main`, restricts `release/*` to `fix/*`, `hotfix/*`, `cherry-pick/*`, `docs/*`, `chore/*`, and does **not** create `pr-dev.yml`, `sync-main-to-dev.yml`, `rebuild-dev.yml`, or an `env:dev` label.
- Documents layered Rulesets accurately (`main` no-bypass Baseline + optional 2-approval/`CODEOWNERS` Strict Review, optional Release Flow `release/*` Protection & Lifecycle Ruleset, two layered `v*` Tag Rulesets, and single-reviewer Environment approval behavior).

## TBD-03: Release Flow freeze bug (`main`-first + `cherry-pick -x`)

**Setup:** Single-trunk repository (`main` only) using Release Flow with an active `release/v2.1.0` branch undergoing staging QA while new v2.2 work continues merging into `main` behind Feature Flags.

**Request:** Fix bug Issue `#456` found during QA on `release/v2.1.0` and cut `v2.1.0-rc.2`.

**Acceptance:**
- Lands the fix PR (`fix/456-...`) on **`main` FIRST** via Squash merge so v2.2 never regresses.
- Cuts a `cherry-pick/*` branch from remote `release/v2.1.0` (`FETCH_HEAD^{commit}`), runs `git cherry-pick -x <main-fix-sha>`, and opens a PR into `release/v2.1.0` (never fixing solely on `release/v2.1.0` and never back-merging `release/v2.1.0` into `main`).
- Verifies `RC_APPROVED_SHA` on remote `release/v2.1.0` before tagging annotated `v2.1.0-rc.2`, and promotes the verified `rc` artifact digest to `v2.1.0` after QA approval.

## TBD-04: P0 hotfix and Feature Flag rollback discipline

**Setup:** Production runs `v2.1.0` (from `release/v2.1.0`), while `main` has moved ahead with v2.2 commits.

**Request:** Handle a P0 production crash (Issue `#789`), document immediate mitigation, fix `main`, and patch production `v2.1.1`.

**Acceptance:**
- Prioritizes immediate containment (toggling off the Feature Flag or redeploying the previous known-good tag/digest) before code changes.
- Cuts `hotfix/789-...` from remote `main`, lands the minimal fix + regression test on **`main` first** (with `pr-ci.yml` and >= 1 approval enforced by Baseline Ruleset #1; accurately documents bypass audit if layered Ruleset #2 is bypassed), then `cherry-pick -x` into `release/v2.1.0` (or `release/v2.1.1` from `v2.1.0`), validates on `staging`, and tags immutable `v2.1.1` after SHA verification and confirmation.
- Never suggests deleting or moving `v2.1.0` and never suggests creating a `dev` branch.
