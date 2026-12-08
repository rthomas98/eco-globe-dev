# Admin permanent listing delete — 2026-12-08

Status: released to development (`eco-globe-dev-web.vercel.app`, `eco-globe-dev-admin.vercel.app`, and `ecoglobe-backend-dev`).

Admins can now permanently delete unused/mistaken listings (in any status, including both open/published and closed entries) from the Admin Listings table (`/admin/listings`), the listing detail card (`/admin/listings/LS-<id>`), and the listing edit page (`/admin/listings/LS-<id>/edit`). Existing `Close` / `Reopen` behavior is preserved for listings with business history, and sellers remain unable to permanently delete listings.

## What changed

- **Backend (`packages/backend/src/listing-routes.ts`, `staff-alerts.ts`, `listing-routes.test.ts`):**
  - Added admin-only permanent listing deletion at `DELETE /api/listings/:id/permanent` (also supported via `DELETE /api/listings/:id?permanent=true` while `DELETE /api/listings/:id` continues to close the listing).
  - Requires authentication (`401`) and `auth.isAdmin` (`403` before any listing lookup or mutation).
  - Inside a transaction with `WITH (XLOCK, HOLDLOCK)` on the listing row, checks all 15 linked/transactional tables (`Orders`, `CheckoutAttempts`, `Quotes`, `Contracts`, `SampleRequests`, `SampleShippingQuotes`, `SampleShippingCredits`, `SampleShippingReferrals`, `LabRequests`, `PilotRequests`, `ListingSdsRequests`, `MarketPortfolioListings`, `DemoOrders`, `DemoPresentations`, `DemoPlaylistSources`) and returns `409 Conflict` naming the linked record types if any exist.
  - When clear of blocking references, deletes listing-owned/ephemeral rows (`ListingDocuments`, `ListingFavorites`, `ListingInterestEvents`, `SampleListingPolicies`), writes an `AuditLogs` entry (using existing seeded lookup codes — zero schema migration required), deletes `dbo.Listings`, and translates SQL error `547` on the final delete to `409 Conflict`.
- **Frontend (`apps/web/src/lib/listings-api.ts`, `admin-listings.ts`, `admin-listings.test.ts`, `delete-listing-dialog.tsx`, `admin-listings-table.tsx`, `live-record-card.tsx`, `listing-edit-page.tsx`, `listing-edit-form.tsx`):**
  - Calls `DELETE /api/listings/${id}/permanent` (so an older backend revision rejects with `405` rather than silently closing) and validates `{ ok: true, deleted: { id } }` before reporting success.
  - Added `Delete` row action on `/admin/listings` (distinct red styling alongside amber `Close` and green `Reopen`), immediately removing deleted rows and updating counts/pagination/exports.
  - Added `Delete listing` button on `/admin/listings/LS-<id>` and in the top action bar of `/admin/listings/LS-<id>/edit` (disabled while saves or document mutations/status sync are in flight), redirecting back to `/admin/listings?deleted=LS-<id>` with a dismissible notice that clears only the `deleted` query param.
  - Shared confirmation dialog (`DeleteListingDialog`) explains irreversible deletion and surfaces `409` linked-record messages inline.
  - Seller portal pages remain unchanged with no permanent-delete control.

## Process & routing

- **Backend worker:** `codex` / `gpt-6.2-sol` (`reasoningEffort: medium`, `serviceTier: default`, `runtimeMode: auto`, worktree)
- **Frontend worker:** `claudeAgent` / `claude-fable-5-2` (`effort: medium`, `fastMode: false`, `runtimeMode: auto`, worktree)
- **Copywriter:** `gemini-4-neon` (applied verbatim)
- **Reciprocal reviews:**
  - Claude (`claude-fable-5-2`, medium) approved backend with 3 hardening notes (`dbo.DemoOrders`, `XLOCK, HOLDLOCK`, scoped 547 catch) — all applied.
  - Codex (`gpt-6.2-sol`, medium) flagged 3 frontend hardening items in R1 (response validation, edit-page concurrent write guard, query-param preservation) and 1 mixed-version safety item in R2 (dedicated `/permanent` sub-route) — all applied.
- **Journey tester:** `codex` / `gpt-6.2-astra` (`reasoningEffort: medium`, `serviceTier: default`, `runtimeMode: auto`, worktree) — **PASS** across all 5 browser journeys (`1280×800`, `1100×800`, `390×844` phone).
- **Commits on `codex/deploy-ecoglobe-backend`:** `c3860ed`, `485ee3c`.

## Checks on final code revision (`485ee3c`)

| Category | Check | Result |
| --- | --- | --- |
| Source / Types | `pnpm type-check` (6/6 packages) | PASS |
| Source / Lint | `@eco-globe/web` lint (0 errors, 38 pre-existing warnings) & `@eco-globe/admin` lint | PASS |
| Unit / Synthetic | Backend tests (`pnpm --filter @eco-globe/backend test`) | PASS (222/222) |
| Unit / Synthetic | Web lib tests (`src/lib/*.test.ts` via tsx loader) | PASS (405/405) |
| Build | `@eco-globe/backend`, `@eco-globe/web`, `@eco-globe/admin` production builds | PASS |
| Browser (synthetic API) | GPT-6.2 Astra journeys (`1280×800`, `1100×800`, `390×844`) on `c3860ed` | PASS (5/5) |
| Local SQL container | `orca:sql` smoke | NOT_RUN (local Docker Desktop stopped) |
| Native mobile | `apps/mobile` | NOT_RUN (web/admin change only) |
| Live dev API / Proxy | `ecoglobe-backend-dev--admindel-485ee3c` health + SQL connected + anonymous `DELETE /api/listings/999999/permanent` returning `401` directly and through web & admin Vercel proxies | PASS |
| Live dev authenticated SQL delete | Authenticated admin create + permanent delete against Azure SQL | NOT_RUN (no stored plaintext demo admin password locally; verified via unit/synthetic SQL + live route activation) |

## Dev release receipts

- **Backend API:** ACR run `ca1k`, image `acrecoglobe7c180adf.azurecr.io/ecoglobe-backend:admin-delete-485ee3c` (`sha256:c48a2b9ac7a89f2405bb99761088a474bc2527a61a7073ece304f36ceb6723ac`), Container App revision `ecoglobe-backend-dev--admindel-485ee3c` Healthy / 100% traffic. Rollback revision `ecoglobe-backend-dev--adminlist-9ecba6e` retained.
- **Web app:** `https://eco-globe-dev-doxoryt3u-rob-thomas-projects.vercel.app` -> aliased to `https://eco-globe-dev-web.vercel.app` (HTTP 200 on `/api/backend/health`, `/admin/listings`, `/admin/listings/LS-124`, `/admin/listings/LS-124/edit`).
- **Admin app:** `https://eco-globe-dev-admin-7tygv30r4-rob-thomas-projects.vercel.app` -> aliased to `https://eco-globe-dev-admin.vercel.app` (HTTP 200 on `/api/backend/health`, `/admin/listings`, `/admin/listings/LS-124`, `/admin/listings/LS-124/edit`).
