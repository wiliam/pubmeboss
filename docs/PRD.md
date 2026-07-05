# PRD — pubmeboss

> Self-hosted cross-posting / multi-posting service for social networks, with first-class **VK** and **MAX** support. Reference product: [Publora](https://publora.com/). Built on [Postiz](https://github.com/gitroomhq/postiz-app) (AGPL-3.0).

## 1. Context & goal

pubmeboss lets a user **compose once and publish (or schedule) the same content to many channels at once**, manage multiple accounts, plan with a calendar, and keep each client's content in an isolated workspace. It mirrors the Publora workflow but adds the Russian networks **VK** and **MAX**, which no mainstream scheduler supports.

**Product profile:**
- **Core platforms (publish from day one):** Instagram, Threads, YouTube, Telegram.
- **Mirror platforms:** VK, MAX — content is duplicated into RU networks; no deep custom UX required.
- **Usage model:** agency-style — a small number of clients, each with an isolated workspace. **No billing**, no public self-signup.
- **Interfaces:** web dashboard with calendar **and** a public REST API + MCP server.

**Key architectural decision:** build on **Postiz** (open-source, AGPL-3.0, actively maintained — daily commits, releases every 1–2 weeks) rather than from scratch. Rationale in §6.

## 2. Goals & non-goals

**Goals (MVP):**
- Reliable publishing of one composition to multiple channels simultaneously (cross-post).
- Scheduling calendar with delayed publish and retries.
- Multi-account: several connected channels per platform.
- Isolated client workspaces.
- Working providers: Instagram, Threads, YouTube, Telegram, **VK (rework)**, **MAX (new)**.
- Public REST API + MCP server (publish from AI assistants).

**Non-goals (for now):**
- Billing, plans, public registration.
- AI editor / idea generator → phase 2.
- Reach/engagement analytics → phase 2.
- Bluesky, Mastodon — **explicitly excluded**.
- Odnoklassniki — possibly later.

## 3. Users & workspaces

- **Model:** Postiz `organizations` (multi-tenancy out of the box).
- **One workspace = one client.** Channels, posts, schedule and media are isolated per workspace.
- **Roles:** owner + members (Postiz base roles). Content approval flow before publishing — optional, phase 2.
- **Access:** invitation-based; public self-signup disabled in config.

## 4. Platform matrix (integration approach)

| Platform | In Postiz | Approach | Phase |
|---|---|---|---|
| Instagram | `instagram.provider.ts` (+ standalone) | Ready; own Meta App + App Review | MVP |
| Threads | `threads.provider.ts` | Ready; same Meta App | MVP |
| YouTube | `youtube.provider.ts` | Ready; own Google Cloud project + OAuth verification | MVP |
| Telegram | `telegram.provider.ts` | Ready; bot token | MVP |
| **VK** | `vk.provider.ts` (reworked) | **Implemented:** VK ID OAuth removed entirely; connect is a **customFields paste flow** — community access token (password field) + community ID (digits). Publishes via `wall.post`, `owner_id=-groupId`, `from_group=1`, API v5.251. VK `{error}` envelopes are surfaced as failures (`assertNoVkError`). Media/error-27 path still needs a live E2E run. | MVP |
| **MAX** | `max.provider.ts` (new) | **Implemented**, modeled on `telegram.provider.ts`. Connect is a **customFields paste flow** — bot token (password) + channel link (text), no OAuth. API base `platform-api2.max.ru`; publish via `POST /messages?chat_id=...`; media via `POST /uploads` → upload → attach. `GET /chats` list endpoint is deprecated (June 2026); channel resolution uses `GET /chats/{chatLink}`. Upload payload shape unconfirmed against the live API. | MVP |
| X/Twitter, LinkedIn, Facebook, TikTok | ready | Enable as needed | 1.5 (fast-follow) |
| Bluesky, Mastodon | ready | **Excluded** | — |

**Provider seam:** base class `libraries/nestjs-libraries/src/integrations/social.abstract.ts` + interface `.../social/social.integrations.interface.ts`. Each platform is one provider file (~35 exist in Postiz). Adding MAX = one file + registration; reworking VK = edits in one file + a token-entry flow.

## 5. Functional requirements

- **Composer:** text + media (photo / video / carousel / story / reel, within each platform's API limits), per-platform preview.
- **Cross-post:** pick N channels → publish/schedule one composition to all; per-channel text overrides.
- **Scheduling calendar:** visual calendar, drag-drop, delayed publish.
- **Queue & reliability:** current Postiz orchestrates scheduling/publishing through **Temporal** (a dedicated orchestrator app, with its own Postgres + Elasticsearch), not BullMQ — jobs fire at time T with retries and per-channel status (success / failed / partial). Self-host compose (`deploy/docker-compose.yaml`) includes the full Temporal stack.
- **Multi-account:** several channels per platform within a workspace.
- **Token storage:** encrypted; VK (community token + community ID) and MAX (bot token + channel link) are entered via a **customFields paste flow** — no OAuth for either. Telegram bot tokens use the same paste pattern. OAuth remains for Meta/Google.
- **Public API:** REST for creating/scheduling posts ("one request → all channels").
- **MCP server:** publish from AI assistants (Claude / Cursor).

## 6. Architecture & approach

**Build on Postiz; extend at the provider seam.**

**Rationale** (product core = volatile Western APIs):
- Instagram / Threads / YouTube (Meta Graph, Threads, YouTube Data API) are the most brittle and review-gated APIs. An actively-maintained upstream **absorbs that maintenance** — this is the main payoff, more valuable than "free new features".
- VK/MAX as mirrors are contained tasks (one provider file each) written on a well-worn seam.
- Multi-tenancy, calendar, queue, media, MCP and previews **already exist**.
- Work happens at the *edge* of Postiz (provider + config + optional frontend branding), not inside NestJS internals.

**Divergence discipline (critical):** stay a **thin layer over upstream**. Keep VK/MAX as isolated providers and minimize core edits so pulling upstream stays cheap and Western providers keep getting fixed for free. Prepare the VK change as an upstream-compatible patch where possible.

**Postiz stack (inherited):** NestJS (backend), Next.js / React / TS (frontend), Prisma, **Temporal** (orchestrator, replacing the older BullMQ-based queue), Redis, PostgreSQL.

**Deployment:** self-hosted Docker Compose (e.g. Dokploy / Coolify).

## 7. Key files (in the fork)

- `libraries/nestjs-libraries/src/integrations/social/max.provider.ts` — **create** (template: `telegram.provider.ts`).
- `libraries/nestjs-libraries/src/integrations/social/vk.provider.ts` — **rework** (community service token flow, media upload, errors 1051/27).
- MAX provider registration + platform icon/metadata (where Postiz assembles the provider list and renders `integrations/social/[provider]`).
- Config: disable public registration, set active platform list, Meta/Google app credentials, domains.
- (Optional) frontend branding in `apps/frontend`.

## 8. Phasing

| Phase | Content |
|---|---|
| **Prep** | Fork Postiz, docker-compose → self-host; own Meta App (IG/Threads) and Google project (YouTube) into App Review; RU legal-entity verification for the MAX bot. |
| **MVP (Phase 1)** | Publish to IG/Threads/YouTube/Telegram; rework VK; new MAX; calendar; workspaces; API + MCP. |
| **Phase 1.5** | Enable X/Twitter, LinkedIn, Facebook, TikTok (already in Postiz). |
| **Phase 2** | AI editor / idea generator; reach/engagement analytics; approval flow; Odnoklassniki. |

## 9. Non-functional requirements

- **Hosting location:** the server needs stable simultaneous access to **both** Meta/Google (Western) and VK/MAX (RU) APIs — verify network reachability of both from the chosen host; add a proxy for one side if needed.
- **Token security:** encryption at rest; rotation; per-workspace secret isolation.
- **Reliability:** publish retries, idempotency, visible per-channel status, failure alerts.
- **License:** AGPL-3.0 — when hosting for clients, the fork's source is offered to service users on request; keep the fork available.

## 10. Risks & open questions

- **App Review (IG/Threads/YT):** registering own Meta/Google apps and passing review takes days–weeks and **blocks MVP regardless of stack**. Start first.
- **MAX — RU legal-entity verification:** since Aug 2025, bot publishing requires a verified Russian legal entity. Operational blocker for MAX. *Open question: is a legal entity available?*
- **VK media:** the community token lacks some upload methods (error 27) — media flow via the community upload server; verify video separately.
- **AGPL for a client-facing service:** consciously accepted; revisit if commercialized.
- **Upstream drift:** any core edits raise `git pull` cost — keep changes on the seam.
- **Branding / domain** — TBD.

## 11. Verification (end-to-end)

1. Bring up the fork: `docker compose up -d`, run Prisma migrations, confirm frontend/backend/queue are healthy.
2. Create a test workspace (organization); confirm isolation from another workspace.
3. Connect one test channel each: IG/Threads/YT (OAuth), Telegram (bot token), **VK (community service token)**, **MAX (bot token to a test channel)**.
4. Composer → select several channels → **publish now**: confirm actual publish to each channel and correct per-channel status.
5. **Schedule** a post for a future time → confirm the Temporal workflow fires and the post appears; verify it shows on the calendar.
6. Test retry with a deliberately invalid token (failed status, retry).
7. Hit the public **API** endpoint and **MCP** (publish from an AI assistant) → the post goes to all selected channels.
8. Mirror check: one composition → VK + MAX simultaneously, with media.

## 12. Success metrics (MVP)

- 100% of selected channels receive the post on cross-post (or an explicit per-channel error).
- Delayed publish fires within ±1 min of schedule.
- VK and MAX publish text + media from the shared composer.
- Workspace isolation: a client never sees other clients' channels/posts.
- API and MCP publish identically to the UI.
