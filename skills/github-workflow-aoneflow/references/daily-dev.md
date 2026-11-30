# AoneFlow Daily Development Workflow

Use this reference when creating Issues, cutting `feat/*` or `epic/*` branches from remote `main`, integrating features into the disposable `dev` pool via `env:dev`, writing commits, or opening and reviewing pull requests.

## Branching rules (AoneFlow)

| Branch | Naming pattern | Cut from | PR target | Merge method | Lifecycle |
| --- | --- | --- | --- | --- | --- |
| Production trunk | `main` | Long-lived (default branch) | None | None | Accepts only `release/*` and `hotfix/*` via Merge commit; no direct push or force push |
| Integration pool | `dev` | Disposable / rebuildable | None | None | Rebuilt cleanly from `origin/main` + open `env:dev` PRs via `rebuild-dev.yml`; **never merges to `main`, never merges back into feature/release branches** |
| Feature epic (large features) | `epic/<id>-<slug>` | Remote `main` | `release/*` (selected batch) | **Merge commit** | Groups `<= 400`-line reviewed sub-PRs for large (`> 400`-line) or multi-developer features |
| Small feature / task branch | `feat/<id>-<slug>`, `fix/<id>-<slug>`, `chore/<slug>`, `refactor/<slug>`, `docs/<slug>` | Remote `main` (or `epic/<id>-<slug>` for sub-PRs) | `epic/*` (for sub-PRs) or `release/*` (when selected to ship) | **Squash** into `epic/*`; **Merge commit** into `release/*` | Clean from `origin/main`; never pull `dev` into it; auto-delete after merge |

Rules:
- **Retire personal long-lived branches:** Do not keep per-developer long-lived branches or cut new work from them.
- **Always cut from remote `main` (`FETCH_HEAD^{commit}`):** Never cut from `dev`.
- **Never merge `dev` back into `feat/*`, `epic/*`, or `release/*`:** `dev` is a one-way integration sink. Pulling `dev` into a feature branch contaminates it with unrelated in-flight features and destroys clean selective releases.
- **Handling collisions in `dev`:**
  - If two features collide while integrating into `dev`, resolve the conflict only on a temporary `dev`-side integration branch—never inside either feature branch.
  - If two features are tightly coupled on the same core module, decide ship order up front: release feature A to `main` first, then rebase feature B onto remote `main` once.
- **Database Expand-Only discipline in `dev`:** Because rebuilding `dev` resets Git code without rolling back the `dev` database, all migrations run in `dev` must be additive/nullable (Expand-Only) and never break columns used by `main`.
- **Cloud coding agents:** Local developers and CLI agents use `feat/<id>-<slug>` / `epic/<id>-<slug>`. If cloud agents auto-create `codex/*` or `claude/*` branches, base them on `origin/main`, include `<id>` in the PR title/body, and allow those prefixes explicitly in `pr-feature.yml`.

## Issue workflow and triage

Issues are the entry point for tracked work inside a repository. External product tools (such as Feishu, Linear, Jira, or Notion) own product-level PRDs and schedules; GitHub Issues own repository-level scope, technical approach, and engineering progress.

| Work type | Issue required? | Template & labels | Branch & PR link |
| --- | --- | --- | --- |
| Bug | Yes | Bug form (`type:bug`) | `fix/<id>-<slug>`, PR body `Fixes #<id>` |
| Production incident | Yes (P0) | Hotfix form (`type:hotfix`, `priority:p0`) | `hotfix/<id>-<slug>`, follow [release-hotfix.md](release-hotfix.md) |
| Feature | Yes (one per affected repo) | Feature form (`type:feature`) | `feat/<id>-<slug>` or `epic/<id>-<slug>`, PR body `Closes #<id>` (or `Refs #<id>` for intermediate sub-PRs) |
| Tiny tweak, typo, small refactor, docs | No (within team threshold) | Direct PR | `chore/*`, `refactor/*`, `docs/*` |

### Standard label taxonomy

| Dimension | Labels | Meaning |
| --- | --- | --- |
| Type | `type:bug`, `type:feature`, `type:hotfix` | Applied automatically by Issue forms |
| Priority | `priority:p0`, `priority:p1`, `priority:p2`, `priority:p3` | P0: outage/data risk (immediate hotfix); P1: core flow, current cycle; P2: normal backlog; P3: nice-to-have |
| Area | `area:frontend`, `area:backend`, `area:infra` (adapt to repo) | Maps to `CODEOWNERS` |
| Status | `needs-info`, `blocked`, `env:dev` | Missing reproduction/spec; external blocker; include open PR in AoneFlow `dev` pool rebuilds |
| Resolution / Meta | `duplicate`, `wontfix`, `good first issue`, `qa-approved` | Closure metadata and staging QA sign-off |

### Issue lifecycle and closing semantics

Recommended GitHub Projects board columns:
`Backlog` -> `Todo` -> `In Progress` -> `In Review` -> `In Dev Pool` -> `In Release` -> `Released`.

- Keep **`main`** as the repository's default branch so `Closes #<id>` / `Fixes #<id>` automatically closes the Issue when the release containing that feature merges into `main`.
- **Multi-PR features (`Refs #` vs `Closes #`):** When an `epic/<id>-<slug>` feature is split into multiple `<= 400`-line sub-PRs, link sub-PRs with `Refs #<id>` and place `Closes #<id>` in the PR that merges the completed feature into `release/*` (or the release PR into `main`).

## Daily development steps

1. **Create or claim the Issue:** Confirm acceptance criteria (or bug reproduction steps) and technical design tier (see [tech-design.md](tech-design.md)).
2. **Cut a clean branch from remote `main`:**
   - **Small/medium feature (`<= 400` lines):**
     ```bash
     git fetch origin main \
       && git switch --no-track -c feat/123-sms-login "$(git rev-parse --verify 'FETCH_HEAD^{commit}')"
     ```
   - **Large feature (`> 400` lines, multi-developer, or multi-round AI iterations):**
     ```bash
     git fetch origin main \
       && git switch --no-track -c epic/123-sms-login "$(git rev-parse --verify 'FETCH_HEAD^{commit}')" \
       && git push -u origin epic/123-sms-login
     ```
     Then cut `<= 400`-line sub-branches (`feat/123-step1`, `feat/123-step2`) from `epic/123-sms-login` and open sub-PRs targeting `epic/123-sms-login`.
3. **Commit with Conventional Commits:**
   - Format: `<type>(<scope>): <concise summary>` (types: `feat`, `fix`, `refactor`, `docs`, `test`, `chore`, `ci`, `perf`).
   - Add `!` after type/scope or a `BREAKING CHANGE:` footer for breaking changes.
4. **Keep every reviewed PR small and focused:**
   - Target `<= 400` changed lines per reviewed PR so code review happens on readable diffs rather than multi-thousand-line release PRs.
   - Use Draft PRs for early feedback, verify tests locally, and fill out `.github/pull_request_template.md`.
5. **Review and integrate:**
   - `CODEOWNERS` auto-assigns reviewers; aim for a 24-hour review SLA.
   - Focus human review on correctness, maintainability, edge cases, and security; leave formatting to linters.
   - For large features, **Squash merge** each reviewed sub-PR into `epic/<id>-<slug>` after CI passes and conversations resolve.
   - To test cross-service integration on the shared `dev` environment, keep a PR open (for `feat/*` or `epic/*` targeting `main` as Draft, or a tracking PR) with the **`env:dev`** label and run `rebuild-dev.yml`.
6. **Verify and promote to release:**
   - Verify cross-service integration in `dev` (`env:dev` pool).
   - When the feature is approved for a release batch, assemble it cleanly into `release/vX.Y.Z` from remote `main` (see [release-hotfix.md](release-hotfix.md)); final QA regression happens strictly on `staging`.
