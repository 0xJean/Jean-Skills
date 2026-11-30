# Scaled TBD Daily Development Workflow

Use this reference when creating Issues, cutting short-lived branches from remote `main`, gating incomplete work behind Feature Flags, writing commits, or opening and reviewing pull requests in a single-trunk repository.

## Branching rules (Scaled TBD)

| Branch | Naming pattern | Cut from | PR target | Merge method | Lifecycle |
| --- | --- | --- | --- | --- | --- |
| Production trunk | `main` | Long-lived (sole trunk & default branch) | None | None | Always green and releasable; accepts short-lived task branches via **Squash merge**; no direct push or force push |
| Short-lived task branch | `feat/<id>-<slug>`, `fix/<id>-<slug>`, `hotfix/<id>-<slug>`, `chore/<slug>`, `refactor/<slug>`, `docs/<slug>` | Remote `main` | `main` | **Squash merge** | `<= 400` lines, `<= 1-2` days lifespan; rebase onto `origin/main` frequently; `--force-with-lease` allowed; auto-delete on merge |
| Scheduled freeze branch *(Release Flow only)* | `release/vX.Y.Z` | Remote `main` | None (tagged directly; never merged back into `main`) | Accepts `cherry-pick/*`, `fix/*`, `hotfix/*`, `docs/*`, `chore/*` via PR | Cut only when scheduled freeze or mobile store review is needed; fixes always land on `main` first, then `cherry-pick -x` into `release/*` |

Rules:
- **No `dev` branch and no personal long-lived branches:** Every engineer branches from and merges back to `main`.
- **Feature Flag discipline:** Any incomplete feature or multi-PR increment merged into `main` must be gated behind a default-off Feature Flag (or branch-by-abstraction) with tests covering both Flag-Off (current production behavior) and Flag-On paths. Open a small follow-up cleanup Issue to remove the flag after rollout stabilizes.
- **Revert-first trunk recovery:** If a merged PR breaks `main` CI or staging, revert the commit on `main` immediately via PR rather than leaving `main` red while debugging forward fixes.
- **Include Issue `<id>` on feature and bug branches:** Use `feat/123-sms-login` or `fix/456-null-guard`; omit the number only for tiny chores/typos that do not require an Issue.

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
`Backlog` -> `Todo` -> `In Progress` -> `In Review` -> `Merged to main` -> `Released`.

Because `main` is the repository's sole default branch, GitHub auto-closes `Closes #<id>` / `Fixes #<id>` cleanly upon merge to `main`:
- **Multi-PR features (`Refs #` vs `Closes #`):** When a feature is delivered across multiple small PRs behind a Feature Flag, link intermediate PRs with `Refs #<id>` and use `Closes #<id>` only on the final PR that completes the acceptance criteria.

## Daily development steps

1. **Create or claim the Issue:** Confirm acceptance criteria (or bug reproduction steps), Feature Flag name (if incremental), and technical design tier (see [tech-design.md](tech-design.md)).
2. **Cut a fresh short-lived branch from remote `main`:**
   ```bash
   git fetch origin main \
     && git switch --no-track -c feat/123-sms-login "$(git rev-parse --verify 'FETCH_HEAD^{commit}')"
   ```
3. **Commit with Conventional Commits:**
   - Format: `<type>(<scope>): <concise summary>` (types: `feat`, `fix`, `refactor`, `docs`, `test`, `chore`, `ci`, `perf`).
   - Add `!` after type/scope or a `BREAKING CHANGE:` footer for breaking changes.
4. **Keep the PR small and short-lived:**
   - One logical slice per PR; target `<= 400` changed lines and merge within 1-2 days so conflicts stay minimal.
   - Use Draft PRs for early feedback, verify tests locally (Flag-Off and Flag-On), and fill out `.github/pull_request_template.md`.
5. **Review and Squash-merge into `main`:**
   - `CODEOWNERS` auto-assigns reviewers; aim for fast reviews (same-day / < 24 hours) so trunk velocity stays high.
   - Focus human review on correctness, Feature Flag safety, maintainability, edge cases, and security; leave formatting to linters.
   - Merge into `main` via **Squash merge** once `pr-ci.yml` passes, conversations are resolved, and required approvals (`1-2` reviewers) are granted.
6. **Verify after merge:**
   - Verify on the repository's `main` staging/preview deployment.
   - For releases, follow [release-hotfix.md](release-hotfix.md) (either tag `main` / use `release-please`, or cut `release/vX.Y.Z` from `main` for scheduled QA freeze).
