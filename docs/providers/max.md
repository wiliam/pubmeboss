# Provider: MAX

Goal: publish a post (text + media) to a **MAX channel** via a bot. MAX is a Telegram-shaped messenger, so model this provider on `telegram.provider.ts`.

## API

- **MAX Bot API**, base host `platform-api.max.ru` (docs: https://dev.max.ru/docs-api).
- Token is sent in the HTTP **`Authorization` header** (query-parameter tokens are not supported).
- Rate limit: **30 requests/second**.
- Official JS SDK: `@maxhub/max-bot-api`. Community libs exist for Python (`maxapi`, `maxgram`, `aiomax`) and Go.

## Publishing

- `POST /messages` to a chat/channel id.
- Messages may include **attachments** (images, video files).

## Bot creation & the legal-entity gate

- Create a bot and obtain its token via the MAX developer flow (`dev.max.ru`); paste the token per channel (like Telegram).
- **Operational blocker:** since **August 2025**, publishing a bot (making it usable publicly) requires a **verified Russian legal entity** on `dev.max.ru`. Confirm this is available before committing MAX to a release.

## Implementation notes

- New file: `libraries/nestjs-libraries/src/integrations/social/max.provider.ts`.
- Template: `libraries/nestjs-libraries/src/integrations/social/telegram.provider.ts`.
- Register the provider and add platform icon/metadata alongside the other social integrations.

## References

- MAX developer docs: https://dev.max.ru/docs-api
- JS SDK: `@maxhub/max-bot-api`
- Legal-entity requirement (Aug 2025): https://habr.com/ru/articles/951326/
