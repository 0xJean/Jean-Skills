---
name: github-workflow-tbd
description: Set up and execute Scaled Trunk-Based Development (TBD / Release Flow) GitHub team collaboration workflows—operating a single long-lived main trunk with short-lived Squash-merged task branches, Feature Flags for incomplete work, continuous tag or release-please delivery alongside optional scheduled release/* freeze branches (fix on main first, then cherry-pick -x into release/*), layered GitHub Rulesets and PR CI gates, verified RC artifact promotion, P0 hotfix procedures, multi-repo and mobile App rollout ordering, and repository AGENTS.md. Use only for repositories adopting or migrating to Scaled TBD / Release Flow (do not install alongside github-workflow-aoneflow or github-workflow-dual-trunk for the same repository); exclude generic Git tutorials or non-GitHub VCS platforms unless explicitly adapted.
---

# GitHub Scaled Trunk-Based Development (TBD) Workflow

Bootstrap GitHub repository governance and execute daily development, continuous or Release Flow releases, P0 hotfixes, and technical design workflows using **Scaled Trunk-Based Development (TBD / Release Flow)**. Load only the references and templates needed for the current task. Respond in the user's requested language and follow the repository's documentation language; this skill's English source does not override either.

## Inspect the repository first

- Check existing branches (`main`, `release/*`, any legacy `dev` or personal branches), default branch, tags, `.github/` files, `AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md`, `docs/design/`, Feature Flag libraries, and the project's build/test toolchain before generating files or running Git commands.
- Check whether `gh` CLI is installed and authenticated (`gh auth status`) before executing GitHub API operations (labels, Issues, PRs, Releases, Rulesets).
- **Single-topology discipline:** This skill implements **Scaled TBD / Release Flow** exclusively (single long-lived `main` trunk; no `dev` branch). If an existing repository already uses AoneFlow or Dual-Trunk, preserve its established topology unless the user explicitly asks to migrate to Scaled TBD. Do not mix `dev`-branch rules from other topologies into `AGENTS.md` or CI workflows.
- Ask only for missing decisions that change repository configuration or remote mutations (such as continuous direct tagging vs Release Flow `release/*` branches, `release-please` usage, product tracker URL format, or confirmation before pushing tags/merging to `main`).

## Core Scaled TBD / Release Flow model

```text
Continuous Delivery mode (no freeze branch):
origin/main ──cut──▶ feat/<id>-<slug> (<= 1-2 days) ──Squash──▶ main ──▶ vX.Y.Z tag (or release-please) ──▶ staging -> production

Release Flow mode (scheduled freeze / mobile App store review):
origin/main ──cut──▶ feat/<id>-<slug> (Feature Flagged) ──Squash──▶ main ──cut──▶ release/vX.Y.Z ──▶ rc tag -> staging QA -> vX.Y.Z tag -> production
                                                                      │                                ▲
                                                                      └── fix/hotfix PR to main FIRST ─┴── cherry-pick -x into release/vX.Y.Z
```

## Non-negotiable guardrails

- **Single long-lived trunk (`main`) with short-lived branches:** Never maintain a long-lived `dev` branch or personal long-lived branches. Cut short-lived `feat/*`, `fix/*`, `hotfix/*`, `chore/*`, `refactor/*`, and `docs/*` branches strictly from remote `main` (`FETCH_HEAD^{commit}`) and merge via **Squash merge** (`<= 400` lines, ideally within 1-2 days).
- **Keep `main` releasable at all times (Feature Flags + revert-first):** Hide incomplete features behind default-off **Feature Flags** or branch-by-abstraction before merging into `main`. If a merged PR breaks `main`, **revert** it first rather than patching forward on a broken trunk.
- **Fix on `main` first during Release Flow freezes and hotfixes:** When using `release/vX.Y.Z` freeze branches, never fix a bug exclusively on `release/*`. Land the fix on **`main` first**, then port it to the active `release/vX.Y.Z` via `cherry-pick -x` so future releases never regress.
- **Treat tags as immutable and pin approved SHAs:** Never delete, move, or re-push published `v*` tags. Always fetch explicitly, verify `FETCH_HEAD^{commit}` matches the recorded CI-green / approved full SHA, and chain tag creation + push with `&&`.
- **Build once, promote across environments:** Deploy the QA-verified `rc` (or staging) immutable artifact/image digest to `production` (re-tagging the verified digest to `vX.Y.Z`) rather than rebuilding an untested artifact for production.
- **Respect GitHub Ruleset and Environment limits:** Ruleset bypasses apply to an entire Ruleset (and cannot inspect PR priority), `Restrict creations` / `Restrict deletions` allow only bypass actors to create/delete matching refs (overriding auto-delete), and rules layer across Rulesets. Layer `main` Rulesets (no-bypass baseline enforcing >= 1 approval + mandatory `pr-ci.yml` CI, plus an optional 2-approval + `CODEOWNERS` Ruleset bypassed by policy for P0 hotfixes—move `CODEOWNERS` into baseline if required for P0), separate `release/*` deletion/creation bypass if cleaning up release branches, and layer two `v*` Tag Rulesets (no-bypass immutability plus `Restrict creations` bypassed by Maintainers / Release Managers). GitHub Environments' built-in Required Reviewers passes on **any one** approval; enable `Prevent self-review` and use a Custom Deployment Protection Rule if strict multi-person production quorum is required.
- **Enforce cross-repo and mobile App rollout order:** For multi-repo changes involving databases and mobile clients, roll out strictly as **`db` -> backend services -> web/admin -> mobile App (production build & store review -> publish/tag after approval)**, keep DB/API changes backward-compatible (Expand-Contract), and run a legacy-App-against-staging compatibility smoke test before shipping backend changes.
- **Respect existing repository templates (never overwrite silently):** During daily execution, always use the target repository's existing templates first and fall back to `assets/` only when missing. During bootstrap or audit, create missing files by default; for any file that already exists (`.github/` templates, workflows, `CODEOWNERS`, `AGENTS.md`, `CONTRIBUTING.md`), report differences and ask before merging incrementally—never silently overwrite repository-specific rules or CI steps.
- **Confirm remote mutations:** Before creating public Releases, pushing release/hotfix tags, merging into `main`, or applying destructive Git operations, confirm scope and target state with the user unless already explicitly authorized.

## Read by task

| Current task | Reference | Assets / scripts |
| --- | --- | --- |
| Bootstrap `.github/`, single-trunk `pr-ci.yml`, layered Rulesets, Environments, `AGENTS.md`, or labels | [Repository bootstrap](references/repo-bootstrap.md) | [PR CI workflow](assets/workflows/pr-ci.yml), [PR template](assets/pull_request_template.md), [Issue templates](assets/issue-templates/config.yml), [AGENTS template](assets/AGENTS.md.tmpl), [Label script](scripts/init-labels.sh) |
| Create Issues, cut short-lived branches from `main`, manage Feature Flags, write commits, open or review PRs | [Daily development](references/daily-dev.md) | [PR template](assets/pull_request_template.md), [Bug template](assets/issue-templates/bug.yml), [Feature template](assets/issue-templates/feature.yml) |
| Release from `main` or `release/*`, `cherry-pick -x` freeze fixes, push tags, run P0 hotfix, multi-repo/App rollout, or rollback | [Release and hotfix](references/release-hotfix.md) | [PR CI workflow](assets/workflows/pr-ci.yml), [Hotfix template](assets/issue-templates/hotfix.yml) |
| Draft or review single-repo or cross-repo technical design documents | [Technical design](references/tech-design.md) | [Design doc template](assets/design-doc-template.md) |

## Execution workflow

1. **Identify mode and release style:** Confirm whether the request is a **Bootstrap/Audit** task or a **Daily / Release / Hotfix / Design** execution task, and confirm whether the repository releases directly from `main` (CD / `release-please`) or cuts scheduled `release/*` freeze branches (Release Flow).
2. **Load only the matching reference:** Read the relevant file(s) in `references/` and adapt templates from `assets/` to the repository's actual stack, Feature Flag mechanism, PRD tracker (e.g., Feishu, Linear, Jira, Notion), and shared governance repository (e.g., `engineering` or `.github`).
3. **Verify locally before pushing:** Validate generated YAML syntax, verify branch base (`git fetch origin main`), check cleanliness (`git status`, `git log --oneline -n 5`), check Conventional Commit and PR title formats, and run the repository's lint/test/build commands when code changes are involved.
4. **Deliver clear handoff:** Report files created or updated, commands run and their results, and any manual GitHub UI steps that still require repository admin permissions (such as Rulesets, Environments, or Secrets).
