# LiteMC API (api.litemc.org)

Static JSON endpoints for the LiteMC launcher. Hosted on GitHub Pages
(repo `WhiteBloodC/litemc-api`), so updating the API = editing a JSON
file and committing. No server, no database.

## Endpoints

| URL | Purpose |
|---|---|
| `GET /v1/latest.json` | Latest release: version, date, per-OS download URLs (mirror first, GitHub second), file size, SHA-256 |
| `GET /v1/announcements.json` | In-launcher announcements (bilingual) |
| `GET /v1/mirrors.json` | Download mirror list with priorities |

All responses are plain JSON. Cache: GitHub Pages sends
`Cache-Control: max-age=600`, so a new release shows up within ~10 minutes.

## How the launcher should use it

1. On startup (and at most once every few hours), fetch
   `https://api.litemc.org/v1/latest.json` with a short timeout (~5s).
   Any failure = silently skip; never block launch on the update check.
2. Compare `version` with the running version. If newer, show a
   non-blocking notice with a link to `notes_url` and an "Update" button.
   If `force_update` is true, or the running version is older than
   `min_supported_version`, make the prompt blocking.
3. On update: download from `downloads.<os>.urls` in order (mirror
   first, GitHub as fallback), verify `size` and `sha256` before
   doing anything with the file. A hash mismatch = discard and try
   the next URL.
4. Apply: unzip to a temp folder, then swap. On Windows the running
   `.exe` can be renamed while running (`LiteMC.exe` -> `LiteMC.old.exe`),
   the new one moved into place, and the old file deleted on next start.
   On macOS, replace the app bundle in Applications and relaunch.
5. Announcements: fetch `/v1/announcements.json`, show items whose
   `starts_at`/`ends_at` window includes now and whose `id` the user
   has not dismissed (store dismissed ids locally).

Announcement item shape:

```json
{
  "id": "2026-12-20-hello",
  "level": "info",
  "title": { "en": "...", "zh": "..." },
  "body": { "en": "...", "zh": "..." },
  "url": "https://litemc.org/",
  "starts_at": "2026-12-20T00:00:00+08:00",
  "ends_at": null
}
```

## Publishing a new release

1. Upload the zips to GitHub Releases and to the R2 mirror
   (`files.litemc.org`), update `checksums.txt` there.
2. Edit `v1/latest.json`: version, date, file names, sizes, SHA-256, URLs.
3. Commit. Done — launchers pick it up within ~10 minutes.
