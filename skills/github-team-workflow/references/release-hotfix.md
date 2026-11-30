# Release, Tagging, and Hotfix Workflow

Use this reference when cutting a release branch, tagging release candidates (`rc`) or production versions, promoting build artifacts, running a P0 hotfix, rolling back a release, or back-merging `main` into `dev`.

## Release flows by topology

- **AoneFlow (Clean-Base Selective Release):** Cut `release/vX.Y.Z` (or separate `-nonapp` / `-app` batches) from **remote `main`**, merge only selected clean `feat/*` / `epic/*` branches, tag `rc` -> `staging` QA -> `main` -> rebuild `dev` from new `main`. See [aoneflow.md](aoneflow.md) for selective assembly, `epic/*` rules, and rebuildable `dev` automation.
- **Scaled TBD (Release Flow):** Cut scheduled `release/vX.Y.Z` from **remote `main`** when code freeze or App store review is required (with incomplete features gated by Feature Flags). Fix bugs on `main` **first**, then `cherry-pick -x` into the active `release/vX.Y.Z` so fixes never regress in the next release. For continuous delivery or libraries without freeze branches, tag `main` directly or use `release-please`.
- **Dual-Trunk (`dev -> release/* -> main -> dev`):**

```text
1. Cut release/vX.Y.Z from dev (code freeze)
2. Fix freeze bugs via PR into release/vX.Y.Z
3. Tag vX.Y.Z-rc.1 on release/vX.Y.Z -> build artifact & auto-deploy staging
4. QA regression on staging
   ├── Failed -> fix via PR on release/vX.Y.Z -> tag vX.Y.Z-rc.2 -> re-verify
   └── Passed -> QA sign-off (apply qa-approved label before merging PR -> main)
5. Open PR release/vX.Y.Z -> main (Merge commit, 2 approvals incl. CODEOWNERS)
6. Tag vX.Y.Z on main merge commit -> create GitHub Release -> promote verified rc artifact to production (post-tag Environment approval gate)
7. Back-merge main -> dev via PR (Merge commit), clean up (or retain) release/vX.Y.Z per Ruleset policy, monitor production
```

### Freeze-period rules (`release/vX.Y.Z`)

- **Allowed:** bug fixes, documentation, version bumps, and changelog updates.
- **Forbidden:** new features and unrelated refactors (those continue merging into `dev` for the next release).
- **Protection and cleanup:** protect `release/*` with PR, 1 approval, `pr-dev.yml` CI, and no force push (see [repo-bootstrap.md](repo-bootstrap.md#github-rulesets-configuration)). If the team deletes `release/vX.Y.Z` after back-merging, put `Restrict deletions` in a separate lifecycle Ruleset bypassed by Maintainers / Release Managers (because `Automatically delete head branches` does not override `Restrict deletions`); otherwise keep `Restrict deletions` with `Bypass: None` and retain `release/*` branches.
- **Avoid duplicate sync conflicts:** commit freeze fixes via PR into `release/vX.Y.Z`. Do **not** cherry-pick every freeze fix individually back to `dev` if you will merge `main -> dev` at release end; for long freezes, periodically back-merge `release/vX.Y.Z` into `dev` with a Merge commit instead.
- **When `dev` requires branches to be up to date before merging:** If `dev` has received next-release commits after `release/vX.Y.Z` was cut, GitHub will block a direct `release/vX.Y.Z -> dev` PR until the head branch is updated. **Never** merge `dev` into `release/vX.Y.Z` (that leaks next-release code into the frozen branch). Instead, fetch explicitly, pin the remote commit SHAs via `FETCH_HEAD` (safe in `--single-branch` clones and immune to unpushed local `dev` commits), and chain commands with `&&` so nothing pushes if any step fails:
  ```bash
  git fetch origin release/v1.5.0 \
    && FREEZE_FULL_SHA=$(git rev-parse --verify 'FETCH_HEAD^{commit}') \
    && FREEZE_SHORT_SHA=$(git rev-parse --short "$FREEZE_FULL_SHA") \
    && SYNC_BRANCH="sync/release-v1.5.0-${FREEZE_SHORT_SHA}-to-dev" \
    && git fetch origin dev \
    && DEV_SHA=$(git rev-parse --verify 'FETCH_HEAD^{commit}') \
    && git switch --no-track -c "$SYNC_BRANCH" "$DEV_SHA" \
    && git merge --no-ff "$FREEZE_FULL_SHA" \
    && git push -u origin "$SYNC_BRANCH"
  ```
  Then open a PR `"$SYNC_BRANCH" -> dev` (titled `chore(sync): back-merge release/v1.5.0 into dev` so `title-lint` passes) and merge it with **Merge commit** (never Squash). `release/v1.5.0` stays untouched while `dev` receives the freeze fixes and full merge ancestry.

### Artifact promotion (build once, deploy everywhere)

To uphold **build once, promote across environments** despite `release/* -> main` creating a new Merge commit SHA:

1. **On `vX.Y.Z-rc.N` push:** Build and publish an immutable artifact (container image digest or signed tarball) tagged with `vX.Y.Z-rc.N` (and its source commit/tree hash), then deploy it to `staging`.
2. **On `vX.Y.Z` push on `main`:** Do **not** rebuild an untested artifact from scratch when deploying containers or compiled packages. Instead, verify the `main` commit tree matches the QA-approved `vX.Y.Z-rc.N` (or references the approved RC digest), re-tag/promote that exact immutable artifact to `vX.Y.Z`, and deploy it to `production` after Environment approval.
3. **Fallback for version-embedded builds:** If the target runtime embeds the Git tag string at compile time (for example, certain static frontend bundles or CLI binaries), document deterministic builds and pin lockfiles so staging and production builds remain reproducible.

## Tagging contract and SemVer

Tags are the contract between engineering and operations pipelines. Define tag patterns in one shared location (such as an `engineering` handbook) and require joint engineering + ops review before changing them.

| Tag pattern | Where to tag | Triggered action |
| --- | --- | --- |
| `vX.Y.Z-rc.N` (e.g. `v1.5.0-rc.1`) | Latest CI-green commit on `release/vX.Y.Z` (or `hotfix/*` if using RC-triggered staging) | Build immutable artifact and auto-deploy `staging` |
| `vX.Y.Z` (e.g. `v1.5.0`, `v1.5.1`) | CI-green merge commit on `main` | Create GitHub Release; enter `production` Environment approval gate; promote artifact |

Rules:
- Use annotated tags (`git tag -a`) with SemVer: `MAJOR` (breaking), `MINOR` (backward-compatible feature), `PATCH` (backward-compatible bug fix / hotfix).
- Never tag `dev`.
- Protect `v*` with two layered Tag Rulesets: an immutability Ruleset (`Restrict updates` + `Restrict deletions`, **no bypass**) and a separate creation Ruleset (`Restrict creations` only, bypassed by Maintainers / Release Managers); see [repo-bootstrap.md](repo-bootstrap.md#github-rulesets-configuration).
- **Tags are immutable:** If a local tag is wrong before push, delete and recreate locally. Once pushed, never delete or move it—increment `-rc.(N+1)` or publish a new `PATCH` version.
- **Changelog tooling:** In **AoneFlow** and **Dual-Trunk** workflows with manual `release/*` branches, use `git-cliff`, `conventional-changelog`, or GitHub's built-in `Generate release notes` rather than `release-please` or `semantic-release` (which expect single-trunk release PRs and conflict with manual `release/*` branches). Reserve `release-please` for **Scaled TBD** repositories without manual `release/*` branches.

### Tag commands

Always record the exact full commit SHA that passed CI and approval **before** running any tag command, fetch the target remote branch, verify that `FETCH_HEAD^{commit}` still matches that recorded SHA (aborting immediately if another commit landed in the meantime), and chain verification, tagging, and pushing with `&&`. This works in both full and `--single-branch` clones and ensures neither an unpushed local commit nor a newly merged commit can be tagged accidentally. If `git tag -a` fails because the tag name already exists locally, stop and inspect `git show --stat <tag>` to see which commit it points to; delete and recreate it only if that local tag was never pushed to `origin`.

**1. Tag a release candidate (`release/*` -> staging):**

```bash
# Set RC_APPROVED_SHA to the full CI-green commit SHA on release/v1.5.0
RC_APPROVED_SHA="<ci-green-release-commit-sha>" \
  && git fetch origin release/v1.5.0 \
  && REMOTE_RC_SHA=$(git rev-parse --verify 'FETCH_HEAD^{commit}') \
  && { [ "$REMOTE_RC_SHA" = "$RC_APPROVED_SHA" ] || { echo "Abort: remote release/v1.5.0 ($REMOTE_RC_SHA) != expected SHA ($RC_APPROVED_SHA)" >&2; false; }; } \
  && git show --stat "$RC_APPROVED_SHA" \
  && git tag -a v1.5.0-rc.1 "$RC_APPROVED_SHA" -m "rc: v1.5.0-rc.1" \
  && git push origin refs/tags/v1.5.0-rc.1
```

**Gate before production tag:** Wait for staging deployment, QA regression sign-off, release PR merge into `main`, green `main` CI, and explicit Release Manager / user approval on the release PR's exact full merge commit SHA (`APPROVED_SHA`) before running the production tag command below.

**2. Tag a production release or hotfix (`main` -> production):**

```bash
# Set APPROVED_SHA to the full merge commit SHA of the approved release/hotfix PR on main
APPROVED_SHA="<approved-main-merge-commit-sha>" \
  && git fetch origin main \
  && REMOTE_MAIN_SHA=$(git rev-parse --verify 'FETCH_HEAD^{commit}') \
  && { [ "$REMOTE_MAIN_SHA" = "$APPROVED_SHA" ] || { echo "Abort: remote main ($REMOTE_MAIN_SHA) != approved SHA ($APPROVED_SHA)" >&2; false; }; } \
  && git show --stat "$APPROVED_SHA" \
  && git tag -a v1.5.0 "$APPROVED_SHA" -m "release: v1.5.0" \
  && git push origin refs/tags/v1.5.0 \
  && git show --stat v1.5.0
```

## Production approval and separation of duties

- **QA sign-off timing and identity:** Keep pre-merge PR sign-off and post-tag deployment approval distinct. The default `qa-gate` job in `pr-main.yml` runs **before merging into `main`** and requires the `qa-approved` label (a lightweight signal that does not verify labeler identity). If designated QA identity must be enforced pre-merge, replace `qa-gate` in `pr-main.yml` with a QA team PR review requirement (`CODEOWNERS` / Ruleset) or an API check verifying an `APPROVED` review from a QA team member. A GitHub Environment approval gate runs **after** tagging at deployment time and does not satisfy `pr-main.yml`'s `qa-gate` label check unless `qa-gate` is removed or replaced.
- Enable **Prevent self-review** on the `production` GitHub Environment so the person who pushed the tag cannot approve their own deployment.
- Restrict the `production` Environment deployment policy to `main` and `v*` tags only.
- **GitHub platform constraint:** GitHub Environments' built-in Required Reviewers approves deployment as soon as **any single** listed reviewer approves; it does not enforce a 2-person quorum natively. If strict multi-person production approval is required, add a Custom Deployment Protection Rule or an external approval gate.

## Hotfix workflow (P0 production incidents)

1. **Create incident Issue:** Use the Hotfix template (`type:hotfix`, `priority:p0`) with impact, detection time, and immediate mitigation.
2. **Cut from remote `main` (never from `dev` or an unpushed local `main`):**
   ```bash
   git fetch origin main \
     && git switch --no-track -c hotfix/789-payment-crash "$(git rev-parse --verify 'FETCH_HEAD^{commit}')"
   ```
3. **Fix and add regression test:** Keep the patch minimal and targeted.
4. **Validate on `staging` before merging to `main`:**
   - Deploy via a hotfix RC tag (`v1.5.1-rc.1`) or an explicit `workflow_dispatch` on the staging workflow.
   - If a scheduled `release/*` is currently undergoing QA on `staging`, coordinate with QA/Release Manager to pause regular regression or use a secondary staging slot before deploying the hotfix.
5. **Merge into `main` (Merge commit):**
   - CI checks in `pr-main.yml` and at least 1 human approval remain strictly enforced by the platform.
   - **Layered Ruleset setup for expedited 1-reviewer hotfix:** Because GitHub Ruleset bypasses apply to an entire Ruleset (and cannot inspect whether a PR is truly P0), split `main` into two layered Rulesets (see [repo-bootstrap.md](repo-bootstrap.md#github-rulesets-configuration)): a **Mandatory Baseline** Ruleset enforcing 1 approval + required `pr-main.yml` CI with **no hotfix bypass**, and a **Standard Release Review** Ruleset enforcing 2 approvals + `CODEOWNERS` bypassed by a narrow Tech Lead / Release Manager team. Bypassing the second Ruleset waives both the 2nd approval and `CODEOWNERS` (move `CODEOWNERS` into the Baseline Ruleset if P0 hotfixes must still require Code Owner approval). Restrict bypass usage to P0 incidents by team policy and record every bypass in the incident Issue.
6. **Tag and deploy `PATCH` release:** Tag `v1.5.1` on remote `main` using the [Tag commands](#tag-commands) above, complete production approval, and monitor metrics.
7. **Back-merge to `dev` (mandatory):** Back-merge `main` to `dev` via a Merge commit PR (using a `sync/main-<short-sha>-to-dev` branch when `main` and `dev` have diverged, or `cherry-pick -x` only when selectively porting an isolated commit).
8. **Postmortem:** Add root cause, timeline, and follow-up test/alert tasks to the incident Issue.

## Back-merging `main -> dev` and cherry-pick rules

- **Default:** Always sync `main -> dev` with a **Merge commit** PR (opened automatically by `sync-main-to-dev.yml` when `dev` has not diverged). Never squash-merge `main -> dev`. When `main` and `dev` have diverged and `dev` enforces `Require branches to be up to date before merging`, `sync-main-to-dev.yml` skips the blocked direct PR and publishes copy-pasteable `sync/main-<short-sha>-to-dev` instructions in the Actions job summary (fetching `dev` and `main` via `FETCH_HEAD`, cutting `sync/*` from remote `dev`, running `git merge --no-ff <main-full-sha>`, and opening a Merge commit PR into `dev`) rather than merging `dev` into `main`.
- **When to use `cherry-pick`:** Only for porting an isolated commit to an older maintenance branch, rescuing a commit made on the wrong branch, or moving a single urgent fix when a full `main -> dev` merge is temporarily blocked.
- **When NOT to use `cherry-pick`:** Regular `dev -> main` releases or bulk commit transfers (cherry-pick creates new commit hashes and causes future merge conflicts).
- Always pass `-x` (and `-m 1` for merge commits):
  ```bash
  git fetch origin dev \
    && git switch --no-track -c sync/hotfix-789-to-dev "$(git rev-parse --verify 'FETCH_HEAD^{commit}')" \
    && git cherry-pick -x <commit-hash> \
    && git push -u origin sync/hotfix-789-to-dev
  ```

## Rollback rules

- **Immediate mitigation:** Redeploy the previous known-good production tag/digest through the ops pipeline.
- **Forward fix / code revert:** Revert the offending commit(s) via a `hotfix/*` PR to `main` and publish a new `PATCH` tag. Never delete or move an existing tag.

## Multi-repo and mobile App rollout order

When a release spans database schemas, backend services, web/admin portals, and mobile Apps (iOS / Android), never deploy App and backend simultaneously, and never ship the App first:

1. **Maintain backward compatibility (Expand-Contract):** Database migrations and backend APIs must remain compatible with currently live older App versions (which coexist during store review and user upgrade windows). Add nullable columns/new endpoints first; remove deprecated fields only after old App versions are retired.
2. **Staging compatibility smoke test (mandatory for App releases):** On `staging`, QA verifies **both** (a) the new App RC build against `staging` backend, and (b) the **currently live production App version** pointed at `staging` backend to prove zero regressions for existing users.
3. **Strict production rollout sequence:**
   - **Non-App batch:** `db` -> backend services (`go` / `node` / workers) -> web / admin frontend.
   - **App-coupled batch:** `db` -> backend services -> web / admin -> build production App pointing at `production` backend & submit to App Store / Play Store -> merge App `release/*` into `main` and tag `vX.Y.Z` after store approval.
4. Keep non-App batches and App-coupled batches on separate release trains (`release/vX.Y.Z-nonapp` vs `release/vX.Y.Z-app`) so backend/admin fixes are not blocked by mobile store review windows.

## Release checklist

Include this checklist in release PRs to `main`:

- [ ] All target Issues/PRs merged and CI green
- [ ] Staging regression passed and QA signed off (`qa-approved` or replacement QA gate)
- [ ] For App-coupled releases: legacy production App smoke-tested against `staging` backend
- [ ] Database migrations reviewed (Expand-Contract) and rollback path verified
- [ ] Environment variables, secrets, and Feature Flags confirmed
- [ ] Release Notes / Changelog / Release Manifest prepared
- [ ] Release window, rollout order, Release Manager, and rollback owner confirmed
- [ ] Post-release monitoring plan ready (error rates and core SLIs)
