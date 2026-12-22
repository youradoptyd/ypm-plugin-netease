# NetEase Cloud Music for YesPlayMusic

[简体中文](./README.md) · English

A full-featured, official-API-only NetEase Cloud Music source plugin for YesPlayMusic 3.x (fully updated for **3.2.0**). Zero external runtime dependencies — runs inside YesPlayMusic's built-in QuickJS engine and combines the best capabilities across community official-API NetEase plugins.

Unofficial project, not affiliated with NetEase, Inc. or the YesPlayMusic authors.

## Features

- **Home**: Daily Mix (opens as a full playlist), Personal FM, **Heartbeat mode**, charts, recommended playlists, new albums, new songs
- **Discover**: playlists by category, listening history (by day / most played this week), charts, new albums, My cloud music, **Podcasts** (hot radios, categories, episode playback & paging)
- **Library**: liked songs (grouped by month), saved albums, **followed artists (`followedArtists`)**, playlists (create/rename/delete, add/remove tracks, **drag-to-reorder `movePlaylistTrack`**, Heartbeat mode, scoped cache invalidation)
- **Detail pages**: album & artist details, top songs, discography, similar artists & songs, scene-aware cover image tiers
- **Playback & Lyrics**: **9-tier quality ladder** (Standard → Master with automatic fallback, preview rejection, and `expiresAt` link renewal); **YRC word-level lyrics** + translation/romaji + **cloud embedded lyrics fallback** + hide-translation toggle
- **Auth & Reporting**: QR sign-in + **official web sign-in (`host.webSignIn`)** + manual `MUSIC_U` Cookie + **Test Connection**; 3.2.0 `nowPlaying` + `playEnded` listening duration reporting (toggleable)
- **Interaction**: right-click "Start heartbeat mode from here", "Song info", **"Copy song link"**, **"Open MV"**, "Open on website"; comments with visibility toggle; local FM dislike filtering
- **Languages**: Simplified Chinese, Traditional Chinese, English

The tabs at the top of the Discover page can be reordered, renamed and toggled in plugin settings (`pl`, `listens`, `charts`, `new`, `cloud`, `podcasts`).

## Installation

1. Requires YesPlayMusic 3.0.0 or later (uses plugin ID `youradoptyd.netease` to avoid ID collisions).
2. Open **Settings → Plugins → Install plugin** and enter `github.com/youradoptyd/ypm-plugin-netease` (supports automatic update checks), or use "Install from local folder" pointing to this directory.
3. Right-click the avatar in the bottom-left corner and switch the music source to "NetEase Cloud Music".

## Sign in

Go to **Settings → Plugins → NetEase Cloud Music**, click Sign in in the account row, then scan the QR code with the NetEase Cloud Music app and confirm on your phone.

If QR sign-in is blocked by risk control: sign in at [music.163.com](https://music.163.com/) in a browser, open Application → Cookies in the developer tools, copy the `MUSIC_U` value, paste it into the Cookie field in the plugin settings and sign in again. A saved cookie takes priority.

The session is stored only in the local `plugin-data/youradoptyd.netease/` directory and is sent nowhere except to NetEase's own endpoints.

## Known limitations

- **No unlocking of copyright or membership restrictions**: tracks without copyright, requiring separate purchase or exclusive to members cannot be played. Preview-only tracks are marked unplayable rather than passed off as full tracks.
- **The Library "Artists" tab becomes slow with a large library**: the app renders every artist found in your songs as cover bubbles and loads each image individually. The plugin cannot remove or change that tab; avoid opening it.
- Some plugin capabilities have no entry point in YesPlayMusic 3.0.0 (profile page, playlist rename and delete, search suggestions), so they are not reachable from the UI.
- The artist discography endpoint is slow; artists with large catalogues take a few seconds to load.
- NetEase's API is unofficial and may stop working after server-side changes.

## Links

- Changelog: [CHANGELOG.md](./CHANGELOG.md)
- Development and implementation notes: [DEVELOPMENT.md](./DEVELOPMENT.md)
- Bug reports: [Issues](https://github.com/youradoptyd/ypm-plugin-netease/issues)

## Notice

"NetEase Cloud Music" is a trademark of NetEase, Inc. This project does not provide or store any music content; all data comes from what the signed-in account can access. Please support the official releases.

Based on [lymzzyh/ypm-plugin-netease](https://github.com/lymzzyh/ypm-plugin-netease) and [limnea/ypm-plugin-netease](https://github.com/limnea/ypm-plugin-netease) (both MIT), see [THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md). Licensed under [MIT](./LICENSE).
