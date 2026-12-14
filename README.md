# Piggy Launcher 2 — game launcher & emulator frontend for Windows handheld PCs

**English** · [한국어](#한국어) · [日本語](#日本語)

**Piggy Launcher 2** is a free Windows game launcher and emulator frontend built for handheld gaming PCs (UMPCs) and gamepads. Steam, Epic Games, GOG, STOVE, your own PC games and emulator ROMs live in one console-style library that you can browse with a controller alone.

[**⬇ Download the latest installer (Windows 64-bit)**](https://github.com/ccs21/PiggyLauncher2.0/releases/latest/download/PiggyLauncher-Setup-x64.exe)

[Website](https://piggylauncher2.dothome.co.kr/en.html) · [User manual](https://piggylauncher2.dothome.co.kr/manual-en.html) · [Update history](https://piggylauncher2.dothome.co.kr/updates-en.html) · [All releases](https://github.com/ccs21/PiggyLauncher2.0/releases) · [Report a bug](https://kwtech.co.kr:5443/bug-report)

![Piggy Launcher 2 home screen, default dark theme](images/home-default-dark.jpg)

## Features

- **One library for every store** — Steam, Epic Games, GOG and STOVE games are found automatically; add any other PC game by hand.
- **Emulator frontend** — ROM lists per system with `gamelist.xml` support, artwork and game details.
- **Made for handhelds and gamepads** — every screen works with a controller; game details and per-game launch settings (resolution change, companion apps, batch scripts) in one place.
- **Gets out of the way while you play** — while a game runs, the launcher stays under about 0.1% CPU and 30 MB of memory.
- **Themes** — five built-in layouts (Default dark/light, Slide, Wheel, Arcade), user themes, and a Theme Maker to build your own.
- **Korean, English and Japanese** interface.

| Wheel theme | Arcade theme |
| --- | --- |
| ![Wheel theme](images/theme-wheel.jpg) | ![Arcade theme](images/theme-arcade.jpg) |

## Install and update

1. Download `PiggyLauncher-Setup-x64.exe` from the [latest release](https://github.com/ccs21/PiggyLauncher2.0/releases/latest) and run it (Windows 10/11, 64-bit).
2. The same installer handles new installs and updates. The launcher also checks for new releases itself; if your installed version already matches the published one, run the installer manually.
3. A SHA-256 checksum (`PiggyLauncher-Setup-x64.exe.sha256`) is published with every release.

Upgrading from Piggy Launcher Classic migrates your library and settings. If a ROM folder already has a `gamelist.xml`, you can validate and keep it, or back it up and convert the Classic JSON list to a new XML file. Game and ROM files outside the install folder are never moved. Back up important personal data before updating.

## Piggy Launcher A for Android

The same themes on Android: a free, ad-free home launcher and emulator frontend for phones and retro handhelds.

[![Piggy Launcher A on Android](images/android-wheel.jpg)](https://play.google.com/store/apps/details?id=com.piggylauncher.android)

### Dual screen on the Retroid Pocket Duo Lite

Piggy Launcher A supports the dual screens of the **Retroid Pocket Duo Lite**. The top screen is your game console home, and the lower touch screen shows four pages: game info for the selected game, a system monitor (CPU, GPU, memory, temperature, storage, battery), an app drawer and quick settings. Turn it on in Settings.

| Game info | System monitor |
| --- | --- |
| ![Piggy Launcher A on the Retroid Pocket Duo Lite: game info on the lower screen](images/android-duo-info.jpg) | ![Piggy Launcher A on the Retroid Pocket Duo Lite: system monitor on the lower screen](images/android-duo-monitor.jpg) |

[Get it on Google Play](https://play.google.com/store/apps/details?id=com.piggylauncher.android) · [Android page](https://piggylauncher2.dothome.co.kr/android-en.html)

## Account and support

Google sign-in is used only for the launcher account and supporter check; it is separate from your Steam, Epic Games, GOG or STOVE sign-ins. Support helps with maintenance and server costs: [Ko-fi](https://ko-fi.com/retrogboy). To be recognized as a supporter, use the same email address as your launcher Google account.

## Reporting a problem

On the [bug report page](https://kwtech.co.kr:5443/bug-report), tell us your launcher version, Windows version, the steps to reproduce and a screenshot of the error. Never send passwords or verification codes.

## License

Piggy Launcher 2 is proprietary freeware. This repository hosts the official releases only; it does not publish the source code. The earlier [Piggy Launcher Classic](https://github.com/ccs21/PiggyLauncher) is a separate open-source project. Screenshots show games for illustration only; game artwork and titles belong to their owners and no games are included.

Developer: **RetroGameBoy (돼둥이)**

---

## 한국어

**피기런처2**는 PC 게임과 에뮬레이터 라이브러리를 한곳에서 관리하는 Windows용 무료 게임 런쳐입니다. UMPC와 게임패드 사용 환경에 맞췄습니다.

[**최신 설치 파일 받기**](https://github.com/ccs21/PiggyLauncher2.0/releases/latest/download/PiggyLauncher-Setup-x64.exe) · [홈페이지](https://piggylauncher2.dothome.co.kr/) · [사용 설명서](https://piggylauncher2.dothome.co.kr/manual.html) · [업데이트 이력](https://piggylauncher2.dothome.co.kr/updates.html) · [버그 제보](https://kwtech.co.kr:5443/bug-report)

- Steam, Epic Games, GOG, STOVE 및 직접 설치한 PC 게임을 라이브러리에서 관리
- 에뮬레이터 ROM 목록과 `gamelist.xml` 지원
- UMPC와 게임패드에 맞춘 탐색, 게임 상세 정보 및 실행 설정
- 기본 제공 테마 5종, 사용자 테마 및 테마 메이커
- 한국어, 영어, 일본어 지원

Windows 64비트에서 [최신 릴리즈](https://github.com/ccs21/PiggyLauncher2.0/releases/latest)의 `PiggyLauncher-Setup-x64.exe`를 실행하세요. 신규 설치와 업데이트에 같은 설치 파일을 씁니다. 런처의 업데이트 메뉴로도 새 버전을 받을 수 있고, 설치된 버전이 공개 버전과 같다면 설치 파일을 직접 실행하세요. SHA-256 값은 릴리즈의 `.sha256` 파일에 있습니다.

Classic에서 업그레이드하면 기존 라이브러리와 설정을 옮깁니다. ROM 폴더에 `gamelist.xml`이 있으면 검증해 그대로 쓰거나, 백업 후 Classic JSON 목록을 새 XML로 바꿀지 고를 수 있습니다. 설치 폴더 밖의 게임·ROM 파일은 옮기지 않습니다. 중요한 개인 데이터는 업데이트 전에 따로 백업해 두세요.

안드로이드판 [피기런처A](https://play.google.com/store/apps/details?id=com.piggylauncher.android)도 Google Play에서 무료로 받을 수 있습니다. **레트로이드 포켓 듀오 라이트**의 듀얼스크린을 지원해, 위 화면은 홈, 아래 터치 화면은 게임 정보·시스템 모니터·앱 서랍·퀵 설정 4페이지로 씁니다.

Google 로그인은 런처 계정과 후원자 확인에만 쓰이며 Steam·Epic Games·GOG·STOVE 로그인과는 별개입니다. 후원: [국내](https://smartstore.naver.com/retrogboy/products/11971195682) · [해외](https://ko-fi.com/retrogboy). 후원자 확인에는 런처의 Google 로그인과 같은 이메일을 써 주세요. 버그 제보 때 비밀번호와 인증 코드는 보내지 마세요.

피기런처2는 독점 소프트웨어이며, 이 배포 저장소의 공개가 소스 코드의 오픈소스 공개를 뜻하지는 않습니다.

## 日本語

**Piggy Launcher 2** は、PC ゲームとエミュレーターのライブラリーをまとめて管理する、UMPC（ポータブルゲーミング PC）とゲームパッド向けの無料 Windows ゲームランチャー／エミュレーターフロントエンドです。

[**最新インストーラーをダウンロード**](https://github.com/ccs21/PiggyLauncher2.0/releases/latest/download/PiggyLauncher-Setup-x64.exe) · [公式サイト](https://piggylauncher2.dothome.co.kr/ja.html) · [使い方](https://piggylauncher2.dothome.co.kr/manual-ja.html) · [更新履歴](https://piggylauncher2.dothome.co.kr/updates-ja.html) · [不具合報告](https://kwtech.co.kr:5443/bug-report)

- Steam・Epic Games・GOG・STOVE・手動登録した PC ゲームをひとつのライブラリーに
- エミュレーターの ROM 一覧と `gamelist.xml` に対応
- UMPC とゲームパッドに合わせた操作、ゲーム詳細と起動設定
- 標準テーマ 5 種、ユーザーテーマ、テーマメーカー
- 日本語・韓国語・英語に対応

Windows 64 ビットで[最新リリース](https://github.com/ccs21/PiggyLauncher2.0/releases/latest)の `PiggyLauncher-Setup-x64.exe` を実行してください。新規インストールと更新は同じインストーラーです。ランチャーからも新しいバージョンを確認できますが、表示上のバージョンが公開版と同じ場合はインストーラーを直接実行してください。SHA-256 チェックサムも同じリリースに掲載しています。

Classic から更新するとライブラリーと設定を移行します。ROM フォルダーに既存の `gamelist.xml` がある場合、検証してそのまま使うか、バックアップして Classic の JSON 一覧を新しい XML に変換するか選べます。更新前に重要な個人データを別途バックアップしてください。

Android 版の [Piggy Launcher A](https://play.google.com/store/apps/details?id=com.piggylauncher.android) も Google Play で無料配信中です。**Retroid Pocket Duo Lite** のデュアルスクリーンに対応し、上画面はホーム、下のタッチ画面はゲーム情報・システムモニター・アプリドロワー・クイック設定の 4 ページとして使えます。

Google ログインはランチャーのアカウントと支援者確認にのみ使い、Steam などのログインとは別です。支援: [Ko-fi](https://ko-fi.com/retrogboy)。不具合報告にパスワードや認証コードは送らないでください。

Piggy Launcher 2 はプロプライエタリソフトウェアです。この配布リポジトリではソースコードをオープンソースとして公開していません。
