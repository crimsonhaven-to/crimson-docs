---
title: The music library
description: How Crimson Haven keeps your playlists for good. Import from Spotify (or a public link, or a CSV), download to a share you own, and play in the background like any music app.
---

Music is the one surface that keeps a copy. Each member imports their Spotify
playlists; the backend downloads every song onto a network share **you** own,
tags it with Spotify's metadata and cover, and plays it back in the PWA, in the
background, on the lock screen and over a car's Bluetooth. When Spotify drops a
song from a playlist, your copy stays. That is the reason it exists.

:::note[Off until you set it up, and granted per member]
Music needs a share (`MUSIC_ROOT`) and a **music provider** in the image. Without
the share the surface is dark. Without the provider, playlists import and sync
but nothing downloads. Like Lumi, every member needs an individual grant on
**Admin › Users**, because each one costs you disk and bandwidth.
:::

## How it fits together

| Part | Runs | Does |
| --- | --- | --- |
| `music_engine` | every api replica | the `/music` API, imports, signed playback links |
| `music-worker` | one service | matches, downloads and tags songs; resyncs playlists every six hours |
| music provider | inside the worker | where the audio comes from; an operator overlay, see below |
| the share | your NAS | the library itself, laid out for people rather than for this app |
| the player | the member's browser | one persistent `<audio>` element plus the Media Session API |

A song is stored once however many playlists (or members) hold it, and
**Admin › Music** lists the whole library that way: every song, whose playlists
hold it, its size, whether the CDN has a copy, and what is still waiting. The
track table doubles as the download queue:

| State | Meaning |
| --- | --- |
| `pending` | waiting for the worker |
| `working` | being matched or downloaded |
| `ready` | on the share, playable |
| `review` | the matcher was not sure; the member picks the recording in the app |
| `unmatched` | nothing looked like it; the member can search or paste a link |
| `failed` | the download broke; retryable from the app |

## Getting playlists in

| Way in | Reads | Syncs | Needs |
| --- | --- | --- | --- |
| Spotify Web API | private playlists, Liked Songs, every song, album and ISRC | yes | the member's own Spotify app (Premium) |
| Public link | public playlists, first 100 songs, no album | yes | the music provider |
| YouTube link | public YouTube playlists and generated mixes, songs download from the video itself | yes for a real playlist, no for a generated mix | the music provider |
| CSV | whatever the export holds | no | an [Exportify](https://exportify.app) file |
| Your own playlist | songs the member adds by search or a YouTube link | no | the music provider |

A playlist of your own lives only in Crimson Haven. Its songs have no Spotify
metadata behind them, so they are tagged with the source's own track, artist
and cover where it has them, and with the search result's title and channel
where it does not. A result already in the library (say, matched for a Spotify
import) is reused, not downloaded again.

Any playlist can be **copied into one of your own** (Copy to edit on the playlist
page). The copy holds the same songs in the same order, songs Spotify dropped
included, and never syncs, so it can be edited freely while the original keeps
following Spotify. Songs are shared, so nothing downloads twice.

### YouTube playlists

A YouTube playlist link can come in two ways:

- **As its own playlist** from the Music page: imported as a real playlist
  (source `youtube`) with its own page, cover, tracks and sync toggle.
- **Into a playlist of your own**: appends the YouTube playlist's songs to an
  existing local playlist and skips any that are already there.

Every song downloads from the exact video in the link, with no matching step.

Normal playlists take every entry. Playlists YouTube generates itself (auto
mixes and radios, where the `list` id starts with `RD` or the link has
`start_radio=1`) ask how many songs to take: 1 to 50, defaulting to 25 and
never more than 50. Generated playlists are not kept in sync because YouTube
regenerates them on every read; a forced sync of one is capped at 50 songs.

Songs from any playlist can also be **added to one of your own**: the folder icon
on a song adds that song, **Add to playlist** at the top adds every song the
search and genre filter leave. Songs already there are skipped, and songs added
this way stay when the original playlist drops them.

### Covers

Any playlist can take a **custom cover**: tap the cover on its page. The browser
shrinks the picture to a 640 px JPEG before upload, the backend checks its bytes
are a JPEG, PNG or WebP (2 MB at most) and keeps it in the database. It wins over
the cover an import brought, a sync never replaces it, and removing it brings the
original back. A copy of the playlist keeps it.

### Each member brings their own Spotify app

There is **no server-wide Spotify setting**. Spotify caps an app in development
mode to a handful of users who each have to be added by hand, and only lets
Premium accounts use its developer API at all. So each member creates a small
app (or is added to someone else's) and connects it from the Music page:

1. Create an app in the [Spotify developer dashboard](https://developer.spotify.com/dashboard),
   ticking **Web API**.
2. Add the Redirect URI the Music page shows: `https://<your client>/music/connect`.
3. Paste the app's Client ID. There is no secret: the flow is Authorization Code
   with PKCE. The browser keeps the verifier; the backend gets the code once and
   keeps the refresh token.

The connection is read only (`playlist-read-private`, `playlist-read-collaborative`,
`user-library-read`). Playlists Spotify generates itself (Discover Weekly, Daily
Mix) are closed to apps registered after November 2024 and cannot be imported.

### Genres and search

A playlist and **All titles** have a search box and a row of genre chips above
the songs. The search matches title, artist, album and genre, and every word has
to appear somewhere, so `daft house` finds Daft Punk's house tracks. Play,
Shuffle and Queue then act on what the filter leaves. The filter lives in the
URL, so stepping back to the list keeps it, and it works offline on a downloaded
playlist.

Spotify keeps genres on artists, not songs, so a song shows the genres of all
its artists.

| Source | When |
| --- | --- |
| Spotify artist ids on each song | import and sync of a Spotify playlist |
| The `Genres` column of an Exportify CSV | CSV import |
| The first artist found by **exact** name on Spotify | the music worker, once per song, for songs added by search and CSVs |

The worker looks each artist up once and keeps the answer for every member, at
three Spotify requests per poll tick: since February 2026 a development-mode app
gets one request per artist. It uses the most recently connected member's Spotify
link, so without any link only CSV genres show up. Songs downloaded once genres
are known carry the first three in the file's `genre` tag; files already on the
share are not rewritten.

After upgrading, every Spotify playlist is read once more on the worker's next
sync check to collect artist ids for songs imported before genres existed. A
library of a few hundred artists has its genres within the hour.

## The share

Mount it on **api** (which serves the files) and **music-worker** (which writes
them) at the same path, and point `MUSIC_ROOT` at it. For a Windows or Samba
share in Swarm:

```yaml
volumes:
  crimson_music:
    driver: local
    driver_opts:
      type: cifs
      device: "//nas.example.lan/crimsonmusic"
      o: "username=${NAS_USER},password=${NAS_PASSWORD},vers=3.0,uid=10001,gid=10001,file_mode=0664,dir_mode=0775"
```

`uid`/`gid` 10001 is the image's user. The library ends up like this:

```
Artist/Album/01 - Title.m4a            AAC, tagged, cover embedded
Artist/Album/cover.jpg
Artist/Singles/Title.m4a               no album known: each keeps its own Title.jpg
Playlists/<member>/<name> [<id>].m3u8  relative paths, so any player can open them
.incoming/                             work files, moved into place when done
```

The id in a playlist file's name keeps two playlists of the same name apart.
Deleting or renaming a playlist removes its old file, and the music-worker
rewrites every playlist file when it starts.

Nothing is re-encoded when the source is already AAC. Names are cleaned to what
Windows accepts. Point Jellyfin or Navidrome at the same share if you like.

## An off-site copy on R2 (optional)

Set `MUSIC_CDN_URL` and `MUSIC_CDN_SECRET` and the music-worker copies every
song and cover to a Cloudflare R2 bucket, under the same paths as on the share.
Players then stream copied songs from your own domain instead of through the
api. A small Worker sits in front of the bucket, because R2's own pre-signed
URLs cannot be used on a custom domain: it checks the link's signature and
serves the file with Range support. Setup is in `deploy/music-cdn/README.md` in
the backend repository.

| Situation | What happens |
| --- | --- |
| first switched on | the existing library is copied, a few songs every ten seconds |
| a song is downloaded again | the new file is copied too |
| the CDN is down | copying pauses; songs not copied yet still play from the api |
| the share is lost | copied songs keep playing; `rclone copy` restores the share from the bucket |
| switched off | everything plays from the api again; the bucket stays |

## The music provider

The public backend never names a source. The provider is a module an operator
build bakes in, the same way as the [backend sources overlay](/self-hosting/sources/),
with its own variable:

| CI/CD variable | Value | Effect |
| --- | --- | --- |
| `MUSIC_REPO` | `your-group/your-music-provider` | Clones it at build time into `music_engine/`, installs its `requirements.txt` and adds Deno. **Unset ⇒ imports work, downloads wait.** |

The provider project must allow crimson-backend under **Settings › CI/CD › Job
token permissions**, exactly like `SOURCES_REPO`. It declares a module-level
`MUSIC_PROVIDER` with five methods: `match`, `search`, `fetch`,
`public_playlist` and `youtube_playlist` (see `music_engine/provider.py`). The
public backend has no provider.

## Playback

The player is a pair of `<audio>` elements that live for the whole session,
outside the page components, so music keeps going across navigation and with the
screen off. Only one plays the current song; the second exists for crossfade. The Media Session API hands Android the title, artist, cover and the play,
pause, skip and seek buttons, which is what the lock screen, the notification
shade and a car's Bluetooth display. The queue is saved per device, so the app
resumes where it stopped. Songs already on the device play from there, see
below.

| Feature | What it does | Where |
| --- | --- | --- |
| Crossfade | the last seconds of a song blend into the start of the next, off by default | **Preferences › Crossfade**: on or off, 3 to 8 seconds, per device |
| Discord presence | "Listening to" with title, artist, cover and a progress bar while a song plays; a paused song hands the card back to the page | **Preferences › Discord Presence**, with the local bridge |
| Wrapped | songs played for 30 seconds or more are counted for the year | [Crimson Wrapped](/reference/accounts/#music) |

Crossfade does not apply at the end of the queue or to a song on repeat, and any
control touched mid-fade (pause, seek, skip) ends the fade at once. iPhones and
iPads do not let a page change an element's volume, so there songs switch without
a blend and Preferences says so.

The queue icon on a song's row, and **Queue** at the top of a playlist or All
titles, add songs to the queue: they play after the current song and after
anything queued before them, ahead of what would have come next. They keep that
place when shuffle is switched, and Up next marks them **Queued**. With nothing
playing, queueing simply starts them.

Now Playing lists what comes next beside the player on a wide screen, in a panel
with its own scrollbar. On a phone it shows the next three songs, and **Show the
whole queue** opens the rest in a scrolling box, so a long playlist no longer
makes the page endless. Either way it renders at most 100 rows and counts the rest.

### Sharing a song

The share icon beside a song's title on Now Playing sends a link to it, through
the phone's share sheet where there is one and the clipboard everywhere else.
The send icon next to it puts the song in a crimsonhaven chat instead, as a card
(see [Messages between members](/self-hosting/messages/)).

| Who | Needs |
| --- | --- |
| The member sharing | music, and the song in one of their own playlists |
| The friend opening it | **only a session**: no music grant, no Spotify, no library of their own |

The link is `<FRONTEND_BASE_URL>/music/song/<token>`, built by the backend so the
desktop app hands out a website link too. The token is the track id plus an HMAC
signature, so it cannot be guessed or pointed at another song, and it **does not
expire**: it opens the song for as long as the song is in the library. A friend who
is signed out sees the login wall first and lands on the song after signing in.
They play exactly that one song; nothing else from the sharer's library is visible.

| Route | Purpose |
| --- | --- |
| `POST /music/tracks/{id}/share` | Mint a link for a song in your own playlists. `404` otherwise. |
| `GET /music/shared/{token}` | The song with its signed playback links, for any signed-in account. `404` once it is gone. |

### Lumi DJ

A member who has both music and [Lumi](/self-hosting/lumi/#lumi-dj) sees a **Lumi
DJ** card on the Music page. She picks a theme from the member's library, plays a
few songs for it, then moves on to the next. Playing anything else ends the session.

Audio and covers are served from `/music_stream`, `/music_art` and, for custom
playlist covers, `/music_playlist_art`. All three are
outside the login wall, because an `<audio>` element cannot send a bearer token,
and each link is **HMAC signed and expires after a week**. Revoking someone's
grant therefore stops their old links within a week at most.

## On the device: preloading and offline

Both are per device and live in the browser's Cache Storage, keyed by track id
(a signed link changes every day, so it cannot be the key). The player plays a
song from the device when it is there and streams it only when it is not.

| Feature | What it does | Where |
| --- | --- | --- |
| Preload | keeps the next songs of the queue on the device, so a dead spot between songs does not stop playback | **Music › On this device**: Off, 3 (default), 5 or 10 songs |
| Download | keeps a whole playlist on the device, playable with no connection | **Download** on a playlist page; the button shows the size first |

How the pieces behave:

| Situation | What happens |
| --- | --- |
| the queue moves on | preloads outside the new window are dropped, the next songs fetched one at a time |
| a song is both downloaded and preloaded | it is fetched once, from downloads |
| a downloaded playlist changes on the server | opening it online, or starting the app online, fetches added songs and drops removed ones |
| no connection | Music lists the downloaded playlists and plays them; editing, sync and search need the server |
| a device copy is broken | that song streams instead |
| a download fails | it is retried the next time the app starts online |
| signing out | the queue, downloads, preloads and unsent listens are deleted from the device |

The service worker precaches every chunk of the current build, so the Music
pages open offline even if they were never visited online. A song counts once
however many downloaded playlists hold it. The browser is asked to keep the
storage persistent; an installed PWA on Android normally gets that without a
prompt.

:::caution[CDN operators: redeploy the Worker]
Downloads read songs with `fetch()`, which needs CORS. The api sends it for
`ALLOWED_ORIGINS` already; the music-cdn Worker sends
`Access-Control-Allow-Origin: *` from this release on, so run
`npx wrangler deploy` in `deploy/music-cdn` once. Until then, preloading and
downloading fail for songs on the CDN and they keep streaming as before.
:::

See [Backend environment](/reference/backend-env/#music) for the settings.
