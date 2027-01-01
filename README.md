# Croodenater Video ダウンロード / Download

[日本語](#日本語) / [English](#english)

## 日本語

動画編集ソフト「コーディネーター（Croodenater Video）」のダウンロード場所です。
Mac・Windows・Linuxに対応しています。

### ダウンロード（最新版 1.4.3）

お使いのOSに合ったファイルをクリックすると、そのままダウンロードできます。GitHubのアカウントは要りません。

| OS | ファイル |
| --- | --- |
| Mac（Apple Silicon） | [CroodenaterVideo-1.4.3.dmg](https://github.com/yotuqu/croodenater-video-updates/releases/download/mac-arm64/CroodenaterVideo-1.4.3.dmg) |
| Windows（x64） | [CroodenaterVideo-windows-x64-1.4.3.exe](https://github.com/yotuqu/croodenater-video-updates/releases/download/windows-x64/CroodenaterVideo-windows-x64-1.4.3.exe) |
| Linux（x86_64） | [CroodenaterVideo-linux-x86_64-1.4.3.tar.gz](https://github.com/yotuqu/croodenater-video-updates/releases/download/linux-x64/CroodenaterVideo-linux-x86_64-1.4.3.tar.gz) |

- **Mac版はmacOS 26以降に対応しています。** DMGを開き、Croodenater Videoを「アプリケーション」フォルダへ移動してください。公証を受けていないため、初回起動時にmacOSに止められることがあります。その場合は、次のどちらかの方法で開けます。

  **ターミナルで開く方法**

  ターミナルを開き、次のコマンドを貼り付けてReturnキーを押してください。その後、「アプリケーション」フォルダからCroodenater Videoを開いてください。

  ```sh
  xattr -dr com.apple.quarantine "/Applications/Croodenater Video.app"
  ```

  **システム設定から開く方法**

  一度アプリを開こうとして警告を閉じ、「システム設定」→「プライバシーとセキュリティ」の下の方にある「このまま開く」を押し、確認画面で「開く」を選びます。

  上記の操作は、このGitHubリポジトリまたは公式BOOTHページから入手した、信頼できるファイルに対してのみ行ってください。Mac全体のセキュリティ設定を無効にする必要はありません。

- Linux版は、ダウンロードしたファイルを展開し、出てきた「.AppImage」をダブルクリックすると起動します。
- Windows 10は動作未確認です（公式の動作環境はWindows 11 x64）。

### 使い方・更新内容

- [使い方ガイド](https://yotuqu.github.io/croodenater-video-manual/)
- [1.4.3 の新機能](https://yotuqu.github.io/croodenater-video-manual/whats-new.html)

### プラグインを作る人向け

[CroodenaterVideo-PluginSDK-2.1.1.zip](https://github.com/yotuqu/croodenater-video-updates/releases/download/plugin-sdk-2.1.1/CroodenaterVideo-PluginSDK-2.1.1.zip)（プラグイン開発キット 2.1.1、Croodenater Video 1.4.3以降）。本体のソースコードが無くても、C / C++ / Objective-C / Rust でプラグインを作れます。説明は中の README.md にあります。

### BOOTHでも配布しています

説明や更新内容はBOOTHの商品ページにまとめています。支援版（¥300、中身は無料版と同じ）もあります。

- [動画編集ソフト コーディネーター（Croodenater Video）― Mac・Windows・Linux対応](https://yotuqu.booth.pm/items/9065986)

### このリポジトリについて

このリポジトリは、アプリ内の自動更新で使うファイルの置き場も兼ねています。
Releasesにある差分ファイル（.delta）や更新情報（appcast.xml / latest.json）は自動更新用なので、手でダウンロードする必要はありません。

## English

This is the download page for Croodenater Video, a video editor for Mac, Windows, and Linux.

### Download (latest version: 1.4.3)

Click the file for your OS to download it directly. No GitHub account is needed.

| OS | File |
| --- | --- |
| Mac (Apple Silicon) | [CroodenaterVideo-1.4.3.dmg](https://github.com/yotuqu/croodenater-video-updates/releases/download/mac-arm64/CroodenaterVideo-1.4.3.dmg) |
| Windows (x64) | [CroodenaterVideo-windows-x64-1.4.3.exe](https://github.com/yotuqu/croodenater-video-updates/releases/download/windows-x64/CroodenaterVideo-windows-x64-1.4.3.exe) |
| Linux (x86_64) | [CroodenaterVideo-linux-x86_64-1.4.3.tar.gz](https://github.com/yotuqu/croodenater-video-updates/releases/download/linux-x64/CroodenaterVideo-linux-x86_64-1.4.3.tar.gz) |

- **The Mac version requires macOS 26 or later.** Open the DMG and drag Croodenater Video into your Applications folder. Because the app is not notarized, macOS may block it on first launch. If that happens, you can use either of the following methods.

  **Using Terminal**

  Open Terminal, paste the command below, and press Return. Then open Croodenater Video from your Applications folder.

  ```sh
  xattr -dr com.apple.quarantine "/Applications/Croodenater Video.app"
  ```

  **Using System Settings**

  Try opening the app, dismiss the warning, then go to System Settings > Privacy & Security, scroll down, and click "Open Anyway". Confirm by choosing "Open".

  Only use these methods for trusted files obtained from this GitHub repository or the official BOOTH page. You do not need to disable your Mac's system-wide security settings.

- For Linux, extract the downloaded file, then double-click the .AppImage file inside to start the app.
- Windows 10 has not been tested. The supported environment is Windows 11 (x64).

### Guide and release notes

- [User guide](https://yotuqu.github.io/croodenater-video-manual/en/)
- [What’s new in 1.4.3](https://yotuqu.github.io/croodenater-video-manual/en/whats-new.html)

### For plugin developers

[CroodenaterVideo-PluginSDK-2.1.1.zip](https://github.com/yotuqu/croodenater-video-updates/releases/download/plugin-sdk-2.1.1/CroodenaterVideo-PluginSDK-2.1.1.zip) (Plugin SDK 2.1.1, for Croodenater Video 1.4.3 or later). Build plugins in C, C++, Objective-C or Rust without the app source code. The README.md inside is in Japanese.

### Also available on BOOTH

The product page on BOOTH has the full description and update notes (in Japanese). There is also a supporter edition for ¥300; it contains the same files as the free edition.

- [Croodenater Video on BOOTH](https://yotuqu.booth.pm/items/9065986)

### About this repository

This repository also hosts the files used by the app's built-in updater.
The delta files (.delta) and update metadata (appcast.xml / latest.json) in Releases are for automatic updates, so there is no need to download them by hand.
