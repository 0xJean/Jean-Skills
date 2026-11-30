---
name: github-workflow-dual-trunk
description: Set up and execute Dual-Trunk (dev -> release/* -> main -> dev) GitHub team collaboration workflows—cutting short-lived task branches from remote dev with Feature Flags for incomplete work, split dev/main PR CI gates, layered GitHub Rulesets and Environments, release and RC tag promotion, Merge-commit back-merge and diverged sync/* procedures, P0 hotfixes from main, multi-repo and mobile App rollout ordering, tiered technical design docs, and repository AGENTS.md. Use only for repositories adopting or operating Dual-Trunk (do not install alongside github-workflow-aoneflow or github-workflow-tbd for the same repository); exclude generic Git tutorials or non-GitHub VCS platforms unless explicitly adapted.
---

# GitHub Dual-Trunk Collaboration Workflow

Bootstrap GitHub repository governance and execute daily development, release-train, P0 hotfix, and technical design workflows using **Dual-Trunk (`dev -> release/* -> main -> dev`)**. Load only the references and templates needed for the current task. Respond in the user's requested language and follow the repository's documentation language; this skill's English source does not override either.

## Inspect the repository first

- Check existing branches (`main`, `dev`, `release/*`, any personal branches), default branch, tags, `.github/` files, `AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md`, `docs/design/`, and the project's build/test toolchain before generating files or running Git commands.
- Check whether `gh` CLI is installed and authenticated (`gh auth status`) before executing GitHub API operations (labels, Issues, PRs, Releases, Rulesets).
- **Single-topology discipline:** This skill implements **Dual-Trunk** exclusively (`dev` is the fixed release-train upstream; incomplete work on `dev` is gated behind Feature Flags). If an existing repository already uses AoneFlow (rebuildable `dev` pool) or Scaled TBD (single `main` trunk), preserve its established topology unless the user explicitly asks to migrate to Dual-Trunk. Do not mix rules from other topologies into `AGENTS.md` or CI workflows.
- Ask only for missing decisions that change repository configuration or remote mutations (such as default branch choice `dev` vs `main`, product tracker URL format, or confirmation before pushing tags/merging to `main`).

## Core Dual-Trunk model

```text
origin/dev ──cut──▶ feat/<id>-<slug> ──Squash──▶ dev (auto-deploy dev; unfinished work behind Feature Flags)
                                                  │
                                           cut release/vX.Y.Z (code freeze)
                                                  │
                                           rc tag -> staging QA -> qa-approved
                                                  │
                                           Merge commit PR -> main -> vX.Y.Z tag -> promote RC to production
                                                  │
                                           Merge commit back-merge (main -> dev or sync/* -> dev)

origin/main ──cut──▶ hotfix/<id>-<slug> ──▶ staging ──▶ Merge commit -> main -> PATCH tag -> Merge commit back-merge -> dev
```

## Non-negotiable guardrails

- **Preserve Merge-commit ancestry on back-merges:** Back-merge `main -> dev` (and freeze-period `release/* -> dev`) via **Merge commit** only—never Squash merge, never enable `Require linear history` on `dev`, and allow `main`, `release/*`, and `sync/*` in `pr-dev.yml`. When `dev` has moved ahead, cut a temporary `sync/*` branch from remote `dev` rather than merging `dev` into `main` or `release/*`.
- **Keep `dev` buildable and Feature-Flag incomplete work:** Cut task branches from remote `dev` (`FETCH_HEAD^{commit}`) and retire personal long-lived branches. Because `release/*` cuts from `dev`, hide incomplete features behind default-off **Feature Flags** before merging into `dev`; if a merged PR breaks `dev`, **revert** it first rather than patching forward.
- **Treat tags as immutable and pin approved SHAs:** Never delete, move, or re-push published `v*` tags. Always fetch explicitly, verify `FETCH_HEAD^{commit}` matches the recorded CI-green / approved full SHA, and chain tag creation + push with `&&`.
- **Build once, promote across environments:** Deploy the QA-verified `rc` artifact/image digest to `production` (re-tagging the verified digest to `vX.Y.Z`) rather than rebuilding an untested artifact from the `main` merge commit.
- **Respect GitHub Ruleset and Environment limits:** Ruleset bypasses apply to an entire Ruleset (and cannot inspect PR priority), `Restrict creations` / `Restrict deletions` allow only bypass actors to create/delete matching refs (overriding auto-delete), and rules layer across Rulesets. Layer two `main` Rulesets (no-bypass baseline enforcing >= 1 approval + mandatory `pr-main.yml` CI, plus a 2-approval + `CODEOWNERS` Ruleset bypassed by policy for P0 hotfixes—move `CODEOWNERS` into baseline if required for P0), separate `release/*` deletion/creation bypass if cleaning up release branches, and layer two `v*` Tag Rulesets (no-bypass immutability plus `Restrict creations` bypassed by Maintainers / Release Managers). GitHub Environments' built-in Required Reviewers passes on **any one** approval; enable `Prevent self-review` and use a Custom Deployment Protection Rule if strict multi-person production quorum is required.
- **Enforce cross-repo and mobile App rollout order:** For multi-repo changes involving databases and mobile clients, roll out strictly as **`db` -> backend services -> web/admin -> mobile App (production build & store review -> merge to `main` after approval)**, keep DB/API changes backward-compatible (Expand-Contract), and run a legacy-App-against-staging compatibility smoke test before shipping backend changes.
- **Respect existing repository templates (never overwrite silently):** During daily execution, always use the target repository's existing templates first and fall back to `assets/` only when missing. During bootstrap or audit, create missing files by default; for any file that already exists (`.github/` templates, workflows, `CODEOWNERS`, `AGENTS.md`, `CONTRIBUTING.md`), report differences and ask before merging incrementally—never silently overwrite repository-specific rules or CI steps.
- **Confirm remote mutations:** Before creating public Releases, pushing release/hotfix tags, merging into `main`, or applying destructive Git operations, confirm scope and target state with the user unless already explicitly authorized.

## Read by task

| Current task | Reference | Assets / scripts |
| --- | --- | --- |
| Bootstrap `.github/`, split `dev`/`main` PR CI gates, `sync-main-to-dev.yml`, layered Rulesets, Environments, `AGENTS.md`, or labels | [Repository bootstrap](references/repo-bootstrap.md) | [PR dev workflow](assets/workflows/pr-dev.yml), [PR main workflow](assets/workflows/pr-main.yml), [Sync workflow](assets/workflows/sync-main-to-dev.yml), [PR template](assets/pull_request_template.md), [Issue templates](assets/issue-templates/config.yml), [AGENTS template](assets/AGENTS.md.tmpl), [Label script](scripts/init-labels.sh) |
| Create Issues, cut task branches from `dev`, write commits, open or review PRs | [Daily development](references/daily-dev.md) | [PR template](assets/pull_request_template.md), [Bug template](assets/issue-templates/bug.yml), [Feature template](assets/issue-templates/feature.yml) |
| Cut `release/*` from `dev`, push `rc` or formal tags, run P0 hotfix, multi-repo/App rollout, rollback, or `main -> dev` back-merge | [Release and hotfix](references/release-hotfix.md) | [PR main workflow](assets/workflows/pr-main.yml), [Sync workflow](assets/workflows/sync-main-to-dev.yml), [Hotfix template](assets/issue-templates/hotfix.yml) |
| Draft or review single-repo or cross-repo technical design documents | [Technical design](references/tech-design.md) | [Design doc template](assets/design-doc-template.md) |

## Execution workflow

1. **Identify mode:** Confirm whether the request is a **Bootstrap/Audit** task or a **Daily / Release / Hotfix / Design** execution task, and inspect `main` and `dev` ancestry before mutating anything.
2. **Load only the matching reference:** Read the relevant file(s) in `references/` and adapt templates from `assets/` to the repository's actual stack, PRD tracker (e.g., Feishu, Linear, Jira, Notion), and shared governance repository (e.g., `engineering` or `.github`).
3. **Verify locally before pushing:** Validate generated YAML syntax, verify branch base (`git fetch origin dev` for task branches or `git fetch origin main` for hotfixes), check cleanliness (`git status`, `git log --oneline -n 5`), check Conventional Commit and PR title formats, and run the repository's lint/test/build commands when code changes are involved.
4. **Deliver clear handoff:** Report files created or updated, commands run and their results, and any manual GitHub UI steps that still require repository admin permissions (such as Rulesets, Environments, Secrets, or `Allow GitHub Actions to create and approve pull requests`).
