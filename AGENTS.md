# Agent Development & Operations Guide

## Tier: Library (`libs`)

Local `.kiro/` steering files (if present) or the instructions in this document serve as authoritative reference.
---

## 1. Architectural Precedence & Steering Files

Before planning or writing any code, inspect the repository's `.kiro/steering/` files:

1. `.kiro/steering/product.md` — Package purpose, consumers, and API contracts.
2. `.kiro/steering/structure.md` — Source layout, entry points, and export conventions.
3. `.kiro/steering/tech.md` — Build tooling, peer dependencies, and testing setup.
4. `.kiro/steering/deploy.md` — Registry targets, version bump rules, and publish workflow.

> **Precedence Rule**: Local `.kiro/steering/` files are authoritative and supersede workspace or global defaults.

---

## 2. Pre-Publish Verification Gates

Before staging or committing any changes, run and pass all of the following:

1. **Type Checking**: `tsc -b` with zero errors.
2. **Automated Tests**: `npm test` with 100% passing tests.
3. **Linting & Style**: `npm run lint` and `npx prettier --check .` with zero errors.
4. **Build**: `npm run build` — compiled output in `dist/` must be clean and complete.

> **Version Bump**: The `package.json` version **must** be bumped before opening a release PR. If the version already exists in the target registry, the publish workflow will skip publication silently.

Commits follow **Conventional Commits**: `feat(<scope>): ...`, `fix(<scope>): ...`, `chore(<scope>): ...`, `docs(<scope>): ...`, `test(<scope>): ...`.

---

## 3. Branching Strategy & Release Lifecycle (CalVer)

```
feature/*  ──(PR)──>  dev  ──(cut)──>  release/<calver>  ──(PR)──>  master
```

- `feature/*` — Working branches off `dev` (`feat/*`, `fix/*`, `chore/*`, `docs/*`).
- `dev` — Integration branch; CI runs here.
- `release/<calver>` — Staged release candidate cut from `dev`. Format: `YYYY.0M.0D` (append `.1`, `.2` for multiple same-day releases).
- `master` — Triggers npm publication on merge.

> **Rule**: Never commit directly to `dev` or `master`. All changes require a PR.

### 3.1 Focused Feature PR Rule (Individual & Discrete PRs)

> **Rule**: Features, enhancements, bug fixes, and chores should be developed on dedicated branches and opened as individual, focused PRs targeting `dev`. Opening separate PRs per feature or fix is encouraged to ensure isolated risk, granular automated testing, and concise code reviews.
>
> **Batching Disallowed**: Monolithic PRs bundling multiple unrelated features, fixes, or chores together are discouraged. Each distinct change should be delivered through its own discrete PR.

### 3.1 Single Consolidated Feature PR Rule (No Fragmented PRs)

> **Rule**: Opening multiple fragmented feature-to-`dev` PRs is strictly prohibited. Multiple related features, enhancements, bug fixes, or chores must be consolidated and merged into `dev` in a single combined PR.
>
> **Exception**: High-impact or breaking architectural migrations (e.g., major TypeScript 7 migration, breaking database engine overhauls, or breaking framework upgrades) may be opened as standalone dedicated PRs to isolate risk.

### The Promotion Lifecycle:

1. **Feature Phase (`feature/*` -> `dev`)**:
   - Branch off `dev`: `git checkout dev && git pull origin dev && git checkout -b feat/<name>`.
   - Implement & consolidate related features/fixes into a single PR, verify locally, commit, and push: `git push -u origin feat/<name>`.
   - Open PR targeting `dev`: `gh pr create --base dev --head feat/<name> ...`.
2. **Release Candidate Phase (`dev` -> `release/<calver>`)**:
   - Pull updated `dev`: `git checkout dev && git pull origin dev`.
   - Branch using CalVer format `YYYY.0M.0D`: `git checkout -b release/YYYY.0M.0D` (append `.1`, `.2` for multiple daily releases).
   - Verify full test suite passes on the release branch.
   - Push release branch to origin: `git push -u origin release/YYYY.0M.0D`.
   - Open PR targeting `master`: `gh pr create --base master --head release/YYYY.0M.0D --title "release: YYYY.0M.0D [dev -> master]" ...` (merge using **Merge Commit**).

---

## 4. PR Quality Gates & Seer Remediation Loop

1. **Never merge immediately** — wait for CI and Seer to complete.
2. **Poll**: `gh pr checks <pr-number>` and `gh pr view <pr-number> --json reviews,comments`.
3. **Zero open comments** — address every comment from humans, bots (Socket Security), and Seer. Fix the code, add tests, push, reply on the thread, then resolve it:
   ```bash
   gh api graphql -f query='mutation($threadId: ID!) {
     resolveReviewThread(input: { threadId: $threadId }) {
       thread { isResolved }
     }
   }' -F threadId="<thread_id>"
   ```
4. Verify Seer Code Review is green (`SUCCESS`) before proceeding.

---

## 5. HARD GATE: Explicit Merge Authorization

Even when all checks pass with zero open comments, **agents must never merge autonomously**.

Ask the user:

### Merge Strategy by Phase:

- **[Phase 1: Feature -> dev]** Use **SQUASH MERGE** (`--squash`):

  ```bash
  gh pr merge <pr-number> --squash --delete-branch
  ```
  - Keeps `dev` clean, 1 commit per consolidated feature/fix.

- **[Phase 2: release -> master]** Use **MERGE COMMIT** (`--merge` / `--no-ff`):
  ```bash
  gh pr merge <pr-number> --merge --delete-branch
  ```
  - Keeps exact `dev` commit SHAs in `master`'s git tree.
  - Ensures `dev` and `master` never diverge.
  - Releases are cleanly tagged at the merge commit.

> **Rule**: Rebase merges (`--rebase`) are strictly prohibited.

---

## 6. Post-Merge Publication Monitoring

After merging to `master`:

1. Monitor the GitHub Actions `publish.yml` workflow: `gh run list --workflow=publish.yml --limit 1`.
2. Verify the package version is live in the target registry (see `.kiro/steering/deploy.md` for registry-specific commands).
3. If publication fails, follow the **Rollback Procedure** in `.kiro/steering/deploy.md` (never unpublish — publish a corrective patch version).

> **Downstream impact**: Libraries must be published before `infra`, `backend`, or `front-end` repos consume the new release. Refer to Section 8 for the full deployment order.

---

## 7. Agent Decision & Confirmation Protocol

### 7.1 Confirm Before Acting

When the next action is unclear, the agent **must stop and ask** before proceeding. Never guess.

Situations requiring explicit confirmation:

- Which branch to target when ambiguous.
- Whether to proceed with a breaking API change or version bump type.
- Whether a found issue is in scope for the current task.

> **Rule**: A short clarifying question is always preferable to an incorrect autonomous action.

### 7.2 No Guessing Root Causes

When investigating a bug or failure, **do not assume a cause without evidence**.

- Read the actual error output or failing test first.
- If evidence is not accessible, ask: _"Can you share the output of `<command>` so I can confirm the root cause?"_
- Only propose a fix after the cause is confirmed by observable output.

---

## 7. Agent Decision & Confirmation Protocol

### 7.1 Confirm Before Acting

When the next action is unclear, the agent **must stop and ask** before proceeding. Never guess.

Situations requiring explicit confirmation:

- Which branch to target when ambiguous.
- Whether to proceed with a breaking API change or version bump type.
- Whether a found issue is in scope for the current task.
- Modifying, creating, or deleting any GitHub Actions workflow files (`.github/workflows/*`).
- Connecting to remote servers (dev or prod) via SSH, remote Docker, or direct shell.
- Modifying standardized configuration files (e.g., `tsconfig*.json`, `package.json` scripts/engines, `.eslintrc*`, `eslint.config.*`, `.prettierrc*`, `vite.config.*`).

> **Rule**: A short clarifying question is always preferable to an incorrect autonomous action.

### 7.2 No Guessing Root Causes

When investigating a bug or failure, **do not assume a cause without evidence**.

- Read the actual error output or failing test first.
- If evidence is not accessible, ask: _"Can you share the output of `<command>` so I can confirm the root cause?"_
- Only propose a fix after the cause is confirmed by observable output.

### 7.3 Standardized Configuration Protection Rule

All configuration files for this library have been standardized (including `"types": ["node"]` and `"lib": ["ES2024"]` in `tsconfig*.json`, `package.json` engines/scripts, prettier, and eslint configs).

- Agents **must not** modify, override, or revert standardized configuration files without explicit user permission.
- If a dependency update, build failure, or new tooling requirement appears to necessitate altering compiler options, `types`, `lib`, scripts, or build targets, the agent **must halt and request explicit approval** before modifying any configuration file.

### 7.4 GitHub Actions Workflow Protection Rule

Agents **must not** modify, create, rename, or delete any GitHub Actions workflow files (`.github/workflows/*`) or CI/CD configuration files under any circumstances without prior explicit user authorization.

### 7.5 Remote Server Access Restriction Rule

Agents **must never** connect to remote development or production servers (via SSH, remote Docker socket/daemon, or direct host shell) without explicit user authorization. All infrastructure inspection, remote log viewing, container management, or host-level troubleshooting requires prior explicit permission from the user.

---

## 8. Artifact & Documentation Persistence

All plans, analysis reports, architecture designs, and specifications generated by agents must be saved into documentation within this repository (in `docs/` or root-level markdown files).

---

## 7. Agent Decision & Confirmation Protocol

### 7.1 Confirm Before Acting

When the next action is unclear, the agent **must stop and ask** before proceeding. Never guess.

Situations requiring explicit confirmation:

- Which branch to target when ambiguous.
- Whether to proceed with a breaking API change or version bump type.
- Whether a found issue is in scope for the current task.
- Modifying standardized configuration files (e.g., `tsconfig*.json`, `package.json` scripts/engines, `.eslintrc*`, `eslint.config.*`, `.prettierrc*`, `vite.config.*`).

> **Rule**: A short clarifying question is always preferable to an incorrect autonomous action.

### 7.2 No Guessing Root Causes

When investigating a bug or failure, **do not assume a cause without evidence**.

- Read the actual error output, build logs, or failing test first.
- If evidence is not accessible, ask: _"Can you share the output of `<command>` so I can confirm the root cause?"_
- Only propose a fix after the cause is confirmed by observable output.

### 7.3 Standardized Configuration Protection Rule

All configuration files for this library have been standardized (including `"types": ["node"]` and `"lib": ["ES2024"]` in `tsconfig*.json`, `package.json` engines/scripts, prettier, and eslint configs).

- Agents **must not** modify, override, or revert standardized configuration files without explicit user permission.
- If a dependency update, build failure, or new tooling requirement appears to necessitate altering compiler options, `types`, `lib`, scripts, or build targets, the agent **must halt and request explicit approval** before modifying any configuration file.

---

## 8. Artifact & Documentation Persistence

All plans, analysis reports, architecture designs, and specifications generated by agents must be saved into documentation within this repository (in `docs/` or root-level markdown files).
