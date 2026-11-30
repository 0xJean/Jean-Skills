# Dual-Trunk Daily Development Workflow

Use this reference when creating Issues, cutting task branches from remote `dev`, writing commits, opening or reviewing pull requests, or managing project boards in a Dual-Trunk repository.

## Branching rules (Dual-Trunk)

| Branch | Naming pattern | Cut from | PR target | Merge method | Lifecycle |
| --- | --- | --- | --- | --- | --- |
| Production trunk | `main` | Long-lived | None | None | Accepts only `release/*` and `hotfix/*` via **Merge commit**; no direct push or force push |
| Integration trunk | `dev` | Long-lived | None | None | Fixed release-train upstream accepting task branches (**Squash**) and `main`/`release/*`/`sync/*` back-merges (**Merge commit**); auto-deploys `dev` |
| Task branch | `feat/<id>-<slug>`, `fix/<id>-<slug>`, `chore/<slug>`, `refactor/<slug>`, `docs/<slug>` | Remote `dev` | `dev` | **Squash** | Short-lived; rebase onto `origin/dev` regularly; `--force-with-lease` allowed; auto-delete on merge |
| Release freeze branch | `release/vX.Y.Z` | Remote `dev` | `main` | **Merge commit** | Freeze-period fixes (`fix/*`, `docs/*`, `chore/*`) via PR; back-merged to `dev` via Merge commit |
| Back-merge sync branch | `main`, `release/*`, or `sync/<slug>` | `main` / `release/*` (when not diverged) or remote `dev` (for `sync/*`) | `dev` | **Merge commit** | Opened after every `release/*` or `hotfix/*` merges into `main`, or periodically during long freezes |

Rules:
- Retire personal long-lived branches; never branch from per-developer branches.
- Include the Issue `<id>` on feature and bug branches (`feat/123-sms-login`, `fix/456-null-guard`). Omit the number only for tiny chores/typos that do not require an Issue.
- Keep `dev` always buildable and runnable; because `release/*` cuts from `dev`, hide incomplete features behind default-off **Feature Flags** before merging into `dev`. If a merged PR breaks `dev`, **revert** it first rather than patching forward.

## Issue workflow and triage

Issues are the entry point for tracked work inside a repository. External product tools (such as Feishu, Linear, Jira, or Notion) own product-level PRDs and schedules; GitHub Issues own repository-level scope, technical approach, and engineering progress.

| Work type | Issue required? | Template & labels | Branch & PR link |
| --- | --- | --- | --- |
| Bug | Yes | Bug form (`type:bug`) | `fix/<id>-<slug>`, PR body `Fixes #<id>` |
| Production incident | Yes (P0) | Hotfix form (`type:hotfix`, `priority:p0`) | `hotfix/<id>-<slug>`, follow [release-hotfix.md](release-hotfix.md) |
| Feature | Yes (one per affected repo) | Feature form (`type:feature`) | `feat/<id>-<slug>`, PR body `Closes #<id>` (or `Refs #<id>` for intermediate PRs) |
| Tiny tweak, typo, small refactor, docs | No (within team threshold) | Direct PR | `chore/*`, `refactor/*`, `docs/*` |

### Standard label taxonomy

| Dimension | Labels | Meaning |
| --- | --- | --- |
| Type | `type:bug`, `type:feature`, `type:hotfix` | Applied automatically by Issue forms |
| Priority | `priority:p0`, `priority:p1`, `priority:p2`, `priority:p3` | P0: outage/data risk (immediate hotfix); P1: core flow, current cycle; P2: normal backlog; P3: nice-to-have |
| Area | `area:frontend`, `area:backend`, `area:infra` (adapt to repo) | Maps to `CODEOWNERS` |
| Status | `needs-info`, `blocked` | Missing reproduction/spec; external blocker |
| Resolution / Meta | `duplicate`, `wontfix`, `good first issue`, `qa-approved` | Closure metadata and staging QA sign-off |

### Issue lifecycle and closing semantics

Recommended GitHub Projects board columns:
`Backlog` -> `Todo` -> `In Progress` -> `In Review` -> `Merged to dev` -> `Released`.

Because GitHub auto-closes `Closes #123` / `Fixes #123` **only when the PR merges into the repository's default branch**, choose one convention per repository:

- **Multi-PR features (`Refs #` vs `Closes #`):** When a repository's `type:feature` Issue is split into multiple small PRs (`<= 400` lines each), link intermediate PRs with `Refs #<id>` (so they stay traceable without prematurely closing the Issue) and use `Closes #<id>` only on the final PR that completes the acceptance criteria.

| Option | Configuration | Trade-off |
| --- | --- | --- |
| **Default branch = `dev`** (simpler for small/medium teams) | Set `dev` as default branch while keeping `main` protected | `Closes #123` closes automatically on merge to `dev`; reopen or file a bug if QA rejects it. Verify Dependabot and scheduled workflows target the intended branch. |
| **Default branch = `main`** (strict release tracking) | Keep `main` as default branch; use a GitHub Action to move board status to `Merged to dev` on merge to `dev` | Issue stays open until the release merges into `main`; requires extra board automation. |

## Daily development steps

1. **Create or claim the Issue:** Confirm acceptance criteria (or bug reproduction steps), Feature Flag name (if incomplete), and technical design tier (see [tech-design.md](tech-design.md)).
2. **Cut a fresh task branch from remote `dev`:**
   ```bash
   git fetch origin dev \
     && git switch --no-track -c feat/123-sms-login "$(git rev-parse --verify 'FETCH_HEAD^{commit}')"
   ```
3. **Commit with Conventional Commits:**
   - Format: `<type>(<scope>): <concise summary>` (types: `feat`, `fix`, `refactor`, `docs`, `test`, `chore`, `ci`, `perf`).
   - Add `!` after type/scope or a `BREAKING CHANGE:` footer for breaking changes.
4. **Keep the PR small and focused:**
   - One logical change per PR; target `<= 400` changed lines where practical.
   - Use Draft PRs for early feedback, self-review the diff, verify tests locally, and fill out `.github/pull_request_template.md`.
5. **Review and Squash-merge into `dev`:**
   - `CODEOWNERS` auto-assigns reviewers; aim for a 24-hour review SLA.
   - Focus human review on correctness, Feature Flag safety, maintainability, edge cases, and security; leave formatting to linters.
   - After addressing review comments, click **Re-request review**.
   - Merge into `dev` via **Squash merge** once `pr-dev.yml` passes, conversations are resolved, and required approval (1 reviewer) is granted.
6. **Verify after merge:**
   - Merging to `dev` deploys the `dev` environment automatically for developer self-verification.
   - When ready to cut a release train, follow [release-hotfix.md](release-hotfix.md).
