<div align="center">

# stream-extension

**Official community extension pack providing multi-platform creator live resolution for Tuner.**

[![Schema: v1](https://img.shields.io/badge/schema-v1-10B981?style=flat-square)](creator-live-platforms.json)
[![Platforms: 28](https://img.shields.io/badge/platforms-28-38BDF8?style=flat-square)](#included-platforms)
[![Format: JSON](https://img.shields.io/badge/format-JSON-0F172A?style=flat-square)](creator-live-platforms.json)

[Quick Start](#quick-start) · [Included Platforms](#included-platforms) · [Authentication Notes](#optional-connection-config) · [Public Streams Pack](#looking-for-free-to-air-live-tv)

</div>

---

`stream-extension` contains [`creator-live-platforms.json`](creator-live-platforms.json), a declarative repository manifest that unlocks **28 creator live platforms** inside Tuner without hardcoding platform brands, credentials, or logos inside the mobile client binary.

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
| **SOOP (AfreecaTV)** | `soop` | `play.sooplive.com`, `play.sooplive.co.kr`, `play.afreecatv.com` | `username`, `password`, `stream_password` |
| **Dailymotion** | `dailymotion` | `dailymotion.com`, `www.dailymotion.com`, `lequipe.fr`, `www.lequipe.fr` | None |
| **TwitCasting** | `twitcasting` | `twitcasting.tv` | `password` *(stream password)* |
| **VK Video Live** | `vkvideolive` | `live.vkvideo.ru`, `live.vkplay.ru`, `vkplay.live` | None |
| **Vimeo** | `vimeo` | `vimeo.com`, `www.vimeo.com`, `player.vimeo.com` | None *(full event/video URL)* |
| **Showroom** | `showroom` | `showroom-live.com`, `www.showroom-live.com` | None *(full room URL)* |
| **Picarto** | `picarto` | `picarto.tv`, `www.picarto.tv` | None |
| **OPENREC.tv** | `openrectv` | `openrec.tv`, `www.openrec.tv` | `email` / `password` *(optional account)* |
| **Pluto TV** | `pluto` | `pluto.tv`, `www.pluto.tv` | None *(full live/VOD URL)* |
| **Niconico Live** | `nicolive` | `live.nicovideo.jp`, `live1.nicovideo.jp`, `live2.nicovideo.jp`, `sp.live.nicovideo.jp` | Optional account (`email`, `password`, `user_session`), `purge_credentials`, `timeshift_offset` |
| **Steam Broadcast** | `steam` | `steamcommunity.com`, `www.steamcommunity.com`, `steam.tv` | Optional account (`email`, `password`) |
| **Abema TV** | `abematv` | `abema.tv` | None *(full live/VOD URL)* |
| **OK.ru** | `okru` | `ok.ru`, `www.ok.ru`, `m.ok.ru`, `mobile.ok.ru` | None |
| **VK** | `vk` | `vk.ru`, `vk.com` *(legacy input)* | None *(full video/page URL)* |
| **Douyin Live** | `douyin` | `douyin.com`, `live.douyin.com` | None *(full live URL)* |
| **Douyu** | `douyu` | `douyu.com`, `www.douyu.com` | None *(full live URL)* |
| **Huya Live** | `huya` | `huya.com`, `www.huya.com` | None |
| **Mixcloud Live** | `mixcloud` | `mixcloud.com`, `www.mixcloud.com` | None *(audio-only)* |

---

<a id="optional-connection-config"></a>
## Optional Connection Config

Several platforms include `config_schema` definitions (and optional `web_login` metadata) rendered dynamically in **Platforms → Configure Connection**:
- Credentials and cookies you enter in Tuner stay encrypted in your user account (`user_provider_accounts`).
- **Never commit personal cookies or tokens** inside public JSON manifests.

---

<a id="dynamic-client-meta"></a>
## Dynamic `client_meta` (Additive, v1.3.0+)

Starting with manifest `v1.3.0` (and used by all providers in `v1.8.0`), each provider may include an optional `client_meta` object (`schema_version: 1`) containing generic UI metadata such as `channel_input`, localized `connection_hint`/`notes` (`id`/`en`), and `sort_priority`.

- This field is **additive and backward compatible**: older Tuner backends ignore unknown manifest fields safely, and older mobile builds keep using the existing legacy fields.
- All legacy string fields (`notes`, `url_hint`, `config_schema`, etc.) are preserved during the transition; localized text lives only inside `client_meta`.
- Manifest `version` is bumped whenever the JSON changes so clients can pick up the update via sync.

---

<a id="automated-releases"></a>
## Automated Releases

Pushes to `main` touching [`creator-live-platforms.json`](creator-live-platforms.json) or [`.github/workflows/release.yml`](.github/workflows/release.yml) automatically publish or update the GitHub Release matching `version` (e.g. `v1.8.0`) with `*.json` attached and full changelog notes directly in the release body (no manual git tags required).

---

<a id="looking-for-free-to-air-live-tv"></a>
## Looking for Free-to-Air Live TV?

Public direct HLS playlists (World News TV, Science, Music, Sports, and Regional TV) now live in the dedicated **`tuner-public-extension`** repository pack so `stream-extension` stays focused strictly on creator live platforms.
