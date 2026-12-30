<div align="center">

[العربية](README.md) · **English** · [Français](README.fr.md)

# 🎬 MemoTube

### Video & audio downloader for Android — fast search, smart downloads, built-in player

[![Release](https://img.shields.io/github/v/release/MohamedEmam8545/MemoTube-Video-Downloader-Public?label=Release&color=F43F5E)](../../releases/latest)
[![Downloads](https://img.shields.io/github/downloads/MohamedEmam8545/MemoTube-Video-Downloader-Public/total?color=0EA5E9)](../../releases)
![Platform](https://img.shields.io/badge/Android-7.0%2B-3DDC84?logo=android&logoColor=white)
![ABI](https://img.shields.io/badge/ABI-arm64--v8a-8B5CF6)
![Languages](https://img.shields.io/badge/Languages-AR%20%7C%20EN%20%7C%20FR-F59E0B)
[![License](https://img.shields.io/badge/License-MIT-22C55E)](LICENSE)

**Designed & developed by Mohamed Emam**

[⬇️ Download the latest release](../../releases/latest) · [🐞 Report an issue](../../issues)

</div>

---

## ✨ About

**MemoTube** is a free Android app that searches and downloads video and audio from **YouTube, Facebook, Instagram, TikTok, X, Reddit, Pinterest, Twitch, Dailymotion, Vimeo, Snapchat, SoundCloud** and 1000+ other sites supported by the yt-dlp engine, plus **WhatsApp statuses**.

> ⚠️ **Disclaimer:** download only what you have the right to download, and respect each platform's terms and copyright. You are responsible for your use.

---

## 📸 Screenshots

<table>
<tr>
<td align="center"><img src="docs/screenshots/home.jpg" width="220"><br><sub>🏠 الشاشة الرئيسية</sub></td>
<td align="center"><img src="docs/screenshots/search.jpg" width="220"><br><sub>🔎 البحث في YouTube</sub></td>
<td align="center"><img src="docs/screenshots/soundcloud.jpg" width="220"><br><sub>🎵 البحث في SoundCloud</sub></td>
</tr>
<tr>
<td align="center"><img src="docs/screenshots/lists.jpg" width="220"><br><sub>📃 نتائج القوائم</sub></td>
<td align="center"><img src="docs/screenshots/playlist.jpg" width="220"><br><sub>☑️ اختيار ملفات القائمة</sub></td>
<td align="center"><img src="docs/screenshots/quality.jpg" width="220"><br><sub>🎚️ اختيار الجودة</sub></td>
</tr>
<tr>
<td align="center"><img src="docs/screenshots/google.jpg" width="220"><br><sub>🌐 بحث Google لكل المنصات</sub></td>
<td align="center"><img src="docs/screenshots/browse.jpg" width="220"><br><sub>📘 نتائج فيديو داخل المتصفح</sub></td>
<td align="center"><img src="docs/screenshots/youtube.jpg" width="220"><br><sub>▶️ تبويب YouTube</sub></td>
</tr>
<tr>
<td align="center"><img src="docs/screenshots/favorites.jpg" width="220"><br><sub>⭐ المفضلة</sub></td>
<td align="center"><img src="docs/screenshots/platforms.jpg" width="220"><br><sub>🧩 المنصات المدعومة</sub></td>
<td align="center"><img src="docs/screenshots/settings.jpg" width="220"><br><sub>⚙️ الإعدادات</sub></td>
</tr>
</table>

---

## 🚀 Features

### 🔎 Search
- Direct search in **YouTube** and **SoundCloud**, a **Lists** tab for playlists, and the **publish date** on every result.
- **Google** search with per-platform filters (TikTok, Facebook, Instagram, X…) on video results.
- The **YouTube** tab shows Egyptian content first, then Arab, then worldwide.
- **Show more** loads extra result batches without slowing the screen.
- Links are picked up from the clipboard when you open the app, and you can download from any app via **Share**.

### ⬇️ Downloading
- Qualities: **M4A, MP3 (128/192/320) and MP4 from 144p to 1080p**, with approximate sizes before you download.
- **✂️ Partial download:** choose a start and end time.
- **Pause & resume** per file or per playlist; tasks survive closing the app.
- Clear stages: **preparing link → downloading (real progress and speed) → finishing**.
- Multi-connection downloads (**aria2c**) where supported, plus automatic MP3 cover art and tags.
- After completion: format, real size and quality, and a **⏱** line with each stage's timing.
- **TikTok photo posts:** convert them to a video (photos + sound) _(experimental)_.

### 📃 Playlists
- Download a whole playlist or selected items, saved with numbering.
- **Duplicate protection:** skips what you already downloaded, even after clearing history.
- **🔄 Check new** and **🔔 Subscribe:** get notified when new videos appear.
- **▶ Play all**, or tap any item to play it.
- **📤 Share** or **🗑 delete** any downloaded file from inside the app.

### ▶️ Built-in player
- **Audio:** seek bar, previous/next, shuffle and repeat, **background playback** with notification controls.
- **Video (MX Player style):** gestures for seek, volume and brightness, double-tap to skip 10 s, screen lock, zoom.
- **Speed** 0.5x–2x, **🎧 audio only** from any video, and automatic **Picture-in-Picture**: a new video you start while the pop-up is showing plays inside it.
- **Pauses automatically** on phone calls or when another app plays sound; resume whenever you like.

### 🗂️ Organization & settings
- Saved to `Download/MemoTube/Sound` and `Download/MemoTube/Video` (or a folder you choose).
- **WhatsApp statuses** (normal and Business): save and view.
- Favorites with editable categories; delete one record or the whole history.
- Themes **MemoTube 1**, **MemoTube 2** and **Black**, dark and light modes.
- **Arabic, English and French** UI, chosen on first launch.
- Two ready-made profiles: **Recommended** and **Default**.
- Diagnostics: engine test and direct-stream test.

---

## 📲 Install & update

1. Download `MemoTube-vXXXX.apk` from [**Releases**](../../releases/latest).
2. Allow **"Install unknown apps"** for the app you opened it from (browser or file manager).
3. Install. To update, install the newer version **over** the old one; nothing is lost.

**In-app update:** the app checks every 24 hours for a new release and shows the release notes with an **Update** button, or manually via **Settings → About → Check for updates**.

**Requirements:** Android 7.0+ and an **arm64** processor (most phones since 2017).

---

## 🧭 Quick guide

| I want to… | Do this |
|---|---|
| Download from a link | Copy it and open the app (it's picked up), paste it in the search bar, or share the link to MemoTube |
| Download by searching | Type in **Search**, pick a result, then a quality |
| Download only a part | In the quality list tap **✂️ Download a part** |
| Download a whole playlist | **Lists** tab → choose a list → select videos → download |
| Find new videos in a list | In **Play** tap **🔄 Check new** or **🔔 Subscribe** |
| Private content | Log in from the **Browse** tab, then download; the app uses your session |
| WhatsApp statuses | **More → WhatsApp statuses**, then grant folder access |

---

## 🔐 Permissions

| Permission | Why |
|---|---|
| Internet | Search, download, updates |
| Notifications | Progress, background player, subscription alerts |
| Foreground service | Keep downloading/playing when you leave the app |
| Wake lock | Avoid stopping while the screen is off |
| Install packages | Open the installer for a downloaded update |

The app **does not request storage permission**; files are saved through Android into your Downloads folder. Your data and history are never sent to any server of ours.

---

## ❓ FAQ

**Why is YouTube slower to start than Facebook?**
YouTube requires extra verification for direct downloads, so the app uses a heavier extraction engine. We prefetch the link while you choose a quality, but starting can still take tens of seconds.

**"Confirm you're not a robot" appears.**
Log in to the platform once from the **Browse** tab, then retry. You can also try **Settings → Download engine → Update engine**.

**TikTok downloaded audio only.**
That post is a **photo** post, not a video. Choose "Convert to video" when asked.

**Downloads stopped working after a while.**
Update the engine in Settings. If it persists, send the **Engine test** report.

**Is the French translation complete?**
It covers the main screens, settings and messages; a few rare texts may appear in English.

---

## 🛠️ Build from source

```bash
git clone https://github.com/MohamedEmam8545/MemoTube-Video-Downloader-Public
cd MemoTube-Video-Downloader-Public
unzip MemoTubeDownloader-Project*.zip
cd MemoTubeDownloader
gradle assembleDebug        # output: app/build/outputs/apk/debug/app-debug.apk
```

**Stack:** Kotlin · youtubedl-android 0.18 · FFmpeg · aria2c · JDK 17 · Gradle 8.7.

**Auto release:** pushing a project file with a higher `versionCode` makes GitHub Actions build it and publish it to **Releases**. Signing comes from **GitHub Secrets** (`KEYSTORE_B64`, `KS_PASS`).

---

## 🔒 Security
- Only `http/https` links without spaces are passed to the engine.
- No app-data backup; the build is not debuggable.
- Temporary login files are deleted on the next launch.
- Update links are accepted only from this repository's releases over https.
- The signing key is not stored in the repository.

---

## 📝 Known notes
- **YouTube starts slower** than other platforms (tens of seconds) because of extra verification it requires.
- **French** covers the main screens, settings and messages; a few rare texts remain in English.
- **TikTok photo → video** is experimental and may not work for every post.
- **List subscriptions** check for new videos when the app opens (at most every 6 hours), not in the background.
- **Subtitles** are not supported yet.
- Only **arm64** devices are supported.

---

## 🙏 Credits
Built on open-source projects: [yt-dlp](https://github.com/yt-dlp/yt-dlp) · [FFmpeg](https://ffmpeg.org) · [aria2](https://aria2.github.io) · [youtubedl-android](https://github.com/yausername/youtubedl-android).

MemoTube is independent and not affiliated with any platform mentioned; names and logos belong to their owners.

## 📄 License
Released under the [MIT License](LICENSE).

## 📬 Contact
Developer: [**Mohamed Emam**](https://github.com/MohamedEmam8545) — open an [Issue](../../issues) to report a problem or suggest a feature.

<div align="center">

Made with ❤️ · © MemoTube 2027

</div>
