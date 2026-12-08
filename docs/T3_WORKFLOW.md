# EcoGlobe T3 Code workflow

Use this guide for implementation, fixes, delegation, review, and integration. The user's task defines scope and authorization. Codex coordinates and owns the backend; Claude owns assigned frontend work; GPT-6.2 Astra tests user journeys before UI pull requests; Gemini 4 Neon writes user-facing copy. Ordinary tasks do not need a worker or Council.

## Establish the task

1. Read `AGENTS.md` / `CLAUDE.md` and any target-app or feature contract docs. Inspect the branch, exact HEAD, dirty state, active worktrees, and relevant package scripts. Preserve unrelated changes and running processes.
2. Agree the outcome, executable contract, acceptance criteria, exact editable paths, shared-file writer, and required checks. Include error and permission-denied behavior across portals/roles in the contract.
3. Name one integration owner and one writer for each checkout. Workers must not write into the integration checkout or another worker's checkout.

Codex owns `packages/backend`, Azure SQL schema/migrations, API routes, authorization/RBAC, external integrations (Resend, Stripe, DocuSign, FedEx), runtime/SQL tooling (`scripts/orca-runtime.py`, `scripts/orca-sql.py`), and shared contracts. Claude owns assigned web (`apps/web`), standalone admin (`apps/admin`), mobile (`apps/mobile`), and `@eco-globe/ui` work. The journey tester and the copywriter write no files: the tester reports, and the file's writer applies the copywriter's words. Assign one writer for shared packages (`packages/shared`, `packages/ui`), lockfiles, root configuration, and cross-app tests.

## Select providers and permissions

Use the injected native `t3-code` tools inside T3 Code. The outside-client `t3` server cannot delegate as this thread; do not use it as a fallback.

Call `orchestrator_capabilities` once per thread before delegation, and again only after an error or a provider change. Resolve exact IDs and supported options live. Always pass `target.options` explicitly and check the returned launch receipt (`providerInstanceId`, `model`, `options`) rather than trusting agent self-identification. Report unavailable targets; do not substitute providers, models, or CLI routes. Never request Fast mode or priority service.

| Work | Provider/model preference | Requested options |
| --- | --- | --- |
| Backend and coordination | `codex` / `gpt-6.2-sol` | `reasoningEffort: medium`, `serviceTier: default` |
| Frontend (web, admin, mobile) | `claudeAgent` / `claude-fable-5-2` | `effort: medium`, `fastMode: false` where supported |
| Journey testing before UI PRs | `codex` / `gpt-6.2-astra` | `reasoningEffort: medium`, `serviceTier: default` |
| User-facing copy | Antigravity (`antigravity`) / `gemini-4-neon` | `thought_level: medium` |
| Council | See [Council configuration](TSTACK_SKILLS.md#council-configuration) | High reasoning for each reviewer |

For the copywriter, use an Antigravity instance whose live catalog lists `gemini-4-neon` (such as `antigravity`). Do not use the separate Orchestrator (Neon) model (`gemini-pro-orchestrator-neon`), and do not use Hoably's metered Council instance (`antigravity_hoably_enterprise`), which is billed to Hoably's dedicated GCP project.

Explicitly request `runtimeMode: "auto"` for routine EcoGlobe children so commands do not wait on interactive approvals. Auto mode does not relax a brief: every brief still states the external actions the child must not take (pushes, deployments, shared Azure SQL, Azure Container Apps, Vercel, live Resend/Stripe/DocuSign/FedEx writes, database resets) and its editable paths. Never go beyond `auto` without explicit user authorization. In `auto`, a Codex child can write its worktree's files but not Git's metadata, which lives in the primary checkout's `.git`, so it cannot switch branches or commit. Give it a worktree already at the right base, or have it bring in earlier work with `git diff <base> <commit> | git apply`. It leaves its changes uncommitted, and the supervisor commits them. Record requested settings separately from observed metadata; no runtime mode is a read-only sandbox, so state read-only restrictions in review briefs. Council reviewers keep their own `approval-required` setting in [TSTACK_SKILLS.md](TSTACK_SKILLS.md).

Use native subagents for same-provider work when their model and settings fit the parent. Use `delegate_task` for another provider, user-selected settings, background work, or an isolated checkout. Do not start new top-level threads unless the user asks for them.

## Isolate implementation

1. Use T3-managed `isolation: "worktree"` for implementation. Do not create a child's checkout in the shell or in its prompt. Small documentation-only maintenance can stay in the current checkout when its paths are separate from dirty product work.
2. Verify the actual child path and base against the agreed SHA before edits. Worktrees exclude uncommitted work. Do not assume the base is either the parent HEAD or `origin/main` (EcoGlobe's active development base is currently `codex/deploy-ecoglobe-backend`): inspect the live setup. If it differs, stop dependent edits and arrange a supported baseline handoff. Push only within existing user authorization.
3. If instructions or required source are uncommitted, provide an explicit scoped patch or instruction handoff with a digest. Do not commit, stash, reset, or discard work to manufacture a baseline.
4. Prepare the isolated worktree runtime with Node 22.20.0 before running workspace commands. Because `delegate_task` with `isolation: "worktree"` may not run project `runOnWorktreeCreate` hooks automatically, begin every implementation/verification worktree brief with this idempotent command:

   ```sh
   export NVM_DIR="$HOME/.nvm"; . "$NVM_DIR/nvm.sh" --no-use && nvm use >/dev/null && pnpm orca:prepare && pnpm orca:check
   ```

   Do not run `pnpm orca:check` before `pnpm orca:prepare` in a new worktree: `check` creates an empty runtime directory that causes a later `prepare` to refuse (`Runtime directory exists without a reservation`). To recover, remove only that empty directory under `~/.local/state/eco-globe-orca/`.
5. Keep mutable dependencies, outputs, caches, credentials, databases, and ports isolated. Do not copy `.env.local` credentials or private databases into worktrees, and do not introduce symlinks inside the repository (`scripts/orca-runtime.py`'s `audit_tree()` rejects symlinks other than the intentional `apps/admin/public -> ../web/public` link). Check disk space (`pnpm space:status`) before installs, builds, tests, or backend startup: stop owned heavy work below 2 GiB; start acceptance with at least 6 GB headroom. Use `pnpm space:auto` when cleanup is needed and no EcoGlobe dev server is running. Leave unrelated processes running.
6. The isolated runtime leaves SQL unconfigured and external providers disabled by default. When a task needs database-backed verification, provision the worktree's dedicated local SQL Server container explicitly (`pnpm orca:sql:provision`, `pnpm orca:sql:start`, `pnpm orca:sql:migrate`, `pnpm orca:sql:status`, `pnpm orca:sql:smoke`) and stop it cleanly (`pnpm orca:sql:stop`) after stopping the API. See [ORCA_DEVELOPMENT.md](ORCA_DEVELOPMENT.md) for runtime and SQL helper details.

## Dispatch and collect

Give every child a self-contained brief containing:

- Outcome, role, primary instruction path (`AGENTS.md` / `CLAUDE.md` and `docs/T3_WORKFLOW.md`), exact baseline SHA, and target repository.
- Editable paths and shared-file owner; identify excluded paths.
- Contract, acceptance criteria, covering checks, and known blockers.
- Worktree prepare command (above) when running workspace/runtime commands in a linked worktree.
- Runtime mode (`auto`, or `approval-required` for Council) and authorized external actions. Exclude deployments, Azure/Vercel/provider writes, pushes, and PRs unless already authorized.
- Required handoff: checkout path, base and final SHA (or uncommitted working-tree status when in `auto` mode), changed paths, digest of uncommitted/task-owned untracked changes, checks run, and unresolved findings.

A child receives only its task, not parent history. Have Claude frontend workers read `.claude/agents/frontend-dev.md` and backend reviewers read `.claude/agents/backend-review.md`. Briefs for the copywriter and the journey tester follow [Copy](#copy) and [Journey testing](#journey-testing). Tell workers not to spawn further agents unless explicitly assigned to do so.

Run independent work in parallel only when ownership and contracts permit it. Follow each returned `next`: completion notifications wake the coordinator; do not poll running tasks. Read terminal results after notification. Cancel replaced or unnecessary tasks with `task_cancel`. Every independent review or re-check uses a fresh `delegate_task`, not `t3_thread_send`.

## Copy

Gemini 4 Neon writes all new or changed user-facing text: Public, Seller, Buyer, and Admin web screens, mobile screens (headings, buttons, form labels, tooltips, and loading, empty, error, and permission-denied states), onboarding/marketing copy, and email/notification templates. Code comments, logs, docs, and test names are not copy, and fixing a typo does not need the copywriter.

1. The brief gives the screen, portal, or template, who reads it (Public visitor, Seller, Buyer, or Admin role per [PROJECT_OVERVIEW.md](PROJECT_OVERVIEW.md) and [DATABASE_DESIGN_PLAN.md](DATABASE_DESIGN_PLAN.md)) and what they are trying to do, the facts it may state with their source, length limits, and the current text. The current text of that surface sets the voice unless a separate voice guide is added.
2. The copywriter edits no files. It returns a copy deck: each string with its location (file and component, or template key), the state it covers, and the facts it relies on.
3. The file's writer applies the deck verbatim. If the words do not fit the layout or behavior, the writer asks the copywriter for a revision instead of rewording them.
4. Copy states only what the product does. Features, portals, roles, and permissions come from [FEATURE_SPECS.md](FEATURE_SPECS.md), [DATABASE_DESIGN_PLAN.md](DATABASE_DESIGN_PLAN.md), and the API contracts; pricing, fee, or commercial terms come only from user-approved sources. Marketing or commercial claims the user has not approved stay marked as draft. Reviewers flag any promise the product does not keep.
5. If Gemini 4 Neon is unavailable, report it and leave the copy pending. It stays pending unless the user changes the model requirement.

## Journey testing

GPT-6.2 Astra tests every UI change before the PR. When the writer reports a candidate commit with its own checks passing, the supervising thread launches the tester. The journey test comes on top of the Codex and Claude reciprocal review, not instead of it.

1. The brief gives the candidate SHA, the journeys to run (portal, role, starting point, goal), what changed in user terms, and phone (390px) and desktop widths. It does not include the diff, so the tester does not inherit the writer's assumptions.
2. The supervising thread launches the tester with `delegate_task` (`codex` / `gpt-6.2-astra`, `reasoningEffort: medium`, `serviceTier: default`, `runtimeMode: "auto"`) and `isolation: "worktree"`. The brief gives the writer's checkout path so the tester can guard against it. Note that in `auto` mode, Codex cannot write to primary `.git` metadata to switch branches; the supervising thread should ensure the tester's worktree is created from the candidate SHA (or have the tester verify `git rev-parse HEAD` matches the candidate SHA, or apply a clean diff if starting from a shared base). Before running any command, the tester confirms `git rev-parse --show-toplevel` is neither the writer's checkout nor the primary checkout and confirms it is testing the exact candidate revision. If either check fails, it stops and reports.
3. The tester prepares its own isolated EcoGlobe runtime in its worktree:

   ```sh
   export NVM_DIR="$HOME/.nvm"; . "$NVM_DIR/nvm.sh" --no-use && nvm use >/dev/null && pnpm orca:prepare && pnpm orca:check
   ```

   `pnpm orca:prepare` reserves dedicated loopback ports for `web`, `admin`, `mobile`, and `api` under `~/.local/state/eco-globe-orca/` (so the tester never collides with the user's or writer's services). Start only the services needed (`pnpm dev:api:orca`, `pnpm dev:web:orca`, `pnpm dev:admin:orca`). If a journey requires SQL-backed data or authentication, provision and start this worktree's isolated SQL Server container (`pnpm orca:sql:provision && pnpm orca:sql:start && pnpm orca:sql:migrate && pnpm orca:sql:smoke`) before starting the API, and pass `ECOGLOBE_WEB_BASE_URL` explicitly when invoking Playwright suites so they target the assigned web origin instead of port 4040.
4. The tester never runs services in the writer's checkout or the primary checkout, edits no tracked files, commits nothing, and keeps screenshots/logs inside its worktree (or a task-scoped temp folder). When finished, it stops every service it started (and runs `pnpm orca:sql:stop` if it started SQL). The supervising thread cleans up or archives the tester's worktree once findings are accounted for.
5. It judges the app by what a user sees, not by reading the code. It runs only against its own isolated loopback runtime: never shared Azure SQL, the Azure dev Container App (`ecoglobe-backend-dev`), Vercel (`eco-globe-dev-web.vercel.app`), live payments (Stripe), live e-signatures (DocuSign), live shipping (FedEx), or real email (Resend).
6. For UI-only public/static views that do not need SQL, the tester can run `pnpm dev:web:orca` (and `pnpm dev:api:orca` if needed) without provisioning Docker SQL, explicitly noting that SQL-backed flows were `NOT_RUN`.
7. It reports the exact revision/SHA tested and each finding with the portal/role, viewport width, steps to reproduce, expected and actual result, screenshot path, and severity, and lists the journeys that passed. Fixes go to the file's writer; each rerun on the new revision is a new `delegate_task` with the earlier findings.
8. Native mobile behavior (`apps/mobile`) needs a simulator or device through T3's device tools (`device_open`, `device_screenshot`); the tester explicitly states when mobile was not verified.

## Review and integrate

1. Run covering checks and fix known in-scope issues before review. Keep review inputs fixed while reviewers work.
2. Codex reviews Claude's final changes for authority, RBAC/tenant isolation, and API/contract compatibility. Claude reviews Codex's final changes for consumer compatibility, portal isolation, and UI states. Bind findings to exact SHAs or content digests, including task-owned untracked files.
3. Assess findings against the agreed outcome. Fix small findings directly within assigned ownership; coordinate larger changes with the writer. Record accepted, disputed, and deferred findings. Do not expand scope to satisfy nits.
4. The integration owner applies only accepted task-owned changes to the integration candidate, in dependency order. Use scoped patches or authorized commits. Never let multiple workers build or edit the same candidate concurrently.
5. Review the combined final revision for integration risks. Later edits invalidate affected checks and approvals; rerun only what the change affects, plus required project checks.

On top of that review, UI changes get a journey test before the PR, and new or changed user-facing words come from the copywriter.

## Merge

**Authorization:** Unlike Hoably (which has standing merge approval with auto-deploy), EcoGlobe currently requires **explicit user approval before merging, pushing, or deploying**, unless the user grants standing merge approval for a branch or PR.

A pull request is ready for merge (or ready to present to the user for merge) when all of the following are true of its latest head:

1. The cross-reviewer named above has approved that exact head, and every accepted finding is fixed. A change that only touches docs does not need a code reviewer.
2. Every CI check passes (`.github/workflows/orca.yml` and any added workflow checks). A skipped optional check is fine.
3. A UI change has had its GPT-6.2 Astra journey test, or the pull request explicitly states which journeys were not run and why.
4. New or changed user-facing copy came from the Gemini 4 Neon copywriter.
5. GitHub shows the pull request as mergeable, and it is not behind or dirty. Run `git fetch` and check again right before merging. If commits that landed on the base after the last green run touch the PR's files, update the branch and wait for green again.

Always ask the user before merging (even if standing merge approval is later granted) in these cases:

- the user has asked to hold it;
- it migrates, rewrites, or deletes shared Azure SQL data;
- it requires an Azure Container App rebuild/deploy or Vercel environment change (see [AZURE_BACKEND_DEPLOYMENT.md](AZURE_BACKEND_DEPLOYMENT.md));
- it is not this workflow's own pull request.

Production deployments, Azure SQL migrations, provider writes (Resend, Stripe, DocuSign, FedEx), releases, credential/Key Vault changes, and paid usage always require task-specific authorization.

## Verify the complete flow

Use focused tests during iteration. After any TypeScript fix, run the full workspace type-check (`pnpm type-check`) before making additional changes; do not chain multiple TypeScript fixes without verifying each passes. Run relevant lint (`pnpm lint`), build (`pnpm build`), runtime verification (`pnpm orca:verify`), authorization, and contract checks before acceptance. UI work needs the writer's own browser check plus a GPT-6.2 Astra journey test. Test behavior that can break; do not add tests that only mirror wiring or static copy.

The coordinator owns one integrated real-client pass after integration. Workers run focused checks; additional dev servers require explicit worktree port and runtime ownership. For browser work use T3's shared preview tools when browser verification is requested. For native work use T3 device tools and the device-bound command returned by `device_open`.

Never point a worktree at shared Azure SQL, the Azure dev Container App, or live external providers. Remember that SQL-unconfigured checks do not prove database-backed workflows; provision the worktree's local SQL Server container when database-backed behavior matters (noting the Apple Silicon amd64 emulation caveat in [ORCA_DEVELOPMENT.md](ORCA_DEVELOPMENT.md)). Do not reset existing databases.

Record source checks, synthetic tests, local browser/API/SQL journeys, native-device behavior, provider acceptance, and hosted Azure/Vercel verification separately under `docs/verification/`. Use `PASS`, `FAIL`, and `NOT_RUN`. Resource-aborted checks are incomplete, not passing acceptance. Acknowledgement probes establish connectivity only.

No task or skill grants authority beyond the user's request. Finish with the exact final source/digest, observed routing and requested runtime settings, review verdicts and journey test results tied to the final revision, copy still pending, checks actually run, blockers, and the next acceptance step.

## References and historical records

- This workflow aligns EcoGlobe with Hoably's `docs/T3_WORKFLOW.md` (December 2026) and upstream T3 Code guidance, adapted for EcoGlobe's Turborepo + Azure SQL + Azure Container Apps + Vercel + isolated `orca-runtime.py` / `orca-sql.py` stack.
- [T3_DEVELOPMENT.md](T3_DEVELOPMENT.md) is superseded by this document and kept as a redirect.
- [ORCA_DEVELOPMENT.md](ORCA_DEVELOPMENT.md) remains the detailed reference for the isolated worktree runtime and Docker SQL Server helpers (`scripts/orca-runtime.py`, `scripts/orca-sql.py`, `pnpm orca:*`). Orca itself is no longer used as the orchestrator; only the worktree-isolated runtime scripts retain their historical `orca-*` names.
- [TSTACK_SKILLS.md](TSTACK_SKILLS.md) documents the installed `t3dotgg/tstack` skills and EcoGlobe's Council configuration.
- [DISK_SPACE.md](DISK_SPACE.md) documents safe cache and build cleanup (`pnpm space:*`).
