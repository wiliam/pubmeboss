# Deploying pubmeboss

This directory holds a self-host `docker-compose.yaml` for pubmeboss (the
Postiz fork with VK/MAX support). It mirrors the fork's own compose file —
see `../postiz-app` (branch `pubmeboss`) for the source of truth — with the
image pointed at this project's registry and registration locked down.

## 1. Get the image

**Option A — pull a prebuilt image** (once one has been published):

```bash
docker pull ghcr.io/wiliam/postiz-app:latest
```

**Option B — build it yourself** from the fork:

```bash
git clone -b pubmeboss https://github.com/wiliam/postiz-app.git
cd postiz-app
pnpm run docker-build   # runs var/docker/docker-build.sh, builds FROM Dockerfile.dev
```

`docker-build` produces a local image; tag/push it to your own registry and
update the `image:` line in `docker-compose.yaml` (or replace it with a
`build:` block pointing at the fork's `Dockerfile.dev`) if you're not using
the GHCR image.

## 2. Get the Temporal dynamic config

The compose file mounts `./dynamicconfig` into the `temporal` container.
Copy it from the fork before first run:

```bash
cp -r ../postiz-app/dynamicconfig ./dynamicconfig
```

## 3. Configure environment

Create a `.env` file next to `docker-compose.yaml` (docker compose reads it
automatically) with at least:

```bash
MAIN_URL=https://your-domain.example
FRONTEND_URL=https://your-domain.example
NEXT_PUBLIC_BACKEND_URL=https://your-domain.example/api
JWT_SECRET=<random unique string>
```

If/when Instagram/Threads/YouTube go live (post App Review), also set
`FACEBOOK_APP_ID`/`FACEBOOK_APP_SECRET`, `THREADS_APP_ID`/`THREADS_APP_SECRET`,
`YOUTUBE_CLIENT_ID`/`YOUTUBE_CLIENT_SECRET`. VK and MAX need **no** app
credentials in the environment — their tokens are entered per channel in the
UI (see `docs/providers/vk.md` and `docs/providers/max.md`).

`DISABLE_REGISTRATION` is already set to `'true'` in the compose file — see
"First user / invite flow" below before assuming this locks you out.

## 4. Bring it up

```bash
docker compose up -d
```

This starts Postiz plus its Postgres/Redis, and the full Temporal stack
(Temporal server, its own Postgres, Elasticsearch, admin-tools, and the
Temporal UI on port 8080) — current Postiz schedules jobs through Temporal,
not BullMQ.

Volumes `postiz-config` and `postiz-uploads` persist app config and uploaded
media across restarts/upgrades.

## 5. First user / invite flow

`DISABLE_REGISTRATION: 'true'` blocks public self-signup, but **the very
first account** created against a fresh database is exempt — Postiz always
lets the first user register to bootstrap an admin. Steps:

1. On first boot, go to the sign-up page and create that one bootstrap
   admin account. This is your only chance — every account after this is
   invite-only.
2. Every subsequent user must be invited: **Settings → Team → Invite**, from
   inside the app, by an existing member.

If you ever need a second "public" signup window, temporarily flip
`DISABLE_REGISTRATION` to `'false'`, restart, create the account, then flip
it back.

## 6. Network reachability

VK and MAX publish over plain HTTPS API calls (no OAuth callback needed on
your domain), but the host running this compose file must be able to reach,
outbound, at least:

- `api.vk.com` (VK `wall.post` / media upload)
- `platform-api2.max.ru` (MAX Bot API — note the `api2` host, not
  `platform-api.max.ru`)
- `graph.facebook.com` (Instagram/Threads, once enabled)

Before relying on VK/MAX in production, verify from the host itself:

```bash
curl -sS -o /dev/null -w '%{http_code}\n' https://api.vk.com/method/utils.getServerTime
curl -sS -o /dev/null -w '%{http_code}\n' https://platform-api2.max.ru
curl -sS -o /dev/null -w '%{http_code}\n' https://graph.facebook.com
```

Any non-response (timeout/refused) means the host is blocked from reaching
that API and needs a route/proxy for that side before you connect real
channels.

## Known caveats (as implemented)

- **VK media (error 27):** the community-token upload path
  (`photos.getWallUploadServer`) has a documented risk of failing with VK
  error 27 for some community/token configurations. Not yet exercised
  end-to-end against a live community — see `docs/providers/vk.md`.
- **MAX upload payload shape:** the exact shape MAX's upload server returns
  (`token` vs `url` vs `photos`) has not been confirmed against the live
  API; the provider is defensive about it but this is unverified — see
  `docs/providers/max.md`.
