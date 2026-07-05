# Provider: MAX

Goal: publish a post (text + media) to a **MAX channel** via a bot. Implemented as
`libraries/nestjs-libraries/src/integrations/social/max.provider.ts` (fork,
branch `pubmeboss`), modeled on `telegram.provider.ts`.

## Status

**Implemented**, not yet exercised end-to-end against a live MAX bot/channel.
The upload payload shape (see below) is a best-effort guess and needs live
verification before this is trusted for media posts.

## Connect flow

No OAuth — connecting a MAX channel is a **customFields paste flow**, same
pattern as Telegram/VK:

- **Bot token** (password field) — create a bot via `dev.max.ru`, add it as
  admin to the target channel.
- **Channel link or username** (text field).

On connect, the provider resolves the channel via `GET /chats/{chatLink}`
and stores the resulting `chat_id` as the integration's access token.

## API

- Base host: **`https://platform-api2.max.ru`** — note this is `api2`, not
  the `platform-api.max.ru` host referenced in older docs/SDKs.
- Auth: bot token in the HTTP **`Authorization` header** (no `Bearer`
  prefix, no query-parameter token).
- Channel resolution: `GET /chats/{chatLink}` (chat link with any leading
  `@` or `https://max.ru/` prefix stripped). Returns `chat_id`, `title`,
  `icon.url`.
- **`GET /chats` (list all chats) is deprecated as of June 2026.** Don't rely
  on it for discovery; resolve a specific channel by its link/username
  instead, or drive discovery off `bot_added` webhook events if a listing
  is ever needed again.

## Publishing

- `POST /messages?chat_id=<id>` with a JSON body `{ text, attachments? }`.
- Response message id read from `message.body.mid`.
- VK/MAX-style error envelopes (`{error}` or `{code}`) are surfaced as
  failures via `assertNoMaxError`.

## Media / attachments

- `POST /uploads?type=image|video` requests an upload slot and returns an
  upload `url` (and possibly a `token`).
- The actual file is uploaded to that `url` via a `multipart/form-data`
  POST with field name `data`.
- The attachment sent with the message is `{ type, payload }`, where
  `payload` is one of (in order the provider tries them): the upload
  response's `photos` field, `{ token }` (from either the upload-request or
  upload-send response), or `{ url }` as a last resort for images.
  **This fallback chain is unconfirmed against the live API** — it is
  isolated in a single method (`uploadAttachment`) specifically so it can be
  corrected without touching the rest of the provider once verified.

## Implementation notes

- File: `libraries/nestjs-libraries/src/integrations/social/max.provider.ts`.
- Registered in `integration.manager.ts` alongside the other providers.
- Composer: a copy of the Telegram composer component, 4000-char limit
  (`maxLength()` on the provider).
- Placeholder icon `max.png` added; no branded asset yet.

## Known gaps / follow-ups

- Live E2E: connect a real bot + channel, confirm text-only and media
  posts actually deliver (see `deploy/README.md` reachability check for
  `platform-api2.max.ru`).
- Confirm the upload payload shape against the live API and drop the
  fallback chain in `uploadAttachment` once known.
- RU legal-entity verification for bot publishing (since Aug 2025) is an
  operational prerequisite, tracked separately from the code — see
  `docs/PRD.md` §10.

## References

- MAX developer docs: https://dev.max.ru/docs-api
- Legal-entity requirement (Aug 2025): https://habr.com/ru/articles/951326/
