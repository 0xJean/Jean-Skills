# AoneFlow Repository Bootstrap and Governance

Use this reference when bootstrapping a new AoneFlow repository, migrating an existing repository to AoneFlow, generating `.github/` files, configuring layered Rulesets and Environments, or authoring `AGENTS.md` and `CONTRIBUTING.md`.

## Repository file layout

```text
.github/
  pull_request_template.md
  CODEOWNERS
  dependabot.yml
  ISSUE_TEMPLATE/
    bug.yml
    feature.yml
    hotfix.yml
    config.yml
  workflows/
    pr-feature.yml       # Fast PR gate targeting epic/* and release/* (blocks dev as source)
    pr-main.yml          # Strict release/hotfix gate targeting main only
    rebuild-dev.yml      # Cleanly rebuild disposable dev pool from origin/main + env:dev PRs
    deploy-dev.yml       # Deploy dev integration environment on push to dev (calls ops reusable workflow)
    deploy-staging.yml   # Auto-deploy staging on v*-rc.* tag (calls ops reusable workflow)
    release.yml          # Create GitHub Release & promote verified RC artifact to production on v* tag
AGENTS.md                # Self-contained AoneFlow agent instructions (<= 200 lines)
CONTRIBUTING.md          # Human quick-start + link to full handbook
docs/design/             # Single-repo large feature design docs (NNNN-short-name.md)
```

## Split PR CI gates (`epic/*` & `release/*` vs `main`)

Keep `pr-feature.yml` and `pr-main.yml` separate so sub-PRs into `epic/*` and batch assembly into `release/*` stay fast (< 10 minutes) while `main` PRs run thorough release verification.

| Aspect | `pr-feature.yml` (`branches: ['epic/*', 'release/*']`) | `pr-main.yml` (`branches: [main]`) |
| --- | --- | --- |
| Allowed head branches | To `epic/*`: `feat/*`, `fix/*`, `chore/*`, `refactor/*`, `docs/*`, `test/*`, `ci/*`, `perf/*`. To `release/*`: selected `feat/*`, `epic/*`, freeze fixes (`fix/*`, `docs/*`, `chore/*`), and `main` (hotfix sync). **Never `dev`.** | **Only** `release/*` and `hotfix/*` (fail all others, including `dev`) |
| Required checks | Lint, unit tests + coverage, build, Conventional Commit PR title, branch-name check, `gitleaks` secret scan | All feature checks + integration/E2E tests, CodeQL, `dependency-review` (block high/critical), DB migration check, release checklist / `qa-approved` signal |
| Non-blocking helpers | Path labeler, PR size warning (> 400 lines), advisory Issue-link warning, AI review comments | Change summary, AI review (advisory only, never counts as approval) |
| Human approval | 1 reviewer (`CODEOWNERS` optional) on `epic/*` sub-PRs and `release/*` freeze fixes | 2 reviewers including `CODEOWNERS` (P0 hotfix bypasses Ruleset #3—2nd approval and `CODEOWNERS` unless moved to #2—while baseline #2 keeps >= 1 review + full CI enforced) |
| Merge method | **Squash** for sub-PRs into `epic/*`; **Merge commit** when assembling `feat/*`/`epic/*` into `release/*` | **Merge commit** |

**Required adaptation before committing:** Both [pr-feature.yml](../assets/workflows/pr-feature.yml) and [pr-main.yml](../assets/workflows/pr-main.yml) include an intentional fail-closed `exit 1` placeholder in their `ci` / `full-verification` jobs so an unconfigured template never appears green. Replace those placeholders with the repository's actual lint, test, and build commands (Node, Python, Go, Rust, Java, etc.) during bootstrap.

**Cloud coding agents:** If the team uses cloud coding agents that auto-create `codex/*` or `claude/*` branch names, require them to branch from `origin/main` and carry the shared Issue/batch `<id>` in the PR title/body, and allow `codex/*` and `claude/*` explicitly in `pr-feature.yml`'s `branch-check`.

**QA sign-off timing and identity:** The `qa-gate` job in [pr-main.yml](../assets/workflows/pr-main.yml) runs **before merging into `main`** and requires the `qa-approved` label (verifying label presence only, not *who* applied it). Keep these two checkpoints distinct:
- **Pre-merge (`PR -> main`):** Apply `qa-approved` before merging when using `pr-main.yml` as-is. If designated QA identity must be enforced before merge, replace `qa-gate` with a QA team PR review requirement (`CODEOWNERS` / Ruleset) or a workflow check verifying an `APPROVED` review from a QA team member.
- **Post-merge deployment (`production` Environment):** GitHub Environment Required Reviewers runs **after** the `vX.Y.Z` tag is pushed on `main` (at deployment time) and does not satisfy `pr-main.yml`'s `qa-gate` job; configure it as a separate deployment gate (or remove `qa-gate` if pre-merge label gating is not desired).

## Disposable `dev` rebuild automation (`rebuild-dev.yml`)

In AoneFlow, `dev` is **never** merged into `main` and **never** merged back into feature branches. Instead, [rebuild-dev.yml](../assets/workflows/rebuild-dev.yml) rebuilds `dev` cleanly on every push to `main` or manual dispatch:
- **Why true clean reset (not merge-reset) is required:** Do **not** reset `dev` by creating a commit whose parent is old `dev` (`git commit-tree ... -p old_dev -p main`). Any still-open `feat/*` branch that was previously merged into `old_dev` would already be an ancestor of the new `dev`, causing `git merge` to report `Already up to date` and silently drop the feature from `dev`.
- Instead, `rebuild-dev.yml` switches cleanly to `origin/main`, merges every open non-fork PR labeled `env:dev` with `--no-ff`, skips conflicting PRs (posting a comment so the author resolves it without breaking `dev`), and force-pushes with `--force-with-lease`.
- Store a dedicated GitHub App installation token in `secrets.DEV_REBUILD_TOKEN` and add **only** that GitHub App to the `dev` Ruleset bypass list so humans remain completely blocked from pushing or force-pushing `dev`.

## GitHub Rulesets configuration

GitHub Ruleset bypass permissions apply to an **entire Ruleset**, and `Restrict creations` / `Restrict deletions` block everyone *except* actors in that Ruleset's bypass list. Use **layered Rulesets** so P0 hotfix bypasses cannot skip mandatory CI or the first reviewer, `rebuild-dev` can cleanly reset `dev` without exposing force-push to humans, and Release Managers can create new `v*` tags without being able to update or delete published tags:

| Ruleset | Target | Rules enabled | Bypass list | Purpose |
| --- | --- | --- | --- | --- |
| **1. `dev` Pool Protection** | `dev` | Block direct pushes (Require PR), block force push & deletion | Dedicated **`rebuild-dev` GitHub App ONLY** (never grant to humans) | Lets `rebuild-dev.yml` cleanly reset `dev` from `origin/main` while blocking human direct pushes and manual force pushes |
| **2. `main` Mandatory Baseline** | `main` | Require PR, **1 approval**, **`pr-main.yml` checks**, up-to-date, resolve conversations, block force push & deletion (`Require linear history` = **Off**) | **None** (never grant hotfix bypass here) | Guarantees even P0 hotfixes always require >= 1 approval and green `pr-main.yml` CI (add `CODEOWNERS` here too if P0 hotfixes must also require Code Owner approval) |
| **3. `main` Standard Release Review** | `main` | **2 approvals**, require `CODEOWNERS` review | Narrow **Tech Lead / Release Manager** team (policy: P0 hotfixes only) | Layers on top of #2: normal releases need 2 approvals + `CODEOWNERS`; bypassing #3 waives both the 2nd approval and `CODEOWNERS` while #2 remains platform-enforced. Enforce P0-only usage by policy and audit in the incident Issue |
| **4. `epic/*` & `release/*` Protection** | `epic/*`, `release/*` | Require PR, **1 approval**, `pr-feature.yml` checks, up-to-date, resolve conversations, block force push (omit `Restrict creations` / `Restrict deletions` here if Release Managers manage lifecycle) | None (or break-glass repo admins only) | Enforces small-PR review on `epic/*` and freeze-period discipline on `release/*`. To gate `release/*` creation and post-release deletion to Maintainers / Release Managers, add a separate `release/*` Lifecycle Ruleset (`Restrict creations` + `Restrict deletions`, bypassed by Maintainers / Release Managers); or keep `Restrict deletions` with `Bypass: None` to retain release branches |
| **5. `v*` Tag Immutability** | Tag `v*` | `Restrict updates` + `Restrict deletions` | **None** | Published tags remain immutable—no role can move or delete them |
| **6. `v*` Tag Creation** | Tag `v*` | `Restrict creations` only | **Maintainers / Release Managers** | Allows only Maintainers / Release Managers to push new `v*` tags without granting delete/update bypass on #5 |

Also enable **Settings -> General -> Pull Requests**:
- Set **`main`** as the repository's default branch (so new PRs, `Closes #123`, and clones anchor on clean production state).
- Enable **Allow squash merging** (for `<= 400`-line sub-PRs into `epic/*`) and **Allow merge commits** (required for assembling `feat/*`/`epic/*` into `release/*` and merging `release/*`/`hotfix/*` into `main`).
- Enable **Automatically delete head branches** (cleans up unprotected `feat/*` / `fix/*` branches on merge; branches covered by `Restrict deletions` require manual cleanup by an actor with deletion bypass or explicit retention).
- **Retire personal branch protection:** Remove any legacy Ruleset protecting personal long-lived branches (such as per-developer branches) so stale branches can be archived and deleted.

## Environments and operations separation

Keep application rules in each business repository and deployment pipelines/production credentials in a dedicated operations repository (or ops-owned reusable workflows):

- Business repositories invoke ops-maintained reusable workflows pinned to an **immutable tag or commit SHA** (for example, `org/ops-workflows/.github/workflows/deploy.yml@v1.2.0`), never `@main`.
- Configure three GitHub Environments: `dev`, `staging`, `production`.
  - Isolate databases, secrets, domains (`dev.`, `staging.`, `www.`), and third-party sandbox accounts across all three environments.
  - Because `dev` code is rebuilt frequently while the `dev` database persists across rebuilds, enforce **Expand-Only** migrations in `dev` and run production-grade migration/rollback rehearsals strictly on `staging`.
  - On `production`: enable **Required reviewers**, enable **Prevent self-review**, and restrict deployment branches/tags to `main` and `v*` tags.
  - Remember: GitHub Environments' built-in Required Reviewers passes after **any single** reviewer approves. Use Custom Deployment Protection Rules if compliance mandates 2-person production sign-off.
- Teams that do not yet have a dedicated `staging` environment can adopt AoneFlow branch hygiene immediately (retire personal branches, cut from `origin/main`, review small PRs into `epic/*`) while validating `release/*` in a temporary isolated slot or freeze window until `staging` is provisioned.

## Governance ownership and `AGENTS.md`

| Artifact | Location | Purpose |
| --- | --- | --- |
| Daily rules (AoneFlow branches, commits, PRs, Issues) | Each business repo (`AGENTS.md`, `CONTRIBUTING.md`, `.github/`) | Self-contained so newcomers and AI agents reading only the current repo get complete rules |
| Single-repo large design docs | Each business repo (`docs/design/`) | Versioned alongside code |
| Full handbook, tag contract, cross-repo designs | Shared governance repo (e.g. `engineering/handbook/`, `engineering/designs/`) | Single source of truth; tag contract changes require joint dev + ops approval |
| Default org templates | Org-level `.github` repo | Fallback Issue/PR templates for repos without local overrides |
| Deployment workflows, prod secrets, runbooks | Dedicated ops repo | Separation of duties and least privilege |

### `AGENTS.md` guidelines

- Keep `AGENTS.md` under **200 lines**, include a ruleset version header (e.g. `Workflow spec: v1.1 (AoneFlow)`), and keep it identical on `main` (and propagated via `rebuild-dev.yml` to `dev`) so `CLAUDE.md` (`@AGENTS.md`) never dangles.
- **Include:** clean-base `origin/main` branch rules, `epic/*` small-PR rules, `env:dev` pool rules, no-`dev`-back-merge rule, DB Expand-Only note, Conventional Commits, Issue linking, local dev/test commands, security rules, and design-doc tiers.
- **Omit (link instead):** server topology, full release runbooks, and verbose copies of rules already enforced by GitHub Rulesets.

## Bootstrap execution checklist

When asked to bootstrap or audit an AoneFlow repository:
1. Inspect existing `.github/`, `AGENTS.md`, `CONTRIBUTING.md`, `docs/design/`, branches, and stack files (`package.json`, `pyproject.toml`, `go.mod`, `Cargo.toml`, etc.).
2. **Apply non-destructive precedence rules:**
   - **Missing files:** Create and adapt them from `assets/` to the repository's real toolchain and conventions:
     - `.github/pull_request_template.md`
     - `.github/ISSUE_TEMPLATE/{bug,feature,hotfix,config}.yml`
     - `.github/workflows/{pr-feature,pr-main,rebuild-dev}.yml` (adapted to the repo's real lint/test/build commands)
     - `AGENTS.md` (from [AGENTS.md.tmpl](../assets/AGENTS.md.tmpl)), `CLAUDE.md` (`@AGENTS.md`), and `CONTRIBUTING.md`
     - `.github/CODEOWNERS` (ask for team/user handles if unknown)
   - **Existing files:** Never silently overwrite existing templates, workflows, `CODEOWNERS`, or `AGENTS.md`. Compare them against the AoneFlow baseline, report missing checks or conflicts (such as missing `dev`-source rejection or `AGENTS.md` drift between `main` and `dev`), and ask before performing an incremental merge that preserves repository-specific fields and CI jobs.
3. If `gh` is authenticated and the user approves, run [scripts/init-labels.sh](../scripts/init-labels.sh) to sync standard labels including `env:dev` and `qa-approved` (`--force` updates matching standard label colors/descriptions without deleting custom labels).
4. Report the exact manual GitHub UI steps remaining (layered Rulesets, `DEV_REBUILD_TOKEN` GitHub App bypass on `dev`, Environments, Secrets, and default branch = `main`).
