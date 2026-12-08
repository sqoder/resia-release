# Resia Privacy Policy / Resia 隐私政策

Last updated / 最后更新：2026-12-08

---

## 中文说明

Resia 是一款本地优先（Offline-First）的 macOS 原生生产力工具，不收集用户行为遥测、不上传分析日志，也不设自有云端账号或后台服务器。

### 1. 本地处理的数据与工作区
- **截图、录屏、OCR、剪贴板历史、生词本与便签**：默认全部在您的 Mac 本机完成处理与存储，绝不静默上传。
- **文稿目录工作区（需引导确认）**：首次启动引导确认或由您主动选择目录后，Resia 才会在 `~/Documents/Resia`（或您指定的目录）下创建并读写笔记、截图、录屏等工作区数据。
- **可选项目符号提取（默认关闭）**：启用后仅在本地扫描当前工作区代码标识符以提升语音专有词识别准确度。
- **应用内密钥存储**：您配置的第三方服务 API Key 加密保存于 macOS 系统钥匙串（Login Keychain）。
- **本地性能与诊断记录**：系统级 MetricKit 性能与崩溃诊断仅保存在本机 `~/Library/Application Support/Resia/Diagnostics`，绝不自动上传；仅当您手动点击「导出诊断包」时生成本地 `.zip` 压缩包，且自动排除 `.debug` 级日志并对授权令牌/密钥/Cookie 脱敏。

### 2. 系统权限与默认关闭组件
- **首次启动引导与全局快捷键（需用户同意）**：注册全局快捷键（`⌃⌥⌘` 系列）前会在首次启动引导中征求您的确认；未同意前不会静默劫持系统快捷键。
- **屏幕录制**：仅在您主动触发截图、长截图、录屏或屏幕取词翻译时采集指定屏幕画面。
- **麦克风与语音识别**：仅在您启用语音听写或录屏麦克风收录时采集音频。
- **摄像头（录屏画中画）**：仅在您主动开启录屏摄像头画中画浮窗时采集摄像头画面，画面仅用于本机录制与预览，绝不上传。
- **系统与应用音频捕获（Per-App Audio Capture）**：仅在您使用刘海混音器独立调节应用音量或录屏收录系统音频时捕获本机音频流，全程仅在本机处理，绝不上传。
- **蓝牙（设备连接提示）**：仅在本机读取已连接蓝牙音频设备的名称与电量以在顶部灵动岛展示连接提示，不向外部服务器发送任何蓝牙设备标识。
- **辅助功能**：仅用于全局快捷键响应、长截图滚动及语音听写结果回填。
- **自动化控制（预检权限）**：Resia 仅以非弹窗方式预检 Apple Music 与 Spotify 的自动化授权状态；仅当您已授权或主动点击播放控制时才会发送 Apple 事件。
- **默认关闭的灵动岛组件（天气、日历、计时器、健康提醒）**：上述组件出厂默认关闭。未手动开启前不会访问日历、位置或向任何天气服务发起网络请求；开启后，日历与位置仅用于顶部胶囊展示，未授权位置时仅在本机按系统时区推断城市坐标兜底（不使用 `ipapi.co`）。

### 3. 可选第三方网络服务（均由用户主动触发或显式开启）
- **翻译与云端语音（BYOK）**：仅当您主动启用并填写 Google Cloud Translation、DeepL、百度翻译、网易有道或 OpenAI 兼容接口的 API Key，并在首次使用弹窗中明确点击同意后，对应选中文本或音频片段才会直连您选定的服务商。
- **歌词查询**：在顶部灵动岛媒体播放器展示歌词时，会仅使用曲名、歌手与时长向公开歌词接口 **LRCLIB**（`lrclib.net`）、**网易云音乐**（`music.163.com`）与 **酷狗歌词**（`lyrics.kugou.com`）查询匹配歌词，不发送账号登录信息或个人标识。
- **本地 AI 额度监控（各服务商默认关闭，需显式开启）**：AI 额度模块中的全部服务商（Claude Code、Codex、Cursor、Antigravity/Gemini）出厂默认关闭。仅当您针对特定服务商明确手动授权开启后，Resia 才会读取本机对应工具的凭证文件或钥匙串条目，并直连该服务商官方接口查询您的剩余额度；凭证绝不会发送至 Resia 或任何第三方。
- **天气预报**：仅当您主动开启天气组件时，才会向 [Open-Meteo](https://open-meteo.com) 请求天气预报数据。
- **专辑封面补全**：播放音乐且播放器未直接提供封面图片时，会向 Apple iTunes Search API 查询公开的专辑封面。
- **手动版本检查**：仅当您主动点击「检查更新…」时，向 GitHub Releases（`https://api.github.com/repos/sqoder/resia-release/releases/latest`）查询最新公开版本号，不上传任何设备标识或个人数据。

---

## English

Resia is an offline-first native macOS productivity workstation. It collects **zero telemetry, analytics, or crash reports** and operates without proprietary cloud accounts or backend servers.

### 1. Local-Only Data Processing & Workspace
- **Screenshots, recordings, OCR text, clipboard history, vocabulary, and notes** are processed and stored locally on your Mac by default and never uploaded silently.
- **Documents Folder Workspace (Consent-Gated)**: Resia only creates and accesses `~/Documents/Resia` (or a custom workspace folder you select) after you confirm it during onboarding or explicitly save/open workspace data.
- **Optional Project Symbol Extraction (Off by Default)**: When enabled, scans local workspace identifiers purely on-device to improve dictation accuracy.
- **API Credentials**: Any third-party API keys you enter are stored in the macOS Login Keychain.
- **Local Diagnostics**: System MetricKit performance and crash metrics are stored strictly locally under `~/Library/Application Support/Resia/Diagnostics` and never uploaded automatically; a local `.zip` diagnostic bundle is generated only when you explicitly click "Export Diagnostics", excluding `.debug`-level logs and redacting credential tokens, API keys, and cookies.

### 2. macOS Permissions & Default-OFF Features
- **First-Launch Onboarding & Global Shortcuts (Consent-Gated)**: Resia asks for your consent in the first-launch onboarding window before registering global shortcuts (`⌃⌥⌘` series).
- **Screen Recording**: Used strictly when you initiate capture, scrolling capture, recording, or screen OCR translation.
- **Microphone & Speech Recognition**: Used strictly when you trigger voice dictation or enable microphone recording.
- **Camera (Picture-in-Picture)**: Used strictly when you enable the camera PiP overlay during screen recording; video stays on-device and is never uploaded.
- **System / Per-App Audio Capture**: Used strictly when you adjust per-app volumes in the Notch Audio Mixer or capture system audio during screen recording; audio is processed locally on-device and never uploaded.
- **Bluetooth (Device Alerts)**: Used strictly on-device to read connected Bluetooth audio device names and battery levels for Dynamic Island connection alerts; no Bluetooth identifiers are sent off-device.
- **Accessibility**: Used for global hotkeys, scrolling capture automation, and cursor text insertion.
- **Automation (Pre-Checked)**: Resia passively pre-checks Automation permission without prompting on cold launch and only sends Apple Events to Apple Music or Spotify when authorized or triggered by explicit playback controls.
- **Default-OFF Dynamic Island Widgets (Weather, Calendar, Timer, Health Reminder)**: These widgets are disabled by default. No calendar, location, or weather network requests occur unless you explicitly enable them; when Weather is enabled, CoreLocation is used only if authorized and otherwise falls back to local system timezone city coordinates on-device (without calling `ipapi.co`).

### 3. Optional External Services (User-Initiated or Explicit Opt-In Only)
- **Translation & Cloud Speech (BYOK)**: Only when you explicitly configure your own API key (Google Cloud Translation, DeepL, Baidu, Youdao, or OpenAI-compatible endpoints) and confirm the explicit first-use consent prompt are selected text or audio clips sent directly to that chosen provider.
- **Lyrics Lookup**: When displaying lyrics in the Dynamic Island media player, Resia queries public lyrics endpoints — **LRCLIB** (`lrclib.net`), **NetEase Cloud Music** (`music.163.com`), and **Kugou** (`lyrics.kugou.com`) — using only track title, artist, and duration, without account credentials or personal identifiers.
- **Optional Local AI Quota Checking (Off by Default)**: Disabled by default for every provider (Claude Code, Codex, Cursor, and Antigravity/Gemini). Only when you explicitly opt in for a specific provider inside the AI Quota module does Resia read that tool's local credential file or Keychain item on your Mac to query its own usage/quota endpoint directly on your behalf; credentials are never sent to Resia or any unrelated third party.
- **Weather Widget**: Queries [Open-Meteo](https://open-meteo.com) only when the Weather widget is enabled.
- **Album Artwork Lookup**: Queries Apple's public iTunes Search API when a supported media player does not supply artwork directly.
- **Manual Update Check**: Queries GitHub Releases (`https://api.github.com/repos/sqoder/resia-release/releases/latest`) only when you explicitly click "Check for Updates…", without sending device identifiers or user data.
