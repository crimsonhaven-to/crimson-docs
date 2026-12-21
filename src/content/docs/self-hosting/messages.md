---
title: Messages between members
description: "Private chats and groups between signed-in members: end-to-end encryption, handles, the member directory, song and show cards, blocking, popups, and what is stored."
---

Signed-in members can message each other inside crimsonhaven: private two-person chats
and named groups. A message can carry a **song** or a **show** as a card next to its
text, so "you have to watch this" is one tap from the overview page.

Messages are **end-to-end encrypted**: the browser encrypts them for the people in
the chat, and the server stores ciphertext it cannot open.

It needs no configuration and no grant. Every signed-in member can use it once they
pick a handle. Everything sits behind the login wall except the Android app's
background check, which has its own [token](#popups-and-the-android-background-check).

## What a member sees

| Where | What |
| --- | --- |
| Navigation | A **Messages** icon with a badge counting unread messages |
| `/messages` | The inbox beside the open chat (on a phone, one or the other) |
| The inbox, **Members** | The member directory: search by handle or name, tap to chat |
| The inbox, **New chat** | A private chat by `@handle`, or a group |
| A chat, **Chat settings** | Members, renaming and leaving a group, blocking, security codes |
| Settings, **Your Handle** | Pick or change your `@handle` |
| Settings, **Message Popups** | Popups for new messages on this device |
| An anime, show, movie or manga overview | **Send to a friend** |
| Now Playing and a shared song's page | A send icon beside the share icon |

The first time a member opens Messages, they confirm it is them with their password
or 12 words, which sets up their key. On each new device they do the same once to
unlock it.

**Send to a friend** opens a picker with your chats, plus a field for any `@handle`,
and an optional note. Sending to a handle opens (or reuses) your private chat with them.

Members appear with their [profile picture](/reference/accounts/#profile-pictures)
where they have one, and their first letter otherwise.

## End-to-end encryption

The full scheme and threat model are in `crimson-backend/docs/e2ee.md`. In short:

| Question | Answer |
| --- | --- |
| Who can read a message | The members of the chat when it was sent, on devices where they unlocked their key |
| What the server stores | Ciphertext, one wrapped message key per member, and each member's public key |
| How a key is kept | Encrypted under the password, the 12 words and an optional recovery code; the server holds only those locked copies |
| How a key is unlocked | With the password or 12 words; handing out the locked copies needs that same proof, never just the session |
| After a password reset | The password no longer unlocks messages until the 12 words or recovery code is entered once |
| Losing every way in | The member can start over with a new key; earlier messages stay unreadable |
| Checking nobody swapped a key | Each member has a **security code** in chat settings; the chat warns when one changes |

Members manage their key under **Account › Encrypted messages**: their own security
code, what unlocks the key, and a recovery code shown once. Members with a password
should make one: without it, a forgotten password loses their message history.

:::caution[What it cannot protect against]
The client is served by your own server. An operator who changes that JavaScript,
or records passwords at sign-in, can read what members unlock afterwards. Mnemonic
accounts resist the second: their 12 words never leave the device. Metadata (who
talks to whom, and when) is not hidden, and there is no forward secrecy.
:::

A member who has not set up a key yet cannot be written to: their chats say so until
they sign in once. Clients from before encryption cannot send (the server answers
`400` and asks to reload), and that includes desktop and mobile app builds that bundle
an older client. Messages sent before encryption stay readable and are marked
**Not encrypted**.

## Handles

The display name stays a non-unique greeting. The **handle** is how members find each
other: unique, 3 to 20 characters, lowercase letters, digits and `_`, starting with a
letter. It is stored lowercase, so `@Ray` and `@ray` are the same handle.

A member has no handle until they pick one. Messages asks for it first, and every
messaging endpoint except the unread count answers `409` until then. A handle can be
changed but not cleared; chats show the new one everywhere, including old messages.

## The member directory

**Members** in the inbox lists everyone who has a handle, searchable by part of a
handle or display name, 50 at a time. It shows the handle, display name and profile
picture, and nothing else about an account. Members without a handle are not listed
and cannot be messaged.

## Chats and groups

| | Private chat | Group |
| --- | --- | --- |
| Members | exactly two | 2 to 32 |
| Started by | the directory, or typing one handle | a name and one or more handles |
| Name | the other person's | its own, any member can rename it |
| Adding people | no | any member can add |
| Leaving | no, block instead | yes; the last one out deletes it and its messages |

The same two people always land in the same private chat, whoever starts it. Someone
added to a group cannot read what was sent before they joined: those messages were
not encrypted for them.

## Song and show cards

| Card | Who can send it | What opens |
| --- | --- | --- |
| Song | someone with the song in their library, or someone who was sent it | the [shared song page](/self-hosting/music/#sharing-a-song), which plays it for any member |
| Anime, show, movie, manga | anyone | the title's overview page |

A song card carries the song's share token, which only a member with the song in
their own playlists can mint, so a message cannot invent a song nobody shared. The
card is a snapshot (title, artists, album, cover) the server takes before sending
(`POST /messages/cards`), so it still reads right after the song leaves the library;
only opening it then says it is gone. The card is then encrypted with the note, so
the receiving client checks it again: a poster or cover is kept only if it is an
`https://` URL, and anything that is not a known card shape is dropped.

## Blocking

From a private chat's settings, a member can block the other person. A block:

- stops messages in that private chat in **both** directions, until it is lifted;
- stops the blocked member starting a new private chat with you;
- stops them adding you to a group.

It does not remove you from a group you already share; leave the group for that. The
blocked member sees "is not accepting your messages" when they try.

## How new messages arrive

There is no websocket or push. Clients poll, which works the same behind any number
of API replicas:

| What | Request | Every |
| --- | --- | --- |
| Unread badge | `GET /messages/unread` | 20 s |
| Inbox | `GET /messages/rooms` | 15 s, while Messages is open |
| Open chat | `GET /messages/rooms/{id}/messages?after=<newest id>` | 4 s, while the chat is open |
| Popups | `GET /messages/new?after=<newest id>` | 30 s, while popups are on |

All of them pause while the tab is hidden and catch up the moment it is shown again.
Each is one indexed query, so a few hundred members cost little.

## Popups and the Android background check

Under **Settings › Message Popups** a member turns on system popups for new messages,
per device. **Show the message** decides whether a popup carries the text or only
who wrote.

| Runs in | How it checks |
| --- | --- |
| A browser tab | `GET /messages/new`, while the tab is open |
| The desktop app | The same, and it keeps running in the tray |
| The Android app | The same while open; while closed, a background job calls `GET /notify/messages` |

The background job cannot use the session, so the app mints a **notify token**
(`POST /messages/notify-token`) that can do one thing: list new messages. It sits
outside the login wall and is checked on every call. It belongs to the session that
minted it, so signing out, revoking the session or resetting the password ends the
background checks too.

The server cannot read encrypted messages, so the background job's popups only say
**New message**, with the sender. A popup from an open app or tab, with **Show the
message** on, is decrypted on the device and shows the text.

## Limits

| Limit | Value |
| --- | --- |
| Message text | 2000 characters (the client's limit; the server sees only the encrypted size, at most 16 KB) |
| Group name | 60 characters |
| Group size | 32 members |
| Sending | 30 messages a minute per member |
| Card snapshots | 30 a minute |
| Starting private chats | 20 a minute |
| Creating groups | 10 a minute |
| Renaming or adding to a group | 20 a minute |
| Looking up a handle | 30 a minute (each answer says whether a handle exists) |
| Directory searches | 60 a minute |
| Notify tokens | 10 minted a minute; the background check 30 a minute |

## The endpoints

| Method and path | Does |
| --- | --- |
| `PUT /account/handle` | pick or change your handle (`409` if taken) |
| `GET /messages/unread` | the badge count (`0` without a handle) |
| `GET /messages/members` | the directory: `q`, `limit` (up to 100) and `offset` |
| `GET /messages/rooms` | your chats, newest first, with members, unread count and last message |
| `GET /messages/rooms/{id}` | one chat |
| `POST /messages/direct` | open the private chat with `{handle}` |
| `POST /messages/groups` | create a group from `{name, handles}` |
| `PATCH /messages/rooms/{id}` | rename a group |
| `POST /messages/rooms/{id}/members` | add `{handles}` to a group |
| `DELETE /messages/rooms/{id}/membership` | leave a group |
| `GET /messages/rooms/{id}/messages` | a page of messages: newest, `before=<id>`, or `after=<id>` |
| `GET /messages/rooms/{id}/keys` | every member's public key, to encrypt for |
| `POST /messages/cards` | turn `{attachment}` into the card snapshot to encrypt |
| `POST /messages/rooms/{id}/messages` | send `{envelope}`, the encrypted message |
| `POST /messages/rooms/{id}/read` | mark read up to `{last_id}` |
| `GET /messages/new` | new messages for popups, `after=<id>`; without it, only where to start |
| `POST` / `DELETE /messages/notify-token` | mint or revoke this session's notify token |
| `GET /notify/messages` | the same feed, with `X-Notify-Token` instead of a session |
| `GET /messages/members/{handle}` | look a member up, and whether you blocked them |
| `GET /messages/blocks` | the members you blocked |
| `PUT` / `DELETE /messages/blocks/{handle}` | block or unblock |

Someone else's chat answers `404`, exactly like one that does not exist. Account ids
never appear in responses; members are known to each other only by handle.

## Storage & retention

| Migration | Adds |
| --- | --- |
| `014_member_messages.sql` | `accounts.handle`, `messaging_rooms`, `messaging_members`, `messaging_messages`, `messaging_blocks` |
| `016_messaging_sender_index.sql` | an index on the sender, for the admin counts and account deletion |
| `017_messaging_notify_tokens.sql` | `messaging_notify_tokens`, stored hashed |
| `020_message_encryption.sql` | `e2ee_keys`, `e2ee_key_wraps`, and the `envelope` column |

- Messages are stored as ciphertext and kept until their chat is deleted. The
  database shows who wrote to which chat and when, but not what. Messages from
  before `020` are still plaintext; the admin **Messages** tab counts how many are
  encrypted.
- Deleting an account removes its memberships, blocks, notify tokens and keys. Its
  messages stay, shown as from "a former member".
- A member cannot delete or edit a message in this version.
