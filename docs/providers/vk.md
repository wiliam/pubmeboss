# Provider: VK

Goal: publish a post (text + media) to a **VK community** wall.

## Authentication — use a community *service* token (not VK ID OAuth)

**Pitfall:** the modern VK ID OAuth flow (`id.vk.com/authorize`, PKCE) issues `vk2.a.*` tokens intended for authentication only. Calling `wall.post` with such a token fails with **error 1051** ("Method is not available for this profile type"). This is the known Postiz bug ([gitroomhq/postiz-app#1408](https://github.com/gitroomhq/postiz-app/issues/1408)).

**Approach:** authenticate with a **community service token**:
- Community → *Manage* → *API usage* → *Access tokens* → *Create token*.
- Available scopes for community tokens: `manage`, `messages`, `photos`, `docs`, `wall`, `stories`.
- Token has **no expiration**.
- UX: user pastes the community token (like a bot token), we store it encrypted per channel.

## Publishing

- `wall.post` with `owner_id = -<community_id>`, `from_group = 1`, `message`, and `attachments`.

## Media

- Photos: upload via the community upload server, then attach.
- **Known limitation:** `photos.getWallUploadServer` may return **error 27** ("Group authorization failed: method is unavailable with group auth") with a community token — some upload steps can require a user token. Verify current behavior and, if needed, document a fallback for media.
- Verify video upload separately.

## References

- Postiz VK token bug: https://github.com/gitroomhq/postiz-app/issues/1408
- Existing provider to rework: `libraries/nestjs-libraries/src/integrations/social/vk.provider.ts`
