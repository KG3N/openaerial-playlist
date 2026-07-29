# openaerial-playlist

Live channel list for the OpenAerial app. **Public by necessity** — the app
fetches the raw file with no authentication, so this repo must be readable
without a token. Write access stays restricted to the owner.

## The file

`svg_local.m3u` — St. Vincent and the Grenadines TV and radio.

Raw URL (the stable one — do **not** use the `/blob/` link, it serves HTML):

```
https://raw.githubusercontent.com/<user>/openaerial-playlist/main/svg_local.m3u
```

## Why this repo exists

The app bundles a copy of this list inside the APK. Radio entries carry a
`tvg-uuid` and re-resolve themselves against the radio-browser directory at
load, so a radio station moving CDN is corrected automatically.

Three entries cannot self-heal, because no directory carries them:

| Entry | Why it is fixed in place |
|---|---|
| Praise TV SVG | Viloud player exposes no fetchable API; the manifest URL is produced by JavaScript |
| SVG TV | Cloudflare Stream, not indexed anywhere |
| Praise FM 105.7 | Found by hand; absent from radio-browser |

Editing this file is how those get fixed without rebuilding the app.

## Fixing a dead stream

1. Open the station's own player in a browser.
2. DevTools → Network, filter `m3u8` (video) or `mp3` (audio).
3. Start playback and copy the URL that appears.
4. Edit the entry here and commit.

Installs pick the change up within 12 hours (the app's cache TTL), or
immediately on pull-to-refresh.

## Format notes

Beyond standard `#EXTINF`, the app understands:

- `tvg-kind="tv"` / `"radio"` — which tab the entry appears under.
- `tvg-uuid="..."` — radio-browser station UUID. Stable across CDN moves; the
  app resolves it at load and adopts the current URL, keeping the URL written
  here as a fallback.
- `#EXTALT:<url>` — an extra fallback URL, tried if the one above it fails.
- `#EXTVLCOPT:http-referrer=` / `http-user-agent=` — per-stream request headers,
  required by some CDNs.

## Caution

This file is executable configuration: whatever URL is written here is what
every install plays. Keep write access restricted, and do not point the app at
a playlist maintained by someone else.
