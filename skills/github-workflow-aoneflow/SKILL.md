---
name: github-workflow-aoneflow
description: Set up and execute AoneFlow (clean-base selective release) GitHub team collaboration workflows—cutting all feat/*, epic/*, release/*, and hotfix/* branches strictly from remote main, operating dev as a disposable rebuildable integration pool (never merged to main), assembling selective release trains (including split non-App and mobile App batches), enforcing layered GitHub Rulesets and split PR CI gates, promoting verified RC artifacts, running P0 hotfixes, enforcing Expand-Only DB discipline, and authoring tiered design docs and repository AGENTS.md. Use only for repositories adopting or migrating to AoneFlow (do not install alongside github-workflow-tbd or github-workflow-dual-trunk for the same repository); exclude generic Git tutorials or non-GitHub VCS platforms unless explicitly adapted.
---

# GitHub AoneFlow Collaboration Workflow

Bootstrap GitHub repository governance and execute daily development, selective release, P0 hotfix, and technical design workflows using **AoneFlow (Clean-Base Selective Release)**. Load only the references and templates needed for the current task. Respond in the user's requested language and follow the repository's documentation language; this skill's English source does not override either.

## Inspect the repository first

- Check existing branches (`main`, `dev`, `epic/*`, `release/*`, personal branches), default branch, tags, `.github/` files, `AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md`, `docs/design/`, and the project's build/test toolchain before generating files or running Git commands.
- Check whether `gh` CLI is installed and authenticated (`gh auth status`) before executing GitHub API operations (labels, Issues, PRs, Releases, Rulesets).
- **Single-topology discipline:** This skill implements **AoneFlow** exclusively. If an existing repository already uses Scaled Trunk-Based Development or Dual-Trunk, preserve its established topology unless the user explicitly asks to migrate to AoneFlow. Do not mix rules from other topologies into `AGENTS.md` or CI workflows.
- Ask only for missing decisions that change repository configuration or remote mutations (such as migration confirmation, product tracker URL format, or confirmation before pushing tags/merging to `main`).

## Core AoneFlow model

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

origin/main ──cut──▶ hotfix/<id>-<slug> ──▶ staging ──▶ main ──▶ PATCH tag ──▶ sync active release/* + rebuild dev
```

## Non-negotiable guardrails

- **Always cut from remote `main`; never contaminate feature branches:** Cut every `feat/*`, `epic/*`, `release/*`, and `hotfix/*` strictly from remote `main` (`FETCH_HEAD^{commit}`). Retire personal long-lived branches. Never merge `dev` into `main`, and **never** merge `dev` back into `feat/*`, `epic/*`, or `release/*`.
- **Rebuild `dev` cleanly (never merge-reset):** Treat `dev` as a disposable integration pool rebuilt from `origin/main` plus open `env:dev` PRs via `rebuild-dev.yml` using clean `git switch --force-create dev "$MAIN_SHA"` and `--force-with-lease` with a dedicated GitHub App bypass (`DEV_REBUILD_TOKEN`), keeping force-push blocked for humans. Keep all `dev` database migrations **Expand-Only** (additive/nullable) so dropping unselected feature code never breaks the shared `dev` database.
- **Review small diffs before release assembly:** Keep PRs `<= 400` lines. For large features (`> 400` lines, multi-developer, or multi-round AI iterations), cut `epic/<id>-<slug>` from remote `main` and Squash-merge `<= 400`-line sub-PRs into `epic/*` before assembling `release/*`.
- **Treat tags as immutable and pin approved SHAs:** Never delete, move, or re-push published `v*` tags. Always fetch explicitly, verify `FETCH_HEAD^{commit}` matches the recorded CI-green / approved full SHA, and chain tag creation + push with `&&`.
- **Build once, promote across environments:** Deploy the QA-verified `rc` artifact/image digest to `production` (re-tagging the verified digest to `vX.Y.Z`) rather than rebuilding an untested artifact from the `main` merge commit.
- **Respect GitHub Ruleset and Environment limits:** Ruleset bypasses apply to an entire Ruleset (and cannot inspect PR priority), `Restrict creations` / `Restrict deletions` allow only bypass actors to create/delete matching refs (overriding auto-delete), and rules layer across Rulesets. Layer two `main` Rulesets (no-bypass baseline enforcing >= 1 approval + mandatory `pr-main.yml` CI, plus a 2-approval + `CODEOWNERS` Ruleset bypassed by policy for P0 hotfixes—move `CODEOWNERS` into baseline if required for P0), separate `release/*` deletion/creation bypass if cleaning up release branches, and layer two `v*` Tag Rulesets (no-bypass immutability plus `Restrict creations` bypassed by Maintainers / Release Managers). GitHub Environments' built-in Required Reviewers passes on **any one** approval; enable `Prevent self-review` and use a Custom Deployment Protection Rule if strict multi-person production quorum is required.
- **Enforce cross-repo and mobile App rollout order:** For multi-repo changes involving databases and mobile clients, roll out strictly as **`db` -> backend services -> web/admin -> mobile App (production build & store review -> merge to `main` after approval)**, keep DB/API changes backward-compatible (Expand-Contract), split non-App vs App release trains, and run a legacy-App-against-staging compatibility smoke test before shipping backend changes.
- **Respect existing repository templates (never overwrite silently):** During daily execution, always use the target repository's existing templates first and fall back to `assets/` only when missing. During bootstrap or audit, create missing files by default; for any file that already exists (`.github/` templates, workflows, `CODEOWNERS`, `AGENTS.md`, `CONTRIBUTING.md`), report differences and ask before merging incrementally—never silently overwrite repository-specific rules or CI steps.
- **Confirm remote mutations:** Before creating public Releases, pushing release/hotfix tags, merging into `main`, or rebuilding remote `dev`, confirm scope and target state with the user unless already explicitly authorized.

## Read by task

| Current task | Reference | Assets / scripts |
| --- | --- | --- |
| Bootstrap `.github/`, AoneFlow CI gates, `rebuild-dev.yml`, layered Rulesets, Environments, `AGENTS.md`, or labels | [Repository bootstrap](references/repo-bootstrap.md) | [PR feature workflow](assets/workflows/pr-feature.yml), [PR main workflow](assets/workflows/pr-main.yml), [Rebuild dev workflow](assets/workflows/rebuild-dev.yml), [PR template](assets/pull_request_template.md), [Issue templates](assets/issue-templates/config.yml), [AGENTS template](assets/AGENTS.md.tmpl), [Label script](scripts/init-labels.sh) |
| Create Issues, cut `feat/*`/`epic/*` from `main`, use `env:dev`, write commits, open or review PRs | [Daily development](references/daily-dev.md) | [PR template](assets/pull_request_template.md), [Bug template](assets/issue-templates/bug.yml), [Feature template](assets/issue-templates/feature.yml) |
| Assemble selective `release/*`, push `rc` or formal tags, run P0 hotfix, multi-repo/App rollout, rollback, or rebuild `dev` | [Release and hotfix](references/release-hotfix.md) | [PR main workflow](assets/workflows/pr-main.yml), [Rebuild dev workflow](assets/workflows/rebuild-dev.yml), [Hotfix template](assets/issue-templates/hotfix.yml) |
| Draft or review single-repo or cross-repo technical design documents | [Technical design](references/tech-design.md) | [Design doc template](assets/design-doc-template.md) |

## Execution workflow

1. **Identify mode:** Confirm whether the request is a **Bootstrap/Audit** task or a **Daily / Release / Hotfix / Design** execution task, and verify the repository's branch state before mutating anything.
2. **Load only the matching reference:** Read the relevant file(s) in `references/` and adapt templates from `assets/` to the repository's actual stack, PRD tracker (e.g., Feishu, Linear, Jira, Notion), and shared governance repository (e.g., `engineering` or `.github`).
3. **Verify locally before pushing:** Validate generated YAML syntax, verify branch base (`git merge-base --is-ancestor origin/main HEAD` and no `dev` commits merged in), verify cleanliness (`git status`, `git log --oneline -n 5`), check Conventional Commit and PR title formats, and run the repository's lint/test/build commands when code changes are involved.
4. **Deliver clear handoff:** Report files created or updated, commands run and their results, and any manual GitHub UI steps that still require repository admin permissions (such as Rulesets, `DEV_REBUILD_TOKEN` GitHub App bypass, Environments, or Secrets).
