# tiktok-original-api

TikTok-only parser API, intended to be a separate deployment from the existing `bili-parse` production project.

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2Fa282504671-afk%2Ftiktok-original-api&project-name=tiktok-original-api)

## What it does

- Calls TikVid and decodes the `Download MP4 HD` link into the underlying `*_original.mp4` URL.
- Reads TikTok's official App Feed and page/oEmbed for metadata.
- Probes the actual MP4 dimensions/size with HTTP Range. It does **not** label a TikVid file as 1080p without checking.
- Selection rule: best real resolution first; at equal resolution, non-watermarked first, then the larger file; at equal resolution and size, the TikVid original is preferred. This lets the TikVid `original` file win over TikTok's lower-bitrate official 1080p file; if TikVid returns a lower-resolution file, the official 1080p fallback wins.
- Returns metadata useful by the Flutter app's `parseWith520New` flow:
  - `author` (`name`, `id`, `avatar`, `secUid`, `url`)
  - `authorHomeUrl`
  - `music` (`url`, `title`, `author`), `musicUrl`, `musicTitle`, `musicAuthor`
  - `images` / `imageUrls`
  - `livePhoto` / `live_photo` paired `{ image, video }`
  - `type` (`video` or `image`; live photo posts are `image` with `videoList` and `livePhoto`)
  - `videoList` for multi/live media, `url`, `quality`, `width`, `height`, `size`, `source`
- `source` is one of `tikvid-original`, `app-bitrate`, `app-play`, `bitrate`, `play`, etc.
- Photo-mode posts use their real image list. A feed's synthetic `video` object that is actually the background-sound MP3 is filtered out and never treated as a live-photo video; a real video is required to produce `livePhoto` pairs.
- If the App Feed does not provide a music play URL, the API falls back to TikVid's `Download MP3` URL for `musicUrl`. The official feed's `music.title` / `music.author` metadata is preserved when available.

## Endpoint

```text
GET /?url=<encoded TikTok URL>
GET /api/parse?url=<encoded TikTok URL>
```

Examples:

```text
https://<project>.vercel.app/?url=https%3A%2F%2Fvt.tiktok.com%2FZSGacBgsT
https://<project>.vercel.app/?url=https%3A%2F%2Fwww.tiktok.com%2F%40airis.yasminn%2Fvideo%2F7457879755073850631
```

The existing `bili-parse` production deployment is intentionally not modified by this repository. This project uses TikVid as requested; do not turn its endpoint into the official-only API.

## Deploy

1. Import this repository as a new Vercel project.
2. Framework preset: Other.
3. Build command: empty.
4. Output directory: empty.
5. Function: `api/parse.js`, `maxDuration: 30` (configured in `vercel.json`).

Vercel project creation is a one-time manual step because the project must be linked to your Vercel account. After that, GitHub pushes auto-deploy.

## Notes

- `videoList` is empty for a single TikTok video on purpose, matching the existing app cloud-API contract: single videos use `url`; `videoList` is for multiple/live media. `images` plus `videoList`/`livePhoto` means live-photo media.
- This service returns metadata-only success (`source: metadata-only`, `url: ""`) if TikTok metadata is available but no video direct URL can be obtained, allowing a client to continue with another fallback.
- TikVid is a third-party site and may rate-limit or change its HTML. The API reports an honest `source`/`quality` and falls back to the official App Feed when possible.
