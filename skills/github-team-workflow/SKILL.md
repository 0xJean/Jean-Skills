---
name: github-team-workflow
description: Set up and execute structured GitHub team collaboration workflows across three standard branching topologies—AoneFlow (clean-base selective release), Scaled Trunk-Based Development (TBD / Release Flow), and Dual-Trunk—including layered GitHub Rulesets and Environments, split PR CI gates, release and RC tag promotion, multi-repo and mobile App rollout ordering, P0 hotfix and back-merge or dev-rebuild procedures, Issue and PR templates, tiered technical design docs, and repository AGENTS.md onboarding. Use when bootstrapping a repository's collaboration setup or running daily Git/GitHub development, release, or hotfix tasks; exclude generic Git tutorials, product management, or non-GitHub VCS platforms unless explicitly adapted.
---

# GitHub Team Collaboration Workflow

Bootstrap GitHub repository governance and execute daily development, release, hotfix, and technical design workflows consistently across three standard branching topologies. Load only the references and templates needed for the current task. Respond in the user's requested language and follow the repository's documentation language; this skill's English source does not override either.

## Inspect the repository first

- Check existing branches (`main`, `dev`, `release/*`, `epic/*`), default branch, tags, `.github/` files, `AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md`, `docs/design/`, and the project's build/test toolchain before generating files or running Git commands.
- Check whether `gh` CLI is installed and authenticated (`gh auth status`) before executing GitHub API operations (labels, Issues, PRs, Releases, Rulesets).
- Preserve the repository's established topology when working inside an existing project unless the user asks to migrate. For a new repository or migration, recommend the best-fit topology from the matrix below and confirm before writing Rulesets or workflows.
- Ask only for missing decisions that change repository configuration or remote mutations (such as chosen topology, product tracker URL format, or confirmation before pushing tags/merging to `main`).

## Three supported topologies

| Topology | Best fit | Branch flow & merge strategy |
| --- | --- | --- |
| **AoneFlow** (Clean-Base Selective Release) | Parallel features with shifting release scope, multi-repo/mobile App teams splitting non-App vs App batches, teams without ubiquitous Feature Flags | Cut `feat/*` & `epic/*` from remote `main`; `dev` is a **rebuildable integration pool** (never merges to `main`, never merges back into `feat/*`); cut `release/*` from remote `main` selecting only approved features -> `staging` -> `main` -> rebuild `dev` |
| **Scaled Trunk-Based Development (TBD)** | Teams with strong CI & Feature Flag discipline (small CD teams, libraries, or mature SaaS/App Release Flow teams) | Single long-lived `main`; cut short-lived `feat/*`/`fix/*` from remote `main` and **Squash** to `main`; hide unfinished work behind Feature Flags; cut scheduled `release/*` from `main` when freeze/store review is needed (fix on `main` first, then `cherry-pick -x` into `release/*`), or release via tags / `release-please` |
| **Dual-Trunk** | Fixed release-train teams where `dev` is the release upstream and unfinished work on `dev` is gated by Feature Flags | Cut task branches from remote `dev` -> **Squash** to `dev`; cut `release/*` from `dev` -> `staging` -> **Merge commit** to `main`; back-merge `main -> dev` via **Merge commit** (using `sync/*` from remote `dev` when diverged) |

## Non-negotiable guardrails

- **Never contaminate feature branches or squash-merge back-merges:** In **AoneFlow**, never cut from `dev` and never merge `dev` back into `feat/*`, `epic/*`, or `release/*`. In **Dual-Trunk**, back-merge `main -> dev` (and freeze `release/* -> dev`) via **Merge commit** only (never Squash, never enable `Require linear history` on `dev`), and allow `main`, `release/*`, and `sync/*` in `pr-dev.yml`.
- **Treat tags as immutable and pin approved SHAs:** Never delete, move, or re-push published `v*` tags. Always fetch explicitly, verify `FETCH_HEAD^{commit}` matches the recorded CI-green / approved full SHA, and chain tag creation + push with `&&` in isolated blocks.
- **Build once, promote across environments:** Deploy the QA-verified `rc` artifact/image digest to `production` (re-tagging the verified digest to `vX.Y.Z`) rather than rebuilding an untested artifact from the `main` merge commit.
- **Respect GitHub Ruleset and Environment limits:** Ruleset bypasses apply to an entire Ruleset (and cannot inspect PR priority), `Restrict creations` / `Restrict deletions` allow only bypass actors to create/delete matching refs (overriding auto-delete), and rules layer across Rulesets. Layer two `main` Rulesets (no-bypass baseline enforcing >= 1 approval + mandatory `pr-main.yml` CI, plus a 2-approval + `CODEOWNERS` Ruleset bypassed by policy for P0 hotfixes—move `CODEOWNERS` into baseline if required for P0), separate `release/*` deletion/creation bypass if cleaning up release branches, and layer two `v*` Tag Rulesets (no-bypass immutability plus `Restrict creations` bypassed by Maintainers / Release Managers). GitHub Environments' built-in Required Reviewers passes on **any one** approval; enable `Prevent self-review` and use a Custom Deployment Protection Rule if strict multi-person production quorum is required.
- **Enforce cross-repo and mobile App rollout order:** For multi-repo changes involving databases and mobile clients, roll out strictly as **`db` -> backend services -> web/admin -> mobile App (production build & store review -> merge to `main` after approval)**, keep DB/API changes backward-compatible (Expand-Contract), and run a legacy-App-against-staging compatibility smoke test before shipping backend changes.
- **Respect existing repository templates (never overwrite silently):** During daily execution (Issues, PRs, design docs), always use the target repository's existing templates first and fall back to `assets/` only when missing. During bootstrap or audit, create missing files by default; for any file that already exists (`.github/` templates, workflows, `CODEOWNERS`, `AGENTS.md`, `CONTRIBUTING.md`), report differences and ask before merging incrementally—never silently overwrite repository-specific rules or CI steps.
- **Confirm remote mutations:** Before creating public Releases, pushing release/hotfix tags, merging into `main`, or applying destructive Git operations, confirm scope and target state with the user unless already explicitly authorized.

## Read by task

| Current task | Reference | Assets / scripts |
| --- | --- | --- |
| Run or migrate to **AoneFlow** (`epic/*`, rebuildable `dev`, selective `release/*`, DB Expand-Only) | [AoneFlow guide](references/aoneflow.md) | [Rebuild dev workflow](assets/workflows/rebuild-dev.yml), [PR to main workflow](assets/workflows/pr-main.yml), [AGENTS template](assets/AGENTS.md.tmpl) |
| Bootstrap `.github/`, CI gates, layered Rulesets, Environments, `AGENTS.md`, or labels | [Repository bootstrap](references/repo-bootstrap.md) | [PR template](assets/pull_request_template.md), [Issue templates](assets/issue-templates/config.yml), [PR to dev workflow](assets/workflows/pr-dev.yml), [AGENTS template](assets/AGENTS.md.tmpl), [Label script](scripts/init-labels.sh) |
| Create Issues, cut task branches, write commits, open or review PRs | [Daily development](references/daily-dev.md) | [PR template](assets/pull_request_template.md), [Bug template](assets/issue-templates/bug.yml), [Feature template](assets/issue-templates/feature.yml) |
| Cut `release/*`, push `rc` or formal tags, run P0 hotfix, multi-repo/App rollout, rollback, or `main -> dev` sync | [Release and hotfix](references/release-hotfix.md) | [PR to main workflow](assets/workflows/pr-main.yml), [Sync workflow](assets/workflows/sync-main-to-dev.yml), [Hotfix template](assets/issue-templates/hotfix.yml) |
| Draft or review single-repo or cross-repo technical design documents | [Technical design](references/tech-design.md) | [Design doc template](assets/design-doc-template.md) |

## Execution workflow

1. **Identify topology and mode:** Confirm the repository's topology (**AoneFlow**, **Scaled TBD**, or **Dual-Trunk**) and whether the request is a **Bootstrap/Audit** task or an **Execution** task.
2. **Load only the matching reference:** Read the relevant file(s) in `references/` and adapt templates from `assets/` to the repository's actual stack, PRD tracker (e.g., Feishu, Linear, Jira, Notion), and shared governance repository (e.g., `engineering` or `.github`). When generating `AGENTS.md`, keep **only** the repository's selected topology block.
3. **Verify locally before pushing:** Validate generated YAML syntax, verify branch base and cleanliness (`git status`, `git log --oneline -n 5`), check Conventional Commit and PR title formats, and run the repository's lint/test/build commands when code changes are involved.
4. **Deliver clear handoff:** Report files created or updated, commands run and their results, and any manual GitHub UI steps that still require repository admin permissions (such as Rulesets, Environments, or Secrets).
