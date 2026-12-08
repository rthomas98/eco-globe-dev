# tstack agent skills

The project includes all nine skills from [t3dotgg/tstack](https://github.com/t3dotgg/tstack) at upstream commit `1085050f3baed1ac724caa4a8166145fb2ac88af` (November 4, 2026), aligned with Hoably's workflow setup.

The same upstream files are installed in `.agents/skills/` for Codex and `.claude/skills/` for Claude Code (as regular files, not symlinks, so `scripts/orca-runtime.py`'s `audit_tree()` symlink guard continues to pass). The upstream MIT license is in [third-party/tstack-LICENSE](./third-party/tstack-LICENSE). Keep both copies identical when updating them.

| Skill | Purpose |
| --- | --- |
| `full-send` | Take an authorized change through review and a merged PR. |
| `full-stop` | Prepare a PR for the user to merge. |
| `council` | Request reviews from three model providers. |
| `sol-loop` | Review a change with GPT Sol. |
| `file-pr` | Open a concise PR. |
| `takeover` | Continue an existing PR, branch, or agent thread. |
| `babysit-pr` | Follow a PR through CI and review. |
| `modernize` | Reassess and update an older PR. |
| `leaving-pr-comments` | Format agent-authored GitHub comments. |

These skills require an authenticated `gh` CLI for GitHub workflows. `babysit-pr` also requires Python 3 for `scripts/pr-wait`. The `council` and `sol-loop` workflows need the model providers named in their skill files; they report when a provider is unavailable. EcoGlobe's ownership, isolation, merge authorization, and Azure/Vercel production guardrails remain in `AGENTS.md`, `CLAUDE.md`, and [T3_WORKFLOW.md](./T3_WORKFLOW.md). Because EcoGlobe does not currently have standing auto-merge approval, use `full-stop` by default and invoke `full-send` (or merge via `babysit-pr`) only with explicit user approval.

## Council configuration

Council reviews use one strong model from each of three distinct providers at high reasoning effort, with `runtimeMode: "approval-required"`, strictly read-only, and bound to the same exact revision or content digest. Resolve exact provider IDs, model IDs, and supported reasoning options from live `orchestrator_capabilities` once per thread (refreshing after an error or provider change). Do not count multiple models from the same provider as different providers, and report an unavailable member rather than silently substituting.

| Provider | Target instance | Model preference | Reasoning / options |
| --- | --- | --- | --- |
| OpenAI (Codex) | `codex` | `gpt-6.2-sol` | `reasoningEffort: high`, `serviceTier: default` |
| Anthropic (Claude) | `claudeAgent` | `claude-fable-5-2` | `effort: high`, `fastMode: false` |
| Google (Gemini) | `antigravity` (or a dedicated EcoGlobe GCP/Vertex AI instance if configured) | `gemini-4-neon` (or `gemini-4-carbon` / Gemini Pro if requested) | `thought_level: high` |

**Billing isolation:** Do **not** use `antigravity_hoably_enterprise` ("Gemini Pro — Hoably Council") for EcoGlobe unless the user explicitly authorizes cross-project spend; that Vertex AI instance is billed to Hoably's dedicated GCP project (`formal-office-514114-b4`) with Hoably's own budget cap.

Inside a T3 coordinator, use the injected **`t3-code`** server (`orchestrator_capabilities` and `delegate_task`). The outside-client `t3` connection cannot delegate as this thread (`thread_credential_required`).

## Verification status

- **Catalog check (December 8, 2026):** Live `orchestrator_capabilities` confirmed `codex` (`gpt-6.2-sol`), `claudeAgent` (`claude-fable-5-2`), and `antigravity` (`gemini-4-neon`, `gemini-4-carbon`, `gemini-4-hydrogen`) are enabled and support cross-provider child tasks.
- **Council smoke test:** `NOT_RUN` on EcoGlobe. Before relying on Council for an EcoGlobe review, verify all three selected targets with acknowledgement-only delegates (`runtimeMode: "approval-required"`, no edits, no tool calls) once the user authorizes the test and confirms the preferred Gemini instance/model.
