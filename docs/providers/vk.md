# Provider: VK

Goal: publish a post (text + media) to a **VK community** wall. Reworked as
`libraries/nestjs-libraries/src/integrations/social/vk.provider.ts` (fork,
branch `pubmeboss`).

## Status

**Implemented** — VK ID OAuth path removed entirely. Text-only publishing
follows the same well-worn shape as Telegram/MAX; the media/upload path
(error 27 risk, below) has **not** been exercised against a live community
end-to-end yet.

## Connect flow — customFields paste, not OAuth

**Original problem:** the modern VK ID OAuth flow (`id.vk.com/authorize`,
PKCE) issues `vk2.a.*` tokens intended for authentication only. Calling
`wall.post` with such a token fails with **error 1051** ("Method is not
available for this profile type") — the known Postiz bug
([gitroomhq/postiz-app#1408](https://github.com/gitroomhq/postiz-app/issues/1408)).

**Fix implemented:** VK ID OAuth was dropped and connecting a VK community
is now a **customFields paste flow** (same pattern later reused for MAX),
with two fields:

- **Community access token** (password field, min 20 chars) — from
  Community → *Manage* → *API usage* → *Access tokens* → *Create token*.
  Required scopes: `wall`, `photos`, `docs`, `stories`.
- **Community ID** (text field, digits only).

On connect, the provider validates the pair via `groups.getById` and stores
the community id/name/avatar; the token itself has no expiration.

## Publishing

- `wall.post`, API **v5.251**, with `owner_id = -<groupId>`,
  `from_group = 1`, `message`, and `attachments` (built from the media
  upload step below).
- `wall.createComment` follows the same shape for comment/follow-up posts.
- VK responses are checked for a top-level `{error}` envelope
  (`assertNoVkError`); any VK API error is turned into a hard failure with
  the VK error code/message in the message, rather than silently
  "succeeding".

## Media

- Photos: `photos.getWallUploadServer` → upload file to the returned
  `upload_url` → `photos.saveWallPhoto` → attach as `photo<ownerId>_<id>`.
- Video: `video.save` → upload → attach as `video<ownerId>_<id>`.
- Attachment owner ids are taken directly from each VK API response
  (`owner_id` from the upload/save calls), not assumed from the community
  id — this matters because VK sometimes attributes uploaded media to a
  different owner than the community itself.
- **Known risk, still untested:** `photos.getWallUploadServer` can return
  **error 27** ("Group authorization failed: method is unavailable with
  group auth") for a community-token-only setup, since some upload methods
  historically require a user token rather than a group token. The current
  implementation surfaces this as a clear failure (via `assertNoVkError`)
  rather than crashing silently, but no live community has yet been used to
  confirm whether error 27 actually occurs with the token scopes above.
  Treat media posting as unverified until an E2E run confirms it (see
  `deploy/README.md` reachability check for `api.vk.com`).

## Implementation notes

- File: `libraries/nestjs-libraries/src/integrations/social/vk.provider.ts`.
- Registered in `integration.manager.ts` alongside the other providers.
- `maxConcurrentJob = 2` (VK's moderate rate limits).
- `maxLength()` = 2048 chars.

## Known gaps / follow-ups

- Live E2E with a real community: confirm the media path end-to-end and
  specifically whether error 27 occurs with a community-service token.
- If error 27 does occur, document/implement whatever fallback VK requires
  (e.g. a user token specifically for the upload step) rather than
  widening the community token's assumed capabilities.

## References

- Postiz VK token bug: https://github.com/gitroomhq/postiz-app/issues/1408
- Implemented provider: `libraries/nestjs-libraries/src/integrations/social/vk.provider.ts`
