<div align="center">

# stream-extension

**Official community extension pack providing multi-platform creator live resolution for Tuner.**

[![Schema: v1](https://img.shields.io/badge/schema-v1-10B981?style=flat-square)](creator-live-platforms.json)
[![Platforms: 10](https://img.shields.io/badge/platforms-10-38BDF8?style=flat-square)](#included-platforms)
[![Format: JSON](https://img.shields.io/badge/format-JSON-0F172A?style=flat-square)](creator-live-platforms.json)

[Quick Start](#quick-start) · [Included Platforms](#included-platforms) · [Authentication Notes](#optional-connection-config) · [Public Streams Pack](#looking-for-free-to-air-live-tv)

</div>

---

`stream-extension` contains [`creator-live-platforms.json`](creator-live-platforms.json), a declarative repository manifest that unlocks **10 creator live platforms** inside Tuner without hardcoding platform brands, credentials, or logos inside the mobile client binary.

## Quick Start

1. Open **Tuner** → **Profile** → **Extension Repositories** → **Add Repository**.
2. Paste the raw GitHub URL of [`creator-live-platforms.json`](creator-live-platforms.json):

```text
https://raw.githubusercontent.com/yusriltakeuchi/stream-extension/refs/heads/main/creator-live-platforms.json
```

3. Tap **Sync** — Tuner unlocks **Channels** and **Platforms** automatically for your account.

> **Looking for custom self-hosted platforms without connecting to Tuner's default backend?** See [tuner-extension-template](https://github.com/yusriltakeuchi/tuner-extension-template) for the open-source `remote_addon` starter kit.

---

## Included Platforms

| Platform | `slug` | Allowed Domains | Connection Config |
|---|---|---|---|
| **YouTube** | `youtube` | `youtube.com`, `youtu.be` | `http_cookie` *(anti-bot networks, supports WebView login)* |
| **Twitch** | `twitch` | `twitch.tv`, `player.twitch.tv`, `clips.twitch.tv` | Ad/latency flags, codecs, custom headers/tokens |
| **Kick** | `kick` | `kick.com` | `low_latency` |
| **TikTok** | `tiktok` | `tiktok.com` | None |
| **Facebook** | `facebook` | `facebook.com`, `fb.gg` | None |
| **Bigo Live** | `bigo` | `bigo.tv` | `http_cookie` *(supports WebView login)* |
| **Vidio** | `vidio` | `vidio.com` | `http_cookie`, `x_user_token` *(supports WebView login)* |
| **Bilibili Live** | `bilibili` | `live.bilibili.com` | None |
| **CHZZK** | `chzzk` | `chzzk.naver.com` | None |
| **Nimo TV** | `nimotv` | `nimo.tv`, `www.nimo.tv`, `m.nimo.tv` | None |

---

<a id="optional-connection-config"></a>
## Optional Connection Config

Several platforms include `config_schema` definitions (and optional `web_login` metadata) rendered dynamically in **Platforms → Configure Connection**:
- Credentials and cookies you enter in Tuner stay encrypted in your user account (`user_provider_accounts`).
- **Never commit personal cookies or tokens** inside public JSON manifests.

---

<a id="automated-releases"></a>
## Automated Releases

Pushes to `main` touching [`creator-live-platforms.json`](creator-live-platforms.json) or [`.github/workflows/release.yml`](.github/workflows/release.yml) automatically publish or update the GitHub Release matching `version` (e.g. `v1.2.1`) with `*.json` attached and full changelog notes directly in the release body (no manual git tags required).

---

<a id="looking-for-free-to-air-live-tv"></a>
## Looking for Free-to-Air Live TV?

Public direct HLS playlists (World News TV, Science, Music, Sports, and Regional TV) now live in the dedicated **`tuner-public-extension`** repository pack so `stream-extension` stays focused strictly on creator live platforms.
