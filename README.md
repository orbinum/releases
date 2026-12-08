# Orbinum releases

The versions of the Orbinum apps that their stores serve now. The wallet reads
[`latest.json`](latest.json) to tell its users a newer version is out; nothing
here is code, and the stores stay the only place an app updates from.

## `latest.json`

```json
{
  "schema": 1,
  "updated": "2026-12-07T00:00:00Z",
  "apps": {
    "chrome": { "version": "0.3.1" },
    "firefox": { "version": null },
    "android": { "version": null },
    "ios": { "version": null }
  }
}
```

| Field | Meaning |
|---|---|
| `schema` | The format's version. A reader refuses any other. |
| `updated` | When a version here last changed (UTC). |
| `apps.<app>.version` | `MAJOR.MINOR.PATCH` the store serves to everyone, or `null` while it serves none. |

| App | Store | Read from |
|---|---|---|
| `chrome` | Chrome Web Store | The published revision at 100 % rollout (Chrome Web Store API, `fetchStatus`) |
| `firefox` | addons.mozilla.org | The add-on's current version (AMO public API) |
| `android` | Google Play | Set by hand when a release reaches production |
| `ios` | App Store | The app's version (App Store lookup) |

A version is listed only once the store serves it, never at upload or review:
a wallet told about a version its store does not serve yet would ask the
browser for an update that is not there. A version never goes down.

The file is written by `orbinum/wallet`'s *Releases sync* workflow, every hour
and by hand. Do not edit it here.

Readers fetch it from
`https://raw.githubusercontent.com/orbinum/releases/main/latest.json`, without
credentials, and at most once an hour.
