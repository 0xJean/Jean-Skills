# Scaled TBD Release, Tagging, and Hotfix Workflow

Use this reference when shipping continuously from `main`, cutting a Release Flow freeze branch (`release/vX.Y.Z`) from `main`, cherry-picking freeze fixes from `main`, tagging `rc` or formal versions, promoting verified artifacts, running a P0 hotfix, coordinating multi-repo/mobile App rollouts, or rolling back a release.

## Two release modes in Scaled TBD

Choose the release mode that matches the repository's delivery cadence:

### Mode A: Continuous Delivery (direct from `main`)

Best for backend services, web apps, and libraries without manual freeze windows:

```text
1. Merge small, Feature-Flagged PRs into main via Squash merge
2. main CI builds immutable artifact & auto-deploys staging/preview
3. Tag vX.Y.Z on CI-green main commit (or merge release-please PR -> tag vX.Y.Z)
4. Create GitHub Release -> promote verified staging artifact to production (Environment approval gate)
```

- Automated release tools such as `release-please` fit Mode A cleanly (`pr-ci.yml` allows `release-please--*` branches targeting `main`).

### Mode B: Release Flow (scheduled `release/vX.Y.Z` cut from `main`)

Best for scheduled release trains, regulated QA sign-off, or mobile Apps requiring store review:

```text
1. Cut release/vX.Y.Z from remote main (code freeze; incomplete features stay behind Feature Flags)
2. Tag vX.Y.Z-rc.1 on release/vX.Y.Z -> build immutable artifact & auto-deploy staging
3. QA regression on staging (plus legacy-App smoke test for App-coupled batches)
   ├── Bug found -> fix on main FIRST (PR -> main) -> cherry-pick -x into release/vX.Y.Z via PR -> tag rc.2
   └── Passed -> QA sign-off
4. Tag vX.Y.Z directly on the QA-verified release/vX.Y.Z commit -> create GitHub Release -> promote verified rc artifact to production (post-tag Environment approval gate)
5. Never merge release/vX.Y.Z back into main (every fix is already on main); retain or delete release/vX.Y.Z per Ruleset policy
```

- **Changelog tooling for Mode B:** When using manual Release Flow `release/*` branches, use `git-cliff`, `conventional-changelog`, or GitHub's built-in `Generate release notes` rather than `release-please` (which assumes release PRs directly on `main`).

## Release Flow freeze rules (`main`-first + `cherry-pick -x`)

1. **Cut from remote `main`:**
   ```bash
   git fetch origin main \
     && git switch --no-track -c release/v1.5.0 "$(git rev-parse --verify 'FETCH_HEAD^{commit}')" \
     && git push -u origin release/v1.5.0
   ```
2. **Fix on `main` FIRST, then `cherry-pick -x` into `release/vX.Y.Z`:**
   - Open and merge the fix PR (`fix/<id>-<slug>`) into **`main`** first so the next release never regresses.
   - Record the Squash commit SHA on `main` (`MAIN_FIX_SHA`), then cut a cherry-pick branch from remote `release/v1.5.0` and open a PR into `release/v1.5.0`:
     ```bash
     MAIN_FIX_SHA="<merged-fix-sha-on-main>" \
       && git fetch origin main \
       && git fetch origin release/v1.5.0 \
       && git switch --no-track -c cherry-pick/v1.5.0-fix-456 "$(git rev-parse --verify 'FETCH_HEAD^{commit}')" \
       && git cherry-pick -x "$MAIN_FIX_SHA" \
       && git push -u origin cherry-pick/v1.5.0-fix-456
     ```
   - Open PR `cherry-pick/v1.5.0-fix-456 -> release/v1.5.0`, wait for `pr-ci.yml` + 1 approval, merge, and tag `v1.5.0-rc.(N+1)`.
3. **Only narrow exceptions skip `main`:** Truly release-branch-only version/changelog bumps (if not kept on `main`) may go directly into `release/*` via `chore/*` or `docs/*` PRs.
4. **Protection and cleanup:** Protect `release/*` with PR, 1 approval, `pr-ci.yml` checks, and no force push (see [repo-bootstrap.md](repo-bootstrap.md#github-rulesets-configuration)). Put `Restrict deletions` in a separate Lifecycle Ruleset bypassed by Maintainers / Release Managers if cleaning up old release branches after retirement, or retain them with `Bypass: None`.

## Artifact promotion (build once, deploy everywhere)

1. **On staging / `vX.Y.Z-rc.N` build:** Build and publish an immutable artifact (container image digest or signed tarball) tied to its verified commit SHA/tree hash, then deploy it to `staging`.
2. **On `vX.Y.Z` production tag:** Do **not** rebuild an untested artifact from scratch. Verify the tagged commit matches the QA-approved `rc` / staging commit, re-tag/promote that exact immutable artifact digest to `vX.Y.Z`, and deploy it to `production` after Environment approval.
3. **Fallback for version-embedded builds:** If the target runtime embeds the Git tag string at compile time, document deterministic builds and pin lockfiles so staging and production builds remain reproducible.

## Tagging contract and SemVer

Tags are the contract between engineering and operations pipelines. Define tag patterns in one shared location (such as an `engineering` handbook) and require joint engineering + ops review before changing them.

| Tag pattern | Where to tag | Triggered action |
| --- | --- | --- |
| `vX.Y.Z-rc.N` (e.g. `v1.5.0-rc.1`) | Latest CI-green commit on `release/vX.Y.Z` (or `main` if staging uses RC tags) | Build immutable artifact and auto-deploy `staging` |
| `vX.Y.Z` (e.g. `v1.5.0`, `v1.5.1`) | CI-green commit on `main` (Mode A) or QA-verified commit on `release/vX.Y.Z` (Mode B) | Create GitHub Release; enter `production` Environment approval gate; promote verified artifact |

Rules:
- Use annotated tags (`git tag -a`) with SemVer: `MAJOR` (breaking), `MINOR` (backward-compatible feature), `PATCH` (backward-compatible bug fix / hotfix).
- Protect `v*` with two layered Tag Rulesets: an immutability Ruleset (`Restrict updates` + `Restrict deletions`, **no bypass**) and a separate creation Ruleset (`Restrict creations` only, bypassed by Maintainers / Release Managers); see [repo-bootstrap.md](repo-bootstrap.md#github-rulesets-configuration).
- **Tags are immutable:** If a local tag is wrong before push, delete and recreate locally. Once pushed, never delete or move it—increment `-rc.(N+1)` or publish a new `PATCH` version.

### Tag commands

Always record the exact full commit SHA that passed CI and approval **before** running any tag command, fetch the target remote branch (`main` or `release/vX.Y.Z`), verify that `FETCH_HEAD^{commit}` still matches that recorded SHA (aborting immediately if another commit landed in the meantime), and chain verification, tagging, and pushing with `&&`. If `git tag -a` fails because the tag name already exists locally, stop and inspect `git show --stat <tag>`; delete and recreate it only if it was never pushed to `origin`.

**1. Tag a release candidate (`release/*` or `main` -> staging):**

```bash
# Set TARGET_BRANCH to release/v1.5.0 (Release Flow) or main (CD)
# Set RC_APPROVED_SHA to the full CI-green commit SHA on TARGET_BRANCH
TARGET_BRANCH="release/v1.5.0" \
  && RC_APPROVED_SHA="<ci-green-commit-sha>" \
  && git fetch origin "$TARGET_BRANCH" \
  && REMOTE_RC_SHA=$(git rev-parse --verify 'FETCH_HEAD^{commit}') \
  && { [ "$REMOTE_RC_SHA" = "$RC_APPROVED_SHA" ] || { echo "Abort: remote $TARGET_BRANCH ($REMOTE_RC_SHA) != expected SHA ($RC_APPROVED_SHA)" >&2; false; }; } \
  && git show --stat "$RC_APPROVED_SHA" \
  && git tag -a v1.5.0-rc.1 "$RC_APPROVED_SHA" -m "rc: v1.5.0-rc.1" \
  && git push origin refs/tags/v1.5.0-rc.1
```

**Gate before production tag:** Wait for staging deployment, QA regression sign-off, green CI, and explicit Release Manager / user approval on the exact full commit SHA (`APPROVED_SHA`) before running the production tag command below.

**2. Tag a production release or hotfix (`main` or `release/*` -> production):**

```bash
# Set TARGET_BRANCH to main (Mode A) or release/v1.5.0 (Mode B)
# Set APPROVED_SHA to the full approved commit SHA on TARGET_BRANCH
TARGET_BRANCH="main" \
  && APPROVED_SHA="<approved-commit-sha>" \
  && git fetch origin "$TARGET_BRANCH" \
  && REMOTE_SHA=$(git rev-parse --verify 'FETCH_HEAD^{commit}') \
  && { [ "$REMOTE_SHA" = "$APPROVED_SHA" ] || { echo "Abort: remote $TARGET_BRANCH ($REMOTE_SHA) != approved SHA ($APPROVED_SHA)" >&2; false; }; } \
  && git show --stat "$APPROVED_SHA" \
  && git tag -a v1.5.0 "$APPROVED_SHA" -m "release: v1.5.0" \
  && git push origin refs/tags/v1.5.0 \
  && git show --stat v1.5.0
```

## Production approval and separation of duties

- Enable **Prevent self-review** on the `production` GitHub Environment so the person who pushed the tag cannot approve their own deployment.
- Restrict the `production` Environment deployment policy to `main`, `release/*` (if Release Flow is used), and `v*` tags only.
- **GitHub platform constraint:** GitHub Environments' built-in Required Reviewers approves deployment as soon as **any single** listed reviewer approves; use a Custom Deployment Protection Rule or external approval gate if strict multi-person production approval is required.
- If pre-merge QA sign-off is needed before tagging a Release Flow branch, track it via `qa-approved` label on the release tracking Issue/PR or a designated QA review in `CODEOWNERS` / Rulesets (keeping pre-tag QA verification distinct from post-tag Environment deployment approval).

## Hotfix workflow (P0 production incidents)

1. **Create incident Issue:** Use the Hotfix template (`type:hotfix`, `priority:p0`) with impact, detection time, and immediate mitigation (prefer immediate rollback to the previous known-good tag/digest or toggling a Feature Flag off to stop user impact first).
2. **Cut from remote `main` and land the fix on `main` FIRST:**
   ```bash
   git fetch origin main \
     && git switch --no-track -c hotfix/789-payment-crash "$(git rev-parse --verify 'FETCH_HEAD^{commit}')"
   ```
   Keep the patch minimal, add a regression test, and open PR `hotfix/789-payment-crash -> main`.
3. **Expedited review via layered `main` Rulesets:**
   - `pr-ci.yml` and >= 1 human approval remain platform-enforced by the no-bypass **Mandatory Baseline** Ruleset.
   - If the repository layers a second **Strict Review** Ruleset (2 approvals + `CODEOWNERS`), Tech Leads / Release Managers may bypass Ruleset #2 for P0 incidents by policy (note: bypassing #2 waives both the 2nd approval and `CODEOWNERS`; move `CODEOWNERS` into #1 if P0 hotfixes must still require Code Owner review). Record every bypass in the incident Issue.
4. **Ship the `PATCH` release:**
   - **Mode A (CD from `main`):** Validate on `staging`, then tag `v1.5.1` on the merged `main` commit using the [Tag commands](#tag-commands) above and promote to `production`.
   - **Mode B (Release Flow with `main` ahead of production `release/v1.5.0`):** `cherry-pick -x` the merged `main` commit into `release/v1.5.0` (or cut `release/v1.5.1` from `v1.5.0` if `release/v1.5.0` was deleted), verify on `staging` (coordinating with QA if another release is on `staging`), tag `v1.5.1` on the release branch using the [Tag commands](#tag-commands), and promote to `production`. Because the fix landed on `main` first, no back-merge to `main` is required.
5. **Postmortem:** Add root cause, timeline, bypass audit record (if used), and follow-up test/alert tasks to the incident Issue.

## Rollback rules

- **Immediate mitigation:** Toggle off the offending Feature Flag (fastest) or redeploy the previous known-good production tag/digest through the ops pipeline.
- **Forward fix / code revert:** Revert the offending commit on `main` via PR (and `cherry-pick -x` the revert into the active `release/*` branch if using Release Flow), then publish a new `PATCH` tag. Never delete or move an existing tag.

## Multi-repo and mobile App rollout order

When a release spans database schemas, backend services, web/admin portals, and mobile Apps (iOS / Android), never deploy App and backend simultaneously, and never ship the App first:

1. **Maintain backward compatibility (Expand-Contract):** Database migrations and backend APIs must remain compatible with currently live older App versions (which coexist during store review and user upgrade windows). Add nullable columns/new endpoints first; remove deprecated fields only after old App versions are retired.
2. **Staging compatibility smoke test (mandatory for App releases):** On `staging`, QA verifies **both** (a) the new App RC build against `staging` backend, and (b) the **currently live production App version** pointed at `staging` backend to prove zero regressions for existing users.
3. **Strict production rollout sequence:**
   - **Non-App batch:** `db` -> backend services (`go` / `node` / workers) -> web / admin frontend.
   - **App-coupled batch:** `db` -> backend services -> web / admin -> cut App `release/vX.Y.Z` from `main`, build production App pointing at `production` backend & submit to App Store / Play Store -> tag `vX.Y.Z` on the approved App release commit after store approval.
4. Keep backend/admin releases moving continuously on `main` while mobile App store review rides on its short-lived `release/vX.Y.Z` branch so backend fixes are never blocked by store review windows.

## Release checklist

Include this checklist in the release tracking Issue or PR:

- [ ] All target Issues/PRs Squash-merged to `main` (and any freeze fixes landed on `main` first before `cherry-pick -x` into `release/*`) with CI green
- [ ] Unfinished features on `main` verified gated behind default-off Feature Flags
- [ ] Staging regression passed and QA signed off
- [ ] For App-coupled releases: legacy production App smoke-tested against `staging` backend
- [ ] Database migrations reviewed (Expand-Contract) and rollback path verified
- [ ] Environment variables, secrets, and Feature Flag rollout plan confirmed
- [ ] Release Notes / Changelog prepared
- [ ] Release window, rollout order, Release Manager, and rollback owner confirmed
- [ ] Post-release monitoring plan ready (error rates and core SLIs)
