<h1 align="center">
	<img src="fastlane/metadata/android/en-US/images/icon.png" width="25%" /> <br>
	biliytdl
</h1>

<div align="center">
	English
	&nbsp;&nbsp;| &nbsp;&nbsp;
	<a href="README.zh-TW.md">繁體中文</a>
</div>

<h3 align="center">
	A personal video/audio downloader for Android 7.0+, focused on bilibili and YouTube, powered by yt-dlp.
</h3>
<h4 align="center">
	Based on <a href="https://github.com/deniscerri/ytdlnis">YTDLnis</a> by Denis Çerri
</h4>

<div align="center">

[![Build biliytdl APK](https://github.com/doomnfg/biliytdl/actions/workflows/build-apk.yml/badge.svg)](https://github.com/doomnfg/biliytdl/actions/workflows/build-apk.yml)

</div>

> [!NOTE]
> biliytdl is an unofficial fork for personal use. It is not affiliated with or endorsed by YTDLnis or its author.
> Please report problems with this fork here, not to the YTDLnis project.

## 🔀 What is different from YTDLnis

- **Languages:** English and Traditional Chinese (Taiwan) only. The zh-TW translation is complete and uses Taiwan terminology
- **Name and package:** shown as `biliytdl`, package name `com.doomnfg.biliytdl`, so it can be installed next to the official YTDLnis
- **Default download folder:** `Download/biliytdl`
- **No app self-update:** the app does not check for or install new versions of itself. yt-dlp and helper package (FFmpeg, Python, …) updates still work, so site changes on bilibili / YouTube can still be fixed by updating yt-dlp
- **Builds:** APKs are built by GitHub Actions in this repository

## ⬇️ Download

1. Open [Actions → Build biliytdl APK](https://github.com/doomnfg/biliytdl/actions/workflows/build-apk.yml) and pick the latest successful run
2. At the bottom of the run page, under **Artifacts**, download **biliytdl-arm64-v8a** (works on most phones)
3. Unzip it and install the APK. Allow installing from unknown sources when Android asks

Other CPU architectures (armeabi-v7a, x86, x86_64) are in the **biliytdl-all-abis** artifact.

## 💡 Features

### ⬇️ Downloading
- Download audio, video or run custom yt-dlp commands on [1000+ websites](https://github.com/yt-dlp/yt-dlp/blob/master/supportedsites.md), including bilibili and YouTube
- Share a link to the app and download straight from the bottom card, no need to open the app
- Quick download mode, plus an optional share menu entry that downloads right away
- Playlists and bulk downloads: edit every item separately or bulk edit type, format, path and filename template
- Feed a `.txt` file of links, playlists or search queries and the app processes them all
- Queue, schedule by date and time, and run multiple downloads at the same time
- Pause / resume, re-download failed or cancelled items with swipe gestures
- Observe sources: watch playlists and channels and automatically download new uploads
- Duplicate checking, failed data fetches are saved so you can retry them later

### ✂️ Editing your files
- Cut videos by timestamps or chapters, and optionally merge the cuts into one file
- Crop videos, split items into separate files by chapters
- Remove or mark SponsorBlock segments as chapters
- Embed subtitles, metadata, chapters and thumbnails, or burn subtitles into the video
- Full metadata editor for audio and video
- Search, preview, adjust and embed lyrics, or save them as `.lrc`
- Filename templates with live preview

### 🧑‍💻 For power users
- Full terminal with bash, where yt-dlp, Python, pip, FFmpeg and the other bundled tools are ready to use
- Command templates with syntax highlighting
- Cookies support: log in through the built-in browser (for example bilibili) and download content that needs an account, such as 1080P and above
- Generate YouTube PO tokens automatically with the built-in BGUtils or NewPipe WebView providers
- Custom yt-dlp sources and automatic yt-dlp updates
- Intents for automation with apps like Tasker

### 🎨 App
- Material 3 design with Material You theming
- Incognito mode so no history or logs are saved
- Download logs, search history and a detailed download history
- Backup and restore

## 🧩 Plugin support

The app can upgrade and downgrade components such as Python, JS runtimes (NodeJS, Deno), FFmpeg and Aria2c.
By default it uses the newer of the bundled and downloaded version of each package.
Packages come from [ytdlnis-packages](https://github.com/deniscerri/ytdlnis-packages/) by the YTDLnis author.

## 📲 Screenshots

Screenshots are from YTDLnis. biliytdl looks the same apart from the name.

<div>
<img src="fastlane/metadata/android/en-US/images/phoneScreenshots/01.png" width="30%" />
<img src="fastlane/metadata/android/en-US/images/phoneScreenshots/02.png" width="30%" />
<img src="fastlane/metadata/android/en-US/images/phoneScreenshots/03.png" width="30%" />
</div>

## 🛠️ Building

### With GitHub Actions
Every push to `main` or `lang-en-zhtw` builds the APKs. You can also run the workflow by hand from the Actions tab.

To sign every build with the same key (so new versions install over old ones), add these repository secrets under **Settings → Secrets and variables → Actions**:

| Secret | Value |
|---|---|
| `BILIYTDL_KEYSTORE_B64` | The keystore file, base64 encoded |
| `BILIYTDL_KEYSTORE_PASSWORD` | Keystore and key password (key alias: `biliytdl`) |

Without them the build still works, but uses a temporary key.

### Locally
Requires JDK 17 and the Android SDK.

```
./gradlew assembleGithubRelease
```

## 🔑 Package name

The app's package name is `com.doomnfg.biliytdl`. Use it when connecting other apps to biliytdl.

## 🤖 Connect with third-party apps using intents

You can use intents to push commands to the app to run downloads without user interaction.
Accepted variables:

<b>TYPE</b> -> it can be: audio,video,command <br/>
<b>BACKGROUND</b> -> it can be: true,false. If it is true the app won't show the download card and runs the download in the background <br/>

### Example: download audio in the background with Tasker
1. Create a Send Intent task
2. Action: android.intent.action.SEND
3. Cat: Default
4. Mime Type: text/*
5. Extra: android.intent.extra.TEXT:url (replace "url" with the URL of the video)
6. Extra: TYPE:audio
7. Extra: BACKGROUND:true

## 📄 License

[GNU GPL v3.0](LICENSE)

biliytdl is a derivative of [YTDLnis](https://github.com/deniscerri/ytdlnis) by Denis Çerri, licensed under GPLv3.
Per the YTDLnis license notice, the "YTDLnis" name is not used for this app.

## 🙏 Thanks

- [Denis Çerri](https://github.com/deniscerri) and the [YTDLnis](https://github.com/deniscerri/ytdlnis) contributors, for the app this fork is built on. If you find it useful, consider [supporting the original author](https://www.buymeacoffee.com/deniscerri)
- [decipher3114](https://github.com/decipher3114) for the app's icon
- [youtubedl-android](https://github.com/yausername/youtubedl-android) for porting yt-dlp to Android
- [seal](https://github.com/JunkFood02/Seal) and [dvd](https://github.com/yausername/dvd), which inspired YTDLnis
- [yt-dlp](https://github.com/yt-dlp/yt-dlp) and its contributors. Without it this app wouldn't exist
