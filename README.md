# pubmeboss

Self-hosted **cross-posting / multi-posting** for social networks — compose once, publish (or schedule) the same content to many channels at once, with a scheduling calendar and isolated client workspaces.

Built on top of [Postiz](https://github.com/gitroomhq/postiz-app) (AGPL-3.0), extended with first-class support for **VK** and **MAX** — Russian networks that no mainstream scheduler covers.

> Status: **planning / early MVP**. See [docs/PRD.md](docs/PRD.md) for the full product spec.

## Why

Mainstream schedulers (Buffer, Publer, Publora, Postiz) cover Western platforms well but ignore VK and the new MAX messenger. pubmeboss keeps the polished Western workflow (Instagram, Threads, YouTube, Telegram, …) and adds VK/MAX as publish targets, so one piece of content can be mirrored across all of them.

## Platforms (planned MVP)

| Platform | Status |
|---|---|
| Instagram, Threads, YouTube, Telegram | Core — publish from day one |
| VK | Mirror target — fix/rework the provider (community service token) |
| MAX | Mirror target — new provider (MAX Bot API) |
| X/Twitter, LinkedIn, Facebook, TikTok | Fast-follow (already in Postiz) |

## Features (MVP)

- Cross-post one composition to many channels, with per-channel text overrides
- Scheduling calendar with a job queue, retries, and per-channel status
- Multiple accounts per platform
- Isolated client workspaces
- Public REST API + MCP server (publish from AI assistants)

Analytics and AI assistance (editor / idea generation) are planned for a later phase.

## Architecture

pubmeboss is a light fork of Postiz. New platforms are added as self-contained provider modules on Postiz's provider interface; the rest of the stack (calendar, queue, media, workspaces, MCP) is reused. See [docs/PRD.md](docs/PRD.md) and [docs/providers/](docs/providers/).

## Deployment

Self-hosted via Docker Compose (e.g. Dokploy / Coolify).

## License

AGPL-3.0 — see [LICENSE](LICENSE). Because pubmeboss derives from Postiz (AGPL-3.0), the same license applies.
