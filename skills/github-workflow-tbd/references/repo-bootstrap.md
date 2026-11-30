# Scaled TBD Repository Bootstrap and Governance

Use this reference when bootstrapping a new Scaled Trunk-Based Development (TBD / Release Flow) repository, migrating an existing repository to single-trunk `main`, generating `.github/` files, configuring layered Rulesets and Environments, or authoring `AGENTS.md` and `CONTRIBUTING.md`.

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
    pr-ci.yml            # Unified fast + security PR gate targeting main (and optional release/*)
    deploy-staging.yml   # Auto-deploy staging on push to main or v*-rc.* tag (calls ops reusable workflow)
    release.yml          # Create GitHub Release & promote verified artifact to production on v* tag
AGENTS.md                # Self-contained Scaled TBD agent instructions (<= 200 lines)
CONTRIBUTING.md          # Human quick-start + link to full handbook
docs/design/             # Single-repo large feature design docs (NNNN-short-name.md)
```

Notice what is intentionally **omitted**: there is no `dev` branch, no `pr-dev.yml`, no `sync-main-to-dev.yml`, and no `rebuild-dev.yml`.

## PR CI gate (`pr-ci.yml`)

Because every task PR merges directly into `main` (and Release Flow freeze fixes cherry-pick into `release/*`), `pr-ci.yml` keeps `main` continuously shippable while staying fast (< 10 minutes) via parallel jobs and caching. Run heavier E2E/load suites post-merge on `main` or on `v*-rc.*` staging deploys if they would slow daily PR velocity.

| Aspect | `main` target | `release/*` target (Release Flow freeze only) |
| --- | --- | --- |
| Allowed head branches | `feat/*`, `fix/*`, `hotfix/*`, `chore/*`, `refactor/*`, `docs/*`, `test/*`, `ci/*`, `perf/*`, `release-please--*` (no `dev` or personal branches) | **Only** `fix/*`, `hotfix/*`, `cherry-pick/*`, `docs/*`, `chore/*` (land fix on `main` first, then `cherry-pick -x`) |
| Required checks | Lint, unit/integration tests + coverage, build, Conventional Commit PR title, branch-name check, `dependency-review` (block high/critical), `gitleaks` secret scan | Same required checks |
| Non-blocking helpers | Path labeler, PR size warning (> 400 lines), advisory Issue-link warning, AI review comments | Advisory cherry-pick traceability check (`-x` commit trailer) |
| Human approval | 1-2 reviewers (`CODEOWNERS` optional or via layered Ruleset #2) | 1 reviewer (`CODEOWNERS` or Release Manager) |
| Merge method | **Squash merge** (linear history optional) | **Squash merge** or **Rebase/Cherry-pick** |

**Required adaptation before committing:** [pr-ci.yml](../assets/workflows/pr-ci.yml) includes an intentional fail-closed `exit 1` placeholder in the `ci` job so an unconfigured template never appears green. Replace that placeholder with the repository's actual lint, test, and build commands (Node, Python, Go, Rust, Java, etc.) during bootstrap.

**Automated release PRs (`release-please`):** Repositories using Continuous Delivery without manual `release/*` freeze branches can add `release-please` cleanly; `pr-ci.yml` already permits `release-please--*` branches targeting `main`. Do **not** combine `release-please` with manual Release Flow `release/*` freeze branches.

## GitHub Rulesets configuration

GitHub Ruleset bypass permissions apply to an **entire Ruleset**, and `Restrict creations` / `Restrict deletions` block everyone *except* actors in that Ruleset's bypass list. Use **layered Rulesets** so P0 hotfixes cannot skip mandatory CI or the first reviewer, and Release Managers can create `v*` tags without being able to update or delete published tags:

| Ruleset | Target | Rules enabled | Bypass list | Purpose |
| --- | --- | --- | --- | --- |
| **1. `main` Mandatory Baseline** | `main` | Require PR, **1 approval**, **`pr-ci.yml` checks**, up-to-date, resolve conversations, block force push & deletion (`Require linear history` = optional, works cleanly with Squash-only `main`) | **None** (never grant hotfix bypass here) | Guarantees every PR—including P0 hotfixes—passes `pr-ci.yml` and has >= 1 human approval (add `CODEOWNERS` here too if P0 hotfixes must also require Code Owner approval) |
| **2. `main` Strict Review** *(optional for regulated/large teams)* | `main` | **2 approvals**, require `CODEOWNERS` review | Narrow **Tech Lead / Release Manager** team (policy: P0 hotfixes only) | Layers on top of #1 when normal changes require 2 approvals + `CODEOWNERS`; bypassing #2 waives both the 2nd approval and `CODEOWNERS` while #1 remains platform-enforced. Audit every P0 bypass in the incident Issue |
| **3. `release/*` Protection** *(Release Flow only)* | `release/*` | Require PR, **1 approval**, `pr-ci.yml` checks, up-to-date, resolve conversations, block force push (omit `Restrict creations` / `Restrict deletions` here if Release Managers manage lifecycle) | None (or break-glass repo admins only) | Enforces freeze-period PR/CI discipline on `release/*`. To gate `release/*` creation and post-release deletion to Maintainers / Release Managers, add a separate `release/*` Lifecycle Ruleset (`Restrict creations` + `Restrict deletions`, bypassed by Maintainers / Release Managers); or keep `Restrict deletions` with `Bypass: None` to retain release branches |
| **4. `v*` Tag Immutability** | Tag `v*` | `Restrict updates` + `Restrict deletions` | **None** | Published tags remain immutable—no role can move or delete them |
| **5. `v*` Tag Creation** | Tag `v*` | `Restrict creations` only | **Maintainers / Release Managers** | Allows only Maintainers / Release Managers to push new `v*` tags without granting delete/update bypass on #4 |

Also enable **Settings -> General -> Pull Requests**:
- Keep **`main`** as the default branch.
- Enable **Allow squash merging** (default for all PRs into `main`). You may disable merge commits if enforcing `Require linear history` on `main`.
- Enable **Automatically delete head branches** (cleans up short-lived task branches immediately on merge; branches covered by `Restrict deletions` require manual cleanup by an actor with deletion bypass or explicit retention).
- **Retire legacy branches:** Delete any legacy `dev` or personal long-lived branches once migration to single-trunk `main` is complete.

## Environments and operations separation

Keep application rules in each business repository and deployment pipelines/production credentials in a dedicated operations repository (or ops-owned reusable workflows):

- Business repositories invoke ops-maintained reusable workflows pinned to an **immutable tag or commit SHA** (for example, `org/ops-workflows/.github/workflows/deploy.yml@v1.2.0`), never `@main`.
- Configure `staging` (or ephemeral preview environments per PR) and `production` GitHub Environments.
  - Isolate databases, secrets, domains (`staging.`, `www.`), and third-party sandbox accounts across environments.
  - On `production`: enable **Required reviewers**, enable **Prevent self-review**, and restrict deployment branches/tags to `main`, `release/*` (if Release Flow is used), and `v*` tags.
  - Remember: GitHub Environments' built-in Required Reviewers passes after **any single** reviewer approves. Use Custom Deployment Protection Rules if compliance mandates 2-person production sign-off.
- Maintain a repository-standard **Feature Flag** provider or config mechanism with default-off flags and flag-expiry tracking so incomplete work merged to `main` never activates prematurely in production.

## Governance ownership and `AGENTS.md`

| Artifact | Location | Purpose |
| --- | --- | --- |
| Daily rules (Scaled TBD branches, Feature Flags, commits, PRs, Issues) | Each business repo (`AGENTS.md`, `CONTRIBUTING.md`, `.github/`) | Self-contained so newcomers and AI agents reading only the current repo get complete rules |
| Single-repo large design docs | Each business repo (`docs/design/`) | Versioned alongside code |
| Full handbook, tag contract, cross-repo designs | Shared governance repo (e.g. `engineering/handbook/`, `engineering/designs/`) | Single source of truth; tag contract changes require joint dev + ops approval |
| Default org templates | Org-level `.github` repo | Fallback Issue/PR templates for repos without local overrides |
| Deployment workflows, prod secrets, runbooks | Dedicated ops repo | Separation of duties and least privilege |

### `AGENTS.md` guidelines

- Keep `AGENTS.md` under **200 lines**, include a ruleset version header (e.g. `Workflow spec: v1.1 (Scaled TBD)`), and omit any reference to a `dev` branch so agents never invent dual-trunk instructions.
- **Include:** single-trunk `main` rules, short-lived branch + Squash merge rules, Feature Flag discipline, revert-first policy, Release Flow `main`-first + `cherry-pick -x` rule (if applicable), Conventional Commits, Issue linking, local dev/test commands, security rules, and design-doc tiers.
- Keep `AGENTS.md` as the single local source of truth; point `CLAUDE.md` to it using `@AGENTS.md` (cross-platform) or a symlink on macOS/Linux.

## Bootstrap execution checklist

When asked to bootstrap or audit a Scaled TBD repository:
1. Inspect existing `.github/`, `AGENTS.md`, `CONTRIBUTING.md`, `docs/design/`, branches, Feature Flag setup, and stack files (`package.json`, `pyproject.toml`, `go.mod`, `Cargo.toml`, etc.).
2. **Apply non-destructive precedence rules:**
   - **Missing files:** Create and adapt them from `assets/` to the repository's real toolchain and conventions:
     - `.github/pull_request_template.md`
     - `.github/ISSUE_TEMPLATE/{bug,feature,hotfix,config}.yml`
     - `.github/workflows/pr-ci.yml` (adapted to the repo's real lint/test/build commands)
     - `AGENTS.md` (from [AGENTS.md.tmpl](../assets/AGENTS.md.tmpl)), `CLAUDE.md` (`@AGENTS.md`), and `CONTRIBUTING.md`
     - `.github/CODEOWNERS` (ask for team/user handles if unknown)
   - **Existing files:** Never silently overwrite existing templates, workflows, `CODEOWNERS`, or `AGENTS.md`. Compare them against the Scaled TBD baseline, report missing checks or conflicts (such as obsolete `dev`-branch triggers), and ask before performing an incremental merge that preserves repository-specific fields and CI jobs.
3. If `gh` is authenticated and the user approves, run [scripts/init-labels.sh](../scripts/init-labels.sh) to sync standard labels (`--force` updates matching standard label colors/descriptions without deleting custom labels).
4. Report the exact manual GitHub UI steps remaining (layered Rulesets, Environments, Secrets, Squash-only settings, and retiring any legacy `dev` branch).
