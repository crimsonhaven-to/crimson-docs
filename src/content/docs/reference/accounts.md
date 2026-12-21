---
title: Accounts & the login wall
description: The members-only login wall, the two sign-in methods, profile pictures, invites, notices, the security ledger, self-service account controls and the Discord invite bot.
---

Crimson Haven is **members-only by default**.

## The login wall

When `REQUIRE_LOGIN=true` (the default), every content endpoint requires a valid
session token. A small whitelist stays public: the auth endpoints, `/health`, the
Ko-fi webhook, the signed stream proxies and `/player`. An `<iframe>` or `<video>`
loads those without headers, so their HMAC signature protects them instead. Validated
tokens are cached briefly, so the wall adds no database hit on hot paths.

Set `REQUIRE_LOGIN=false` to open the whole API (e.g. a public, no-accounts demo).

## Two sign-in methods (they coexist)

An account carries an Ed25519 public key, an email + password hash, or both: a
mnemonic account can [link an email](#linking-an-email-to-a-mnemonic-account).

### Mnemonic (Ed25519)

No usernames, no passwords, no mail server. The account **is** a key derived from a
12-word BIP39 phrase that lives only on the user's device (like P-Stream). The server
stores the public key and verifies signatures over one-time challenges. The phrase
never reaches the backend, so a database leak exposes no credential.

> **There is no recovery on its own.** Lose the phrase, lose the account, unless the
> member linked an email. Tell your members to write it down, or to link one.

The client must derive keys exactly as the backend expects:

```text
mnemonic  : 12 BIP39 English words (128-bit entropy)
seed      : PBKDF2-HMAC-SHA512(mnemonic, "mnemonic"+passphrase, 2048, dklen=64)
privSeed  : seed[:32]
keypair   : Ed25519 from privSeed         (RFC 8032; == @noble/ed25519)
public_key: hex(publicKey)                (64 lowercase hex chars) → the account id
```

### Email + password

Supports verification and password reset, but needs [SMTP](/reference/backend-env/#smtp-verification--reset-email).
Passwords are hashed with PBKDF2-HMAC-SHA256 (600k iterations). Verification and reset
links are emailed as single-use, hashed tokens.

| Endpoint | Purpose |
| --- | --- |
| `POST /auth/email/register` | Create an invite-gated, unverified account and send the verification mail. |
| `POST /auth/email/login` | Email + password → session (`403` until verified). |
| `POST /auth/email/verify` | Consume a verification token; returns a session. |
| `POST /auth/email/resend` | Resend verification (always `200`, no account-exists oracle). |
| `POST /auth/email/forgot` / `POST /auth/email/reset` | Start / complete a password reset. |

### Linking an email to a mnemonic account

From **Account › Ways to sign in**, a mnemonic member adds an email and a new
password, signing the request with their 12 words (`POST /account/email`,
`5/hour`). Once they open the verification link, either method signs in, and the
mnemonic keeps working. Until then the address cannot sign in, and the member can
link a different one. An address another account uses is refused with `409`.

Linking also drops the password's copy of the member's
[message key](/self-hosting/messages/#end-to-end-encryption). The next unlock with
the 12 words adds it back, so whoever links an address cannot read messages with it.

## Profile pictures

Members upload one from **Account › Profile picture**. It shows beside their name in
the navigation and in Messages.

| Rule | Value |
| --- | --- |
| Upload size | 2 MB; the client crops and shrinks to 512 px first |
| Formats | JPEG, PNG, WebP (anything else is refused before decoding) |
| Dimensions | 2048 px a side, checked from the header before any pixel is decoded |
| Stored as | a 256 px square WebP, re-encoded, EXIF and GPS removed |
| Rate | 10 uploads an hour |
| Served at | `/avatars/{token}`, public, cached forever, a new random token on every upload |

The size checks run before decoding, so a small file that claims to be huge (a
decompression bomb) is refused without allocating its pixels.
`migrations/019_account_avatars.sql` adds `account_avatars`; it cascades away with
the account.

## Invites (registration is always gated)

Both account types need a valid invite to register. Both kinds of code go in the same
signup field.

| Kind | Source | Behaviour |
| --- | --- | --- |
| Shared | `SIGNUP_INVITE_CODE` (comma-separated for several) | Reusable. **Empty closes shared-code registration** (`403`). |
| Single-use | Admin dashboard or the [Discord bot](#the-discord-invite-bot) | Registers exactly one account, then expires. Works even when `SIGNUP_INVITE_CODE` is empty. |

## Admins

Existing accounts whose email is in `ADMIN_EMAILS` are promoted to admin on startup, so
the first admin is always an email account. Admins get the dashboard: user management,
invite minting, forced metadata re-sync, and health, source and proxy stats. After the
first seed, admins can promote and demote others from the dashboard.

### Notices

Under **Admin › Notices**, admins post a short notice (optional title, text up to
1000 characters, level *info*, *warning* or *critical*) shown at the top of every
member's home page for a chosen time: 5 minutes to a year, from presets or a custom
value. Admins can delete one early; members can dismiss one for themselves. Posting
and deleting are written to the security ledger. The table is
`migrations/018_notices.sql`.

## The Lumi grant

If [the chatbot](/self-hosting/lumi/) is on, talking to it is a **separate,
per-account permission** that starts denied for everybody, including admins. Admins
grant it one member at a time on **Admin › Users** (the bot icon beside the admin
toggle; granted accounts show a *Lumi* badge). No environment variable grants it in
bulk, because each grant spends money: every grant, revocation and budget change is
written to the security ledger below.

## The security ledger

The backend keeps an append-only security-event log, fed by the auth endpoints, the
rate limiter and the admin dashboard:

- **Failed and successful logins** (both sign-in methods), blocked signups and
  **invalid invite codes** (the usual sign of strangers probing).
- **Verification and password-reset activity**, including requests for emails that
  do not exist. Only admins read the full ledger, so recording these opens no
  account-existence oracle.
- **Every rate-limit trip**, the strongest brute-force signal there is.
- **Admin actions**: account deletions, admin grants and revocations, forced logouts,
  invite minting, bridge-key changes, and every [Lumi](/self-hosting/lumi/) grant,
  revocation, budget change or settings edit.

Admins read it under **Admin › Security**: 24-hour threat tiles, a per-day
activity chart, the top offending IPs, the most-targeted identities, and the
filterable raw ledger underneath (served by `/admin/security/stats` and
`/admin/security/events`).

Two things are deliberately **not** logged, to keep the signal readable:

- The site-wide login wall. Every crawler on the internet knocks on it, and the ledger
  would drown within days.
- The mnemonic login and register existence checks. They are ordinary steps of the
  client's sign-in flow, not attacks.

Writes are fire-and-forget, so a logging failure never breaks a login. Events store
the client IP and the *attempted* identity: an email, or only the first 12 characters
of a mnemonic public key. Never passwords, tokens or full keys. Rows are pruned after
`SECURITY_EVENTS_RETENTION_DAYS` (default 90), which also limits how much personal
data the ledger holds. The table is created automatically; there is nothing to migrate
or switch on.

Members see a **narrowed** view of the same ledger on their own account page
(below), filtered to their own `user_id` and to a whitelist of event types.

## Your account, in your own hands

Members see and act on their own sessions and ledger entries from
**Account › Security**. Nothing here needs configuration.

| Endpoint | What it gives the account holder |
| --- | --- |
| `GET /account/sessions` | Where you are signed in, newest first, with the current session flagged. |
| `DELETE /account/sessions/{id}` | Sign out one device. |
| `DELETE /account/sessions` | Sign out everywhere except here. |
| `GET /account/security-events` | Your own recent activity, from the whitelist below. |
| `GET /account/export` | Every row this account owns, as one JSON download. |
| `DELETE /account` | Delete it yourself, confirmed and audited. |
| `PUT` / `DELETE /account/avatar` | Set or remove your profile picture. |
| `POST /account/email` | Link an email and password to a mnemonic account. |
| `GET /account/keys` | Whether you have a message key, and what unlocks it (no key material). |
| `POST /account/keys/unlock` | The locked copies of your message key, for a password or signature. |
| `POST /account/keys`, `PUT /account/keys/wraps` | Create or replace the key, or change what unlocks it, with the same proof. |

`migrations/005_session_devices.sql` adds `user_agent`, `ip` and `last_seen_at` to
the `sessions` table, so "where you are signed in" can name a device. Sessions that
predate the migration show as an **unknown device** rather than being hidden.

### Four rules this surface is built on

**A session is never addressed by its token hash.** `token_hash` is the primary key
of the session table and it is the SHA-256 of a live bearer token, so publishing it
would hand an attacker the lookup key for every session. The public id is a *second*
one-way hash over it, derived inside the data layer rather than by a route handler,
so a handler cannot leak the real one by forwarding a row it did not inspect. It is
stable, so a client can revoke a session it listed a minute ago, and it cannot be
turned back into a `WHERE` clause: revocation matches in Python over the caller's own
rows.

**`last_seen_at` costs no extra round trip.** The login wall already avoids a
database hit per request with a short validity cache, and a naive "touch on every
request" would undo exactly that. The check itself does the stamping: one
`UPDATE ... WHERE token_hash = … AND expires_at > …` whose rowcount *is* the answer,
run only on a cache miss, exactly like the API-key path already did.

**The member's feed is a whitelist, not a filtered blacklist.** Every type below was
read and judged safe to show its owner; a type added to the ledger later stays
invisible until someone does the same for it. `admin_action` in particular never
appears, since it describes what an operator did and often to whom. The response
carries the whitelist and the retention window, so the client labels what it renders
instead of keeping a copy that drifts.

```text
login_success · login_failed · login_unverified · register_success
password_reset_requested · password_reset_success · password_reset_failed
email_verified · verify_failed · verify_resend_requested
session_revoked · account_delete_failed · account_deleted
owner_proof_failed · email_linked · encryption_key_created · encryption_unlocks_changed
```

`detail` and `identity` never travel with these rows: `detail` is an internal blob
that can carry operator context, and matching on `identity` would be worse than
useless. A failed login against an unknown address has **no** `user_id`, so showing
it to whoever owns that address would turn the endpoint into an account-enumeration
oracle for anyone who can register. The filter is on `user_id` alone.

**Deleting the account does not delete the trail.** `security_events.user_id`
deliberately carries no foreign key, so the ledger outlives the account it describes.
Favorites, progress, follows and sessions do cascade, which is also correct. Self
deletion is confirmed with a password or a signed challenge (the same
challenge-and-sign as login; an account with both may use either), rate limited at
`5/hour`, and writes its audit row *before* the delete.

:::caution[The rate limit has room for a typo]
Five per hour, not three. A limit so tight that two mistyped passwords lock the
account holder out of a deliberate action for an hour is a worse failure than the one
it prevents. The confirmation is the real gate.
:::

The export carries the account row (minus `password_hash` and `is_admin`),
preferences, watchlists, progress and follows. It is a copy of *your data*, not of
what the server knows about you as a principal.

## Crimson Wrapped

`GET /account/wrapped?year=&offset_minutes=` is a member's year of watching:
episodes and films, hours, distinct titles, active days, longest streak, busiest day,
top genres, first and last title of the year, and the split across the anime / show /
movie / manga / local surfaces. Members reach it from the account dropdown.

### Read the `approximate` flag before you believe a number

`watch_progress` looks like a history table and is not one. It is keyed
`(user_id, item_key)` and overwritten on a timer during playback, so `updated_at` is
the **last touch**, not when an episode was watched, and a rewatch overwrites rather
than appends.

So `migrations/006_watch_events.sql` adds an append-only `watch_events`, written from
the existing progress handler as a single `INSERT ... ON CONFLICT` inside the *same*
threadpool hop and connection as the progress upsert. A ping every 30 seconds writes
**one row per episode per day**, not 120 rows an hour.

Wrapped computes from `watch_events` for the span that table covers and from
`watch_progress` for the span before it, and sets `approximate: true` with
`events_since` whenever any part of the year came from the older, weaker source.

:::caution
The **first** Wrapped on your deployment carries `approximate: true`, because the
table starts on the day you deploy and most of that year predates it. Expect this for
the whole first year.
:::

### The counting rules

- **The viewer's own day.** `offset_minutes` is the caller's UTC offset, because
  "busiest day" and "longest streak" change meaning with where you are. The local day
  is derived from the event timestamp, not from the stored date, and the query window
  is padded a day either side, or a viewer east of UTC loses New Year's Eve.
- **Hours are the furthest point reached per title**, not a sum of daily figures. An
  episode watched across two days appears on both; summing would report a 24-minute
  episode as 40. Taking the maximum undercounts a rewatch and never overcounts, which
  is the right direction for a number shown to the person who did the watching.
- **Surfaces are counted separately, never summed into one headline.** Manga rows key
  per title, not per chapter, so a manga row is not comparable to an anime row.
- **Genres exclude local media and manga.** Local rows carry no AniList or TMDB id and
  so no genres, and AniList numbers manga in its own id space, so looking a manga id up
  in the anime catalogue would silently return a different title's genres.
- **Titles group per show, not per item**, so a long-running series appears once
  instead of once per episode.

`watch_events` rows are pruned at **three years** by the existing housekeeping sweep,
which lets Wrapped cover two full past years without the table growing forever. Years
before 2023 are not offered.

### Music

For members with [music](/self-hosting/music/) access, `GET /music/wrapped?year=&offset_minutes=`
adds a year of listening: minutes, songs played, distinct songs and artists, days with
music, the top five songs (as playable tracks) and the top five artists. The page shows
it below the watching half, and leaves it out for everyone else.

It reads `music_listens` (`migrations/011_music_listens.sql`), one row per song played.
Unlike watching there is no older source, so it is never approximate: listening before
this table existed is simply not counted.

| Rule | Why |
| --- | --- |
| A song counts after **30 seconds of real playing** | Spotify's rule; a skipped song is not a listen |
| Seconds are time spent playing, not how far the scrubber got | seeking to the end does not add a song's length |
| The device reports, with its own start time | songs played offline are sent when it is next online, up to 30 days later |
| The server caps seconds at the song's length plus 10% | an odd or old client cannot inflate a number |
| Songs rank by plays, artists by minutes | as Spotify's Wrapped ranks them; a song with two artists counts in full for both |

Reports wait in the device's `localStorage` until `POST /music/listens` accepts them, and
a retried report is the same row. `music_listens` is pruned at three years with
`watch_events`.

## The Discord invite bot

An optional, owner-only bot (`python -m discord_bot`) lets **one** whitelisted operator
mint single-use invites with a chat command.

1. Create a bot at the [Discord Developer Portal](https://discord.com/developers/applications),
   copy its **token**, and enable **Message Content Intent**.
2. Set `DISCORD_BOT_TOKEN` and `DISCORD_OWNER_ID` (your numeric Discord user id). Only
   that user may use it.
3. Run **exactly one** instance (a second login fights the first). In the bundled
   stacks it is the `discord-bot` service.

DM the bot (default prefix `!`):

| Command | Action |
| --- | --- |
| `!invite [n]` | Mint *n* one-time invites (1–20, default 1). |
| `!invites` | List outstanding tokens. |
| `!revoke <code>` | Delete an unused token. |
| `!ping` / `!help` | Liveness / usage. |

With `DISCORD_BOT_TOKEN` unset the process just logs *disabled* and idles.

## Account data

Favorites are per show; watch progress is per episode and flips to *completed* past
90%. Both live in their own PostgreSQL tables, untouched by mapping resyncs. Members
can export and import their lists from the Favorites menu, or download everything from
`GET /account/export`.

Two more tables belong to the member and cascade away with the account:
`anime_subscriptions` (the titles they [follow](/self-hosting/airing-calendar/)) and
`watch_events` (the append-only history [Wrapped](#crimson-wrapped) reads).
