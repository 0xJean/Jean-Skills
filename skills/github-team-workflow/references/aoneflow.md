# AoneFlow (Clean-Base Selective Release)

Use this reference when a repository or multi-repository team adopts **AoneFlow**: all work starts from remote `main`, `dev` acts solely as a disposable/rebuildable integration pool (never merged into `main`), and each `release/*` branch is assembled selectively from `origin/main` using only the features approved for that release batch.

## When to choose AoneFlow

- Multiple features develop in parallel across one or more repositories (such as `db`, backend services, web admin, and mobile apps), and release scope changes frequently.
- The team cannot or should not wrap every in-flight feature behind a Feature Flag.
- Independent release batches (for example, a non-App backend/admin batch and an App-coupled batch) must ship on different schedules without dragging unrelated changes from `dev`.

## Core topology and flow

```text
                        ┌──(integration only)──▶ dev (rebuildable pool; NEVER merges to main)
origin/main ──cut──▶ feat/<id>-<slug> ──┐
            ──cut──▶ epic/<id>-<slug> ──┼──(select for release)──▶ release/vX.Y.Z
                                        │                           │
                                        ▼                           ▼
                                 unselected features         rc tag -> staging QA -> main
                                 stay off the train                 │
                                                                    ▼
                                                        rebuild dev from new main

origin/main ──cut──▶ hotfix/<id>-<slug> ──▶ verify ──▶ main ──▶ PATCH tag ──▶ sync active release/* + rebuild dev
```

## Non-negotiable AoneFlow rules

1. **Always cut from remote `main`, never from `dev` or personal long-lived branches:**
   - Retire personal long-lived branches (do not keep per-developer branches protected or use them as branch bases).
   - **Small/medium features (`<= 400` lines):** Cut `feat/<id>-<slug>` directly from remote `main`:
     ```bash
     git fetch origin main \
       && git switch --no-track -c feat/123-sms-login "$(git rev-parse --verify 'FETCH_HEAD^{commit}')"
     ```
   - **Large features (`> 400` lines, multi-developer, or multi-round AI iterations):** Cut an integration branch `epic/<id>-<slug>` from remote `main`. Break work into `<= 400`-line sub-PRs (`feat/123-step1`, `feat/123-step2`) reviewed and Squash-merged into `epic/<id>-<slug>` so real code review happens on small diffs rather than on a multi-thousand-line release PR.
2. **Never merge `dev` back into `feat/*`, `epic/*`, or `release/*`:**
   - `dev` is a one-way sink for integration testing. Merging `dev` back into a feature branch pulls unrelated in-flight features into that branch and destroys clean selective releases.
   - If two features collide while integrating into `dev`, resolve the conflict only on the `dev` side (or a temporary `merge/*` branch targeting `dev`).
   - If two features are tightly coupled on the same core module, decide ship order up front: merge feature A to `main` first, then rebase feature B onto remote `main` once.
3. **Treat `dev` as a disposable, rebuildable integration pool:**
   - Label open feature/epic PRs that should be deployed to the shared `dev` environment with `env:dev`.
   - Rebuild `dev` from latest `origin/main` after each production release (or on schedule/dispatch) using [rebuild-dev.yml](../assets/workflows/rebuild-dev.yml):
     - **Why true reset (not merge-reset) is required:** Do **not** reset `dev` by creating a commit whose parent is the old `dev` commit (`git commit-tree ... -p old_dev -p main`). Any still-open `feat/*` branch that was previously merged into `old_dev` would already be an ancestor of the new `dev`, causing `git merge feat/*` to report `Already up to date` and silently drop the feature from `dev`.
     - Instead, rebuild `dev` cleanly from `origin/main`, merge each open `env:dev` PR head commit with `--no-ff`, skip any conflicting PR (posting a comment on that PR so the author resolves it without breaking the entire `dev` environment), and force-push `dev` via a dedicated bot/GitHub App in `dev`'s Ruleset bypass list (keeping force-push blocked for humans).
4. **Database Expand-Only discipline in `dev`:**
   - Rebuilding the `dev` Git branch resets code, not the `dev` database. All migrations run in `dev` must be **Expand-Only** (additive tables, nullable columns, or columns with safe defaults; never drop or break columns used by `main`) so dropping an unselected feature from `dev` code does not crash other features sharing the `dev` database.
   - Periodically re-seed the `dev` database from baseline, and run production-grade migration & rollback rehearsals strictly on `staging` (whose schema mirrors `production`).

## Selective release assembly and freeze bug fixes

1. **Assemble a release batch from remote `main`:**
   - Cut `release/vX.Y.Z` (or separate `release/vX.Y.Z-nonapp` and `release/vX.Y.Z-app` trains when non-App and App batches ship independently) from remote `main`:
     ```bash
     git fetch origin main \
       && git switch --no-track -c release/v1.5.0 "$(git rev-parse --verify 'FETCH_HEAD^{commit}')"
     ```
   - Merge only the clean `feat/*` / `epic/*` branches approved for this release batch (via PR or verified release assembly).
   - Tag `vX.Y.Z-rc.1` using the approved-SHA commands in [release-hotfix.md](release-hotfix.md#tag-commands) and deploy `staging`.
2. **Where to fix bugs found during `staging` QA:**
   - **Single-feature bug:** Fix it on the original `feat/*` or `epic/*` branch first, then merge the update into `release/vX.Y.Z`. This preserves the fix even if the feature is dropped from the train and `release/vX.Y.Z` is rebuilt.
   - **Cross-feature integration or release-config fix:** Open a `fix/*` PR directly into `release/vX.Y.Z` (it lands on `main` upon release and flows into `dev` on the next rebuild).
3. **Dropping an unready feature from the train:**
   - Never run risky `git revert` surgeries on an entangled branch. Rebuild `release/vX.Y.Z` (or cut a fresh `release/vX.Y.Z-b2`) from `origin/main` including only the remaining approved `feat/*` / `epic/*` branches, then cut the next `rc` tag for QA.
4. **Release PR review (`release/* -> main`):**
   - Because code review already happened on small `<= 400`-line PRs into `feat/*` / `epic/*`, the `release/* -> main` PR review focuses on the Release Manifest: affected repositories, DB migration safety/reversibility, QA sign-off, rollback plan, and required approvals (never 0-approval bypass merges).
5. **Pre-staging transition plan:**
   - Teams that do not yet have a dedicated `staging` environment can adopt AoneFlow branch hygiene immediately (retire personal branches, cut from `origin/main`, review small PRs into `epic/*`) while validating `release/*` in a temporary isolated slot or freeze window until `staging` is provisioned.

## Hotfix workflow in AoneFlow

1. Create a P0 incident Issue (`type:hotfix`, `priority:p0`).
2. Cut `hotfix/<id>-<slug>` from remote `main` (see [release-hotfix.md](release-hotfix.md#hotfix-workflow-p0-production-incidents)).
3. Validate on `staging`, merge into `main` via Merge commit (with layered `main` Rulesets enforcing >= 1 approval + green `pr-main.yml` CI), and push the `PATCH` tag using the verified `APPROVED_SHA`.
4. **Propagate after merge:**
   - Merge remote `main` into any active `release/*` branch so upcoming releases include the hotfix.
   - Trigger `rebuild-dev.yml` so the `dev` integration pool resets onto the updated `main`.

## AoneFlow Ruleset and CI adjustments

Compared to the Dual-Trunk baseline in [repo-bootstrap.md](repo-bootstrap.md):
- **PR CI gates:**
  - Use a fast PR workflow targeting `epic/*` and `release/*` (restricting `release/*` freeze fixes to `fix/*`, `docs/*`, `chore/*`, plus selected `feat/*` / `epic/*` during batch assembly).
  - Keep `pr-main.yml` targeting `main` only (accepting only `release/*` and `hotfix/*`).
  - Replace `sync-main-to-dev.yml` with [rebuild-dev.yml](../assets/workflows/rebuild-dev.yml).
- **`dev` Ruleset:** Block human direct pushes and force pushes; grant bypass **only** to the dedicated `rebuild-dev` GitHub App / bot so automated clean rebuilds from `origin/main` succeed without exposing force-push to developers.
- **Cloud coding agents:** Local developers and local CLI agents use `feat/<id>-<slug>` / `epic/<id>-<slug>`. If cloud agents (such as Codex Cloud or Claude Code Web) auto-create `codex/*` or `claude/*` branch names, require them to base on `origin/main` and carry the shared `<id>` in the PR title/body, or allow `codex/*` and `claude/*` explicitly in the PR branch check.
