# App Announcements (Git-Versioned, By App)

Each Android app reads its own lightweight JSON file served via GitHub Pages:

- **WheelVolume**: `https://ckzhang.github.io/announcements/wheelvolume.json`
- *(Future apps)*: `https://ckzhang.github.io/announcements/<app-slug>.json`

Every edit is tracked in Git history (`git log -p announcements/<app>.json`), providing a full audit trail of what message was sent and when.

## Schema v1 Fields

| Field | Type | Description |
| --- | --- | --- |
| `id` | string | Unique campaign ID (e.g. `2026-05-v220`). Change this whenever publishing a new message so deduplication resets. |
| `active` | boolean | Set `true` to broadcast, `false` to turn off cleanly without deleting the template. |
| `minVersionCode` | int | Lowest app `versionCode` that should see this message. |
| `maxVersionCode` | int | Highest app `versionCode` that should see this message (e.g. set `20` to prompt users on `<= 20` to update to `21`). |
| `notify` | boolean | `true` = also post a 1-time local notification (on the app's dedicated Updates channel); `false` = in-app card & badge dot only. |
| `expiresAt` | string | Inclusive UTC date `YYYY-MM-DD`; ignored automatically after expiry. |
| `actionUrl` | string | Optional HTTPS URL opened when tapping the action button (e.g. Play Store listing). Leave empty `""` to open Settings only. |
| `locales` | object | BCP-47 locale dictionary (`en`, `zh-TW`, `ja`, `ko`, `de`, `es`, `fr`, `pt`, `ru`, ...). Client matches exact tag -> language code -> `en` fallback. |
