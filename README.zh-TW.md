<h1 align="center">
	<img src="fastlane/metadata/android/en-US/images/icon.png" width="25%" /> <br>
	biliytdl
</h1>

<div align="center">
	<a href="README.md">English</a>
	&nbsp;&nbsp;| &nbsp;&nbsp;
	繁體中文
</div>

<h3 align="center">
	專為 bilibili 與 YouTube 打造的 Android 影音下載工具（Android 7.0 以上），以 yt-dlp 為核心。
</h3>
<h4 align="center">
	改編自 Denis Çerri 的 <a href="https://github.com/deniscerri/ytdlnis">YTDLnis</a>
</h4>

<div align="center">

[![Build biliytdl APK](https://github.com/doomnfg/biliytdl/actions/workflows/build-apk.yml/badge.svg)](https://github.com/doomnfg/biliytdl/actions/workflows/build-apk.yml)

</div>

> [!NOTE]
> biliytdl 是個人使用的非官方 fork，與 YTDLnis 及其作者沒有任何關係，也未經其認可。
> 使用本 fork 遇到問題請在這裡回報，不要回報到 YTDLnis 專案。

## 🔀 與 YTDLnis 的差異

- **語言**：只保留英文與繁體中文（台灣）。繁中翻譯已全部補齊，並使用台灣用語
- **名稱與套件**：App 名稱顯示為 `biliytdl`，套件名稱為 `com.doomnfg.biliytdl`，可以和官方 YTDLnis 同時安裝
- **預設下載資料夾**：`Download/biliytdl`
- **移除 App 自動更新**：App 不會自行檢查或安裝新版本。yt-dlp 與輔助套件（FFmpeg、Python 等）的更新功能保留，B 站／YouTube 改版時仍可透過更新 yt-dlp 修復
- **編譯**：APK 由本 repo 的 GitHub Actions 自動編譯

## ⬇️ 下載

1. 打開 [Actions → Build biliytdl APK](https://github.com/doomnfg/biliytdl/actions/workflows/build-apk.yml)，點選最新一次成功（綠色勾勾）的執行
2. 在執行頁面最下方的 **Artifacts**，下載 **biliytdl-arm64-v8a**（大部分手機適用）
3. 解壓縮後安裝 APK。Android 詢問時，允許安裝不明來源的應用程式

其他 CPU 架構（armeabi-v7a、x86、x86_64）在 **biliytdl-all-abis** 裡。

## 💡 功能

### ⬇️ 下載
- 下載音訊、影片，或對 [1000 多個網站](https://github.com/yt-dlp/yt-dlp/blob/master/supportedsites.md)（包括 bilibili 與 YouTube）執行自訂 yt-dlp 指令
- 從其他 App 分享連結過來，直接在底部卡片下載，不用打開 App
- 快速下載模式，並可在分享選單加入「立即下載」選項
- 播放清單與批次下載：可個別編輯每個項目，或一次修改類型、格式、路徑與檔名範本
- 匯入包含連結、播放清單或搜尋關鍵字的 `.txt` 檔，App 會全部處理
- 下載佇列、依日期時間排程，並可同時下載多個項目
- 暫停／繼續下載，滑動即可重新下載失敗或已取消的項目
- 觀察來源：追蹤播放清單與頻道，有新上傳時自動下載
- 重複檢查；資料取得失敗的項目會保留，之後可以重試

### ✂️ 編輯檔案
- 依時間點或章節剪輯影片，並可將片段合併成一個檔案
- 裁剪影片，或依章節分割成多個檔案
- 移除 SponsorBlock 片段，或標記為章節
- 嵌入字幕、中繼資料、章節與縮圖，或將字幕燒錄進影片
- 完整的音訊與影片中繼資料編輯器
- 搜尋、預覽、調整並嵌入歌詞，或儲存成 `.lrc` 檔
- 可即時預覽的檔名範本

### 🧑‍💻 進階功能
- 內建 bash 終端機，可直接使用 yt-dlp、Python、pip、FFmpeg 等工具
- 支援語法標示的指令範本
- Cookie 支援：透過內建瀏覽器登入（例如 bilibili），即可下載需要帳號的內容，例如 1080P 以上畫質
- 使用內建的 BGUtils 或 NewPipe WebView 自動產生 YouTube PO token
- 自訂 yt-dlp 來源，並自動更新 yt-dlp
- 支援 Intent，可搭配 Tasker 等 App 自動化

### 🎨 App
- Material 3 設計，支援 Material You 主題色
- 無痕模式，不留下歷史紀錄與記錄檔
- 下載記錄、搜尋紀錄與詳細的下載歷史
- 備份與還原

## 🧩 外掛支援

App 可以升級或降級 Python、JS 執行環境（NodeJS、Deno）、FFmpeg 與 Aria2c 等元件。
預設會使用內建版與下載版中較新的那一個。
套件來自 YTDLnis 作者的 [ytdlnis-packages](https://github.com/deniscerri/ytdlnis-packages/)。

## 📲 截圖

截圖取自 YTDLnis。除了名稱之外，biliytdl 的介面相同。

<div>
<img src="fastlane/metadata/android/en-US/images/phoneScreenshots/01.png" width="30%" />
<img src="fastlane/metadata/android/en-US/images/phoneScreenshots/02.png" width="30%" />
<img src="fastlane/metadata/android/en-US/images/phoneScreenshots/03.png" width="30%" />
</div>

## 🛠️ 編譯

### 使用 GitHub Actions
每次推送到 `main` 或 `lang-en-zhtw` 都會自動編譯 APK，也可以在 Actions 頁面手動執行。

若要讓每次編譯都使用同一把金鑰簽章（新版才能直接覆蓋安裝舊版），請到 **Settings → Secrets and variables → Actions** 新增以下 repository secrets：

| Secret | 內容 |
|---|---|
| `BILIYTDL_KEYSTORE_B64` | 金鑰檔案（keystore）的 base64 編碼 |
| `BILIYTDL_KEYSTORE_PASSWORD` | 金鑰庫與金鑰的密碼（金鑰別名：`biliytdl`） |

沒有設定也可以編譯，但會使用臨時金鑰。

### 在本機編譯
需要 JDK 17 與 Android SDK。

```
./gradlew assembleGithubRelease
```

## 🔑 套件名稱

App 的套件名稱是 `com.doomnfg.biliytdl`，其他 App 要與 biliytdl 串接時請使用這個名稱。

## 🤖 透過 Intent 與其他 App 串接

你可以用 Intent 傳送指令給 App，不需手動操作就能開始下載。
可用的參數：

<b>TYPE</b> -> 可設為：audio、video、command <br/>
<b>BACKGROUND</b> -> 可設為：true、false。設為 true 時不會顯示下載卡片，直接在背景下載 <br/>

### 範例：用 Tasker 在背景下載音訊
1. 建立「Send Intent」工作
2. Action：android.intent.action.SEND
3. Cat：Default
4. Mime Type：text/*
5. Extra：android.intent.extra.TEXT:url（把「url」換成影片網址）
6. Extra：TYPE:audio
7. Extra：BACKGROUND:true

## 📄 授權

[GNU GPL v3.0](LICENSE)

biliytdl 是 Denis Çerri 所開發的 [YTDLnis](https://github.com/deniscerri/ytdlnis) 的衍生作品，以 GPLv3 授權。
依照 YTDLnis 的授權聲明，本 App 不使用「YTDLnis」這個名稱。

## 🙏 致謝

- [Denis Çerri](https://github.com/deniscerri) 與 [YTDLnis](https://github.com/deniscerri/ytdlnis) 的所有貢獻者，本 fork 是以他們的成果為基礎。如果覺得好用，歡迎[支持原作者](https://www.buymeacoffee.com/deniscerri)
- [decipher3114](https://github.com/decipher3114) 設計的 App 圖示
- [youtubedl-android](https://github.com/yausername/youtubedl-android) 將 yt-dlp 移植到 Android
- [seal](https://github.com/JunkFood02/Seal) 與 [dvd](https://github.com/yausername/dvd)，YTDLnis 的靈感來源
- [yt-dlp](https://github.com/yt-dlp/yt-dlp) 與其貢獻者，沒有它就不會有這個 App
