# AoneFlow Release, Tagging, and Hotfix Workflow

Use this reference when assembling a selective `release/vX.Y.Z` batch from remote `main`, routing staging QA bug fixes, dropping an unready feature from a train, tagging `rc` or formal versions, promoting verified artifacts, running a P0 hotfix, executing multi-repo/mobile App rollouts, or rolling back a release.

## Selective release train flow

```text
1. Cut release/vX.Y.Z (or split -nonapp / -app trains) from remote main
2. Merge ONLY the approved clean feat/* and epic/* branches into release/vX.Y.Z
3. Tag vX.Y.Z-rc.1 on release/vX.Y.Z -> build immutable artifact & auto-deploy staging
4. QA regression on staging (plus legacy-App smoke test for App-coupled batches)
   ├── Single-feature bug -> fix on original feat/* or epic/* first -> merge update into release/vX.Y.Z -> tag rc.2
   ├── Cross-feature / release-config bug -> fix/* PR directly into release/vX.Y.Z -> tag rc.2
   ├── Drop unready feature -> rebuild release/vX.Y.Z cleanly from origin/main with remaining features -> tag rc.2
   └── Passed -> QA sign-off (apply qa-approved label before merging PR -> main)
5. Open PR release/vX.Y.Z -> main (Merge commit, Release Manifest review, 2 approvals incl. CODEOWNERS)
6. Tag vX.Y.Z on main merge commit -> create GitHub Release -> promote verified rc artifact to production (post-tag Environment approval gate)
7. Trigger rebuild-dev.yml (cleanly resets dev onto new main + remaining open env:dev PRs), clean up/retain release/vX.Y.Z per Ruleset policy, monitor production
```

## Selective release assembly and freeze rules

1. **Assemble from remote `main` (never from `dev`):**
   - Cut `release/vX.Y.Z` (or separate `release/vX.Y.Z-nonapp` and `release/vX.Y.Z-app` trains when non-App and App batches ship independently):
     ```bash
     git fetch origin main \
       && git switch --no-track -c release/v1.5.0 "$(git rev-parse --verify 'FETCH_HEAD^{commit}')"
     ```
   - Merge only the clean `feat/*` / `epic/*` branches approved for this release batch (via PR or verified `--no-ff` release assembly).
2. **Where to fix bugs found during `staging` QA:**
   - **Single-feature bug:** Fix it on the original `feat/*` or `epic/*` branch first, then merge the update into `release/vX.Y.Z`. This preserves the fix even if that feature is later dropped and `release/vX.Y.Z` is rebuilt.
   - **Cross-feature integration or release-config fix:** Open a `fix/*` PR directly into `release/vX.Y.Z` (it lands on `main` upon release and flows into `dev` automatically on the next `rebuild-dev.yml` run).
3. **Dropping an unready feature from the train:**
   - Never run risky `git revert` surgeries on an entangled release branch. Rebuild `release/vX.Y.Z` (or cut a fresh `release/vX.Y.Z-b2`) cleanly from `origin/main` including only the remaining approved `feat/*` / `epic/*` branches, then cut the next `rc` tag for QA.
4. **Release PR review (`release/* -> main`):**
   - Because code review already happened on small `<= 400`-line PRs into `feat/*` / `epic/*`, the `release/* -> main` PR review focuses on the Release Manifest: affected repositories, DB migration safety/reversibility, QA sign-off, rollback plan, and required approvals (never 0-approval bypass merges).
5. **Protection and cleanup:**
   - Protect `release/*` with PR, 1 approval, `pr-feature.yml` CI, and no force push (see [repo-bootstrap.md](repo-bootstrap.md#github-rulesets-configuration)). If the team deletes `release/vX.Y.Z` after release, put `Restrict deletions` in a separate Lifecycle Ruleset bypassed by Maintainers / Release Managers (because `Automatically delete head branches` does not override `Restrict deletions`); otherwise keep `Restrict deletions` with `Bypass: None` and retain `release/*` branches.

## Artifact promotion (build once, deploy everywhere)

To uphold **build once, promote across environments** despite `release/* -> main` creating a new Merge commit SHA:

1. **On `vX.Y.Z-rc.N` push:** Build and publish an immutable artifact (container image digest or signed tarball) tagged with `vX.Y.Z-rc.N` (and its source commit/tree hash), then deploy it to `staging`.
2. **On `vX.Y.Z` push on `main`:** Do **not** rebuild an untested artifact from scratch when deploying containers or compiled packages. Verify the `main` commit tree matches the QA-approved `vX.Y.Z-rc.N` (or references the approved RC digest), re-tag/promote that exact immutable artifact to `vX.Y.Z`, and deploy it to `production` after Environment approval.
3. **Fallback for version-embedded builds:** If the target runtime embeds the Git tag string at compile time (such as certain static frontend bundles or CLI binaries), document deterministic builds and pin lockfiles so staging and production builds remain reproducible.

## Tagging contract and SemVer

Tags are the contract between engineering and operations pipelines. Define tag patterns in one shared location (such as an `engineering` handbook) and require joint engineering + ops review before changing them.

| Tag pattern | Where to tag | Triggered action |
| --- | --- | --- |
| `vX.Y.Z-rc.N` (e.g. `v1.5.0-rc.1`) | Latest CI-green commit on `release/vX.Y.Z` (or `hotfix/*` if using RC-triggered staging) | Build immutable artifact and auto-deploy `staging` |
| `vX.Y.Z` (e.g. `v1.5.0`, `v1.5.1`) | CI-green merge commit on `main` | Create GitHub Release; enter `production` Environment approval gate; promote verified artifact |

Rules:
- Use annotated tags (`git tag -a`) with SemVer: `MAJOR` (breaking), `MINOR` (backward-compatible feature), `PATCH` (backward-compatible bug fix / hotfix).
- Never tag `dev`.
- Protect `v*` with two layered Tag Rulesets: an immutability Ruleset (`Restrict updates` + `Restrict deletions`, **no bypass**) and a separate creation Ruleset (`Restrict creations` only, bypassed by Maintainers / Release Managers); see [repo-bootstrap.md](repo-bootstrap.md#github-rulesets-configuration).
- **Tags are immutable:** If a local tag is wrong before push, delete and recreate locally. Once pushed, never delete or move it—increment `-rc.(N+1)` or publish a new `PATCH` version.
- **Changelog tooling:** Because AoneFlow uses manual selective `release/*` branches, use `git-cliff`, `conventional-changelog`, or GitHub's built-in `Generate release notes` rather than `release-please` or `semantic-release` (which expect single-trunk release PRs and conflict with manual `release/*` branches).

### Tag commands

Always record the exact full commit SHA that passed CI and approval **before** running any tag command, fetch the target remote branch, verify that `FETCH_HEAD^{commit}` still matches that recorded SHA (aborting immediately if another commit landed in the meantime), and chain verification, tagging, and pushing with `&&`. If `git tag -a` fails because the tag name already exists locally, stop and inspect `git show --stat <tag>`; delete and recreate it only if it was never pushed to `origin`.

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

- **QA sign-off timing and identity:** Keep pre-merge PR sign-off and post-tag deployment approval distinct. The default `qa-gate` job in `pr-main.yml` runs **before merging into `main`** and requires the `qa-approved` label (a lightweight signal that does not verify labeler identity). If designated QA identity must be enforced pre-merge, replace `qa-gate` with a QA team PR review requirement (`CODEOWNERS` / Ruleset) or an API check verifying an `APPROVED` review from a QA team member. A GitHub Environment approval gate runs **after** tagging at deployment time and does not satisfy `pr-main.yml`'s `qa-gate` label check unless `qa-gate` is removed or replaced.
- Enable **Prevent self-review** on the `production` GitHub Environment so the person who pushed the tag cannot approve their own deployment.
- Restrict the `production` Environment deployment policy to `main` and `v*` tags only.
- **GitHub platform constraint:** GitHub Environments' built-in Required Reviewers approves deployment as soon as **any single** listed reviewer approves; use a Custom Deployment Protection Rule or external approval gate if strict multi-person production approval is required.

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
   - **Layered Ruleset setup for expedited 1-reviewer hotfix:** Split `main` into two layered Rulesets (see [repo-bootstrap.md](repo-bootstrap.md#github-rulesets-configuration)): a **Mandatory Baseline** Ruleset enforcing 1 approval + required `pr-main.yml` CI with **no hotfix bypass**, and a **Standard Release Review** Ruleset enforcing 2 approvals + `CODEOWNERS` bypassed by a narrow Tech Lead / Release Manager team. Bypassing the second Ruleset waives both the 2nd approval and `CODEOWNERS` (move `CODEOWNERS` into the Baseline Ruleset if P0 hotfixes must still require Code Owner approval). Restrict bypass usage to P0 incidents by team policy and record every bypass in the incident Issue.
6. **Tag and deploy `PATCH` release:** Tag `v1.5.1` on remote `main` using the [Tag commands](#tag-commands) above, complete production approval, and monitor metrics.
7. **Propagate after merge (mandatory in AoneFlow):**
   - Merge remote `main` into any active `release/*` branch (`pr-feature.yml` allows `main -> release/*`) so upcoming releases include the hotfix and never regress.
   - `rebuild-dev.yml` triggers automatically on push to `main` (or dispatch manually) so the disposable `dev` integration pool cleanly resets onto the updated `main`.
8. **Postmortem:** Add root cause, timeline, bypass audit record (if used), and follow-up test/alert tasks to the incident Issue.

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

- [ ] Release branch cut cleanly from remote `main` with only approved `feat/*` / `epic/*` branches (zero `dev` contamination)
- [ ] All target Issues/PRs reviewed (`<= 400`-line sub-PRs) and CI green
- [ ] Staging regression passed and QA signed off (`qa-approved` or replacement QA gate)
- [ ] For App-coupled releases: legacy production App smoke-tested against `staging` backend
- [ ] Database migrations reviewed (Expand-Contract) and rollback path verified
- [ ] Environment variables, secrets, and Feature Flags confirmed
- [ ] Release Notes / Changelog / Release Manifest prepared
- [ ] Release window, rollout order, Release Manager, and rollback owner confirmed
- [ ] Post-release monitoring plan ready and `rebuild-dev.yml` confirmed to refresh `dev` after merge
