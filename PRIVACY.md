# Resia Privacy Policy / Resia 隐私政策

Last updated / 最后更新：2026-12-10

---

## 中文说明

Resia 是一款本地优先（Offline-First）的 macOS 原生生产力工具，不收集用户行为遥测、不上传分析日志，也不设自有云端账号或后台服务器。

### 1. 本地处理的数据与工作区
- **截图、录屏、OCR、剪贴板历史、生词本与便签**：默认全部在您的 Mac 本机完成处理与存储，绝不静默上传。
- **文稿目录工作区（需引导确认）**：首次启动引导确认或由您主动选择目录后，Resia 才会在 `~/Documents/Resia`（或您指定的目录）下创建并读写笔记、截图、录屏等工作区数据。
- **剪贴板历史隔离存储**：剪贴板历史与图片缓存仅保存在本机应用支持目录 `~/Library/Application Support/com.sqoder.resia.native/Clipboard`（非文稿目录、不参与 iCloud 文稿同步并排除备份与 Spotlight 索引），自动跳过密码管理器及含隐私标记的剪贴板条目。
- **可选项目符号提取（默认关闭）**：启用后仅在本地扫描当前工作区代码标识符以提升语音专有词识别准确度。
- **应用内密钥存储**：您配置的第三方服务 API Key 加密保存于 macOS 系统钥匙串（Login Keychain）。
- **本地性能与诊断记录**：系统级 MetricKit 性能与崩溃诊断仅保存在本机 `~/Library/Application Support/com.sqoder.resia.native/Diagnostics`，绝不自动上传；仅当您手动点击「导出诊断包」时生成本地 `.zip` 压缩包，且自动排除 `.debug` 级日志并对授权令牌、API Key、Cookie、URL 凭证及用户路径脱敏。

### 2. 系统权限与默认关闭组件
- **首次启动引导与全局快捷键（需用户同意）**：注册全局快捷键（`⌃⌥⌘` 系列）前会在首次启动引导中征求您的确认；未同意前不会静默劫持系统快捷键。
- **屏幕录制**：仅在您主动触发截图、长截图、录屏或屏幕取词翻译时采集指定屏幕画面。
- **麦克风与语音识别**：仅在您启用语音听写或录屏麦克风收录时采集音频。系统语音听写在设备支持时强制启用端侧离线识别。
- **摄像头（录屏画中画）**：仅在您主动开启录屏摄像头画中画浮窗时采集摄像头画面，画面仅用于本机录制与预览，绝不上传。
- **系统与应用音频捕获（Per-App Audio Capture）**：仅在您使用刘海混音器独立调节应用音量或录屏收录系统音频时捕获本机音频流，全程仅在本机处理，绝不上传。
- **蓝牙（外设连接与电量提示）**：在完成首次启动引导后，仅在本机通过 IOBluetooth / HID 读取已连接蓝牙外设（包括音频设备、键盘、鼠标、触控板与手柄等）的名称与电量，用于在顶部灵动岛展示连接提示，绝不向外部服务器发送任何蓝牙设备标识。
- **辅助功能**：仅用于全局快捷键响应、长截图滚动及语音听写结果回填（并自动拒绝向密码框安全输入域粘贴）。
- **自动化控制（预检权限）**：Resia 仅以非弹窗方式预检 Apple Music 与 Spotify 的自动化授权状态；仅当您已授权或主动点击播放控制时才会发送 Apple 事件。
- **默认关闭的灵动岛组件（天气、日历、计时器、健康提醒）**：上述组件出厂默认关闭。未手动开启前不会访问日历、位置或向任何天气服务发起网络请求；开启后，日历事件仅在刘海中展示。任务单独申请系统提醒事项权限，添加和勾选会写入系统提醒事项，并沿用系统账户的同步设置。Resia 不会将日程或任务上传至自有服务器。位置坐标在请求天气前会截断至小数点后两位（约城市级精度），未授权位置时仅在本机按系统时区推断城市坐标兜底（不使用 `ipapi.co`）。

### 3. 可选第三方网络服务（均由用户主动触发或显式开启）
- **翻译与云端语音（BYOK）**：仅当您主动启用并填写 **DeepSeek**、**阿里云百炼（Alibaba Cloud Bailian）**、**Google Gemini**、**OpenAI** 或 **自定义 OpenAI 兼容端点（Custom）** 的 API Key，并在首次使用弹窗中明确点击同意后，对应选中文本、截屏识别文本或音频片段才会通过 HTTPS 直连您选定的服务商。
- **设置页模型列表探测（需先同意云端数据授权）**：仅在您已同意云端数据授权并确认/失焦 API 配置后，设置页才会向所选 BYOK 服务商发起 `/models` 查询以刷新可用模型列表。
- **歌词查询（仅展示歌词时触发）**：仅当顶部灵动岛媒体播放器开启或展示歌词时，才会使用曲名、歌手与时长向公开歌词接口 **LRCLIB**（`lrclib.net`）、**网易云音乐**（`music.163.com`）与 **酷狗歌词**（`lyrics.kugou.com`）查询匹配歌词，不发送账号登录信息或个人标识。
- **专辑封面补全**：播放音乐且播放器未直接提供封面图片时，会向 Apple iTunes Search API 查询公开专辑封面，并仅通过 HTTPS 从白名单音乐 CDN 下载封面图片。
- **本地 AI 额度与会话进度监控（各服务商默认关闭，需显式开启）**：AI 额度与进度模块中的全部服务商（Claude Code、Codex、Cursor、Antigravity/Gemini）出厂默认关闭。仅当您针对特定服务商明确手动授权开启后，Resia 才会：
  1. 读取本机对应工具的已披露凭证文件（或经您触发的 Claude 钥匙串条目），直连该服务商官方接口查询剩余额度（凭证绝不发送至 Resia 或任何无关第三方）；
  2. 仅在本机读取对应工具的近期会话日志（`~/.claude/projects`、`~/.codex/sessions`、`~/.cursor/projects`、`~/.gemini/antigravity/brain`、`~/.gemini/antigravity-cli/brain`）以在刘海展示实时任务进度，并在 Codex 在线额度不可用时展示最近的额度记录。会话内容不会上传。
- **天气预报**：仅当您主动开启天气组件时，才会向 [Open-Meteo](https://open-meteo.com) 发送截断至 2 位小数的城市级坐标以请求天气预报数据。
- **手动版本检查**：仅当您主动点击「检查更新…」时，向 GitHub Releases（`https://api.github.com/repos/sqoder/resia-release/releases/latest`）查询最新公开版本号，不上传任何设备标识或个人数据。

---

## English

Resia is an offline-first native macOS productivity workstation. It collects **zero telemetry, analytics, or crash reports** and operates without proprietary cloud accounts or backend servers.

### 1. Local-Only Data Processing & Workspace
- **Screenshots, recordings, OCR text, clipboard history, vocabulary, and notes** are processed and stored locally on your Mac by default and never uploaded silently.
- **Documents Folder Workspace (Consent-Gated)**: Resia only creates and accesses `~/Documents/Resia` (or a custom workspace folder you select) after you confirm it during onboarding or explicitly save/open workspace data.
- **Isolated Clipboard History Storage**: Clipboard history and image caches are stored strictly locally under `~/Library/Application Support/com.sqoder.resia.native/Clipboard` (outside `~/Documents`, excluded from iCloud Documents sync, backups, and Spotlight indexing), automatically skipping password managers and concealed/transient pasteboard entries.
- **Optional Project Symbol Extraction (Off by Default)**: When enabled, scans local workspace identifiers purely on-device to improve dictation accuracy.
- **API Credentials**: Any third-party API keys you enter are stored in the macOS Login Keychain.
- **Local Diagnostics**: System MetricKit performance and crash metrics are stored strictly locally under `~/Library/Application Support/com.sqoder.resia.native/Diagnostics` and never uploaded automatically; a local `.zip` diagnostic bundle is generated only when you explicitly click "Export Diagnostics", excluding `.debug`-level logs and redacting credential tokens, API keys, cookies, URL credentials, and user home paths.

### 2. macOS Permissions & Default-OFF Features
- **First-Launch Onboarding & Global Shortcuts (Consent-Gated)**: Resia asks for your consent in the first-launch onboarding window before registering global shortcuts (`⌃⌥⌘` series).
- **Screen Recording**: Used strictly when you initiate capture, scrolling capture, recording, or screen OCR translation.
- **Microphone & Speech Recognition**: Used strictly when you trigger voice dictation or enable microphone recording. System speech recognition enforces on-device offline recognition whenever supported by the Mac.
- **Camera (Picture-in-Picture)**: Used strictly when you enable the camera PiP overlay during screen recording; video stays on-device and is never uploaded.
- **System / Per-App Audio Capture**: Used strictly when you adjust per-app volumes in the Notch Audio Mixer or capture system audio during screen recording; audio is processed locally on-device and never uploaded.
- **Bluetooth (Peripheral Alerts)**: After onboarding completes, used strictly on-device via IOBluetooth / HID to read connected Bluetooth peripheral names and battery levels (audio devices, keyboards, mice, trackpads, and controllers) for Dynamic Island connection alerts; no Bluetooth identifiers are sent off-device.
- **Accessibility**: Used for global hotkeys, scrolling capture automation, and cursor text insertion (explicitly refusing secure password text fields).
- **Automation (Pre-Checked)**: Resia passively pre-checks Automation permission without prompting on cold launch and only sends Apple Events to Apple Music or Spotify when authorized or triggered by explicit playback controls.
- **Default-OFF Dynamic Island Widgets (Weather, Calendar, Timer, Health Reminder)**: These widgets are disabled by default. No calendar, location, or weather network requests occur unless you explicitly enable them; calendar events are displayed in the island. Tasks require separate Reminders permission. Adding or completing tasks updates Apple Reminders and follows your account’s sync settings. Resia does not upload events or tasks to its own servers. When Weather is enabled, CoreLocation coordinates are rounded to 2 decimal places (~1 km city precision) if authorized, and otherwise fall back to local system timezone city coordinates on-device (without calling `ipapi.co`).

### 3. Optional External Services (User-Initiated or Explicit Opt-In Only)
- **Translation & Cloud Speech (BYOK)**: Only when you explicitly configure your own API key for **DeepSeek**, **Alibaba Cloud Bailian**, **Google Gemini**, **OpenAI**, or a **Custom** OpenAI-compatible endpoint and confirm the explicit first-use consent prompt are selected text, OCR text, or audio clips sent directly over HTTPS to that chosen provider.
- **Settings Model Discovery (`/models`, Consent-Gated)**: Only after you have granted cloud data consent and committed/blurred your BYOK configuration does Settings query `/models` on your chosen provider to populate available model IDs.
- **Lyrics Lookup (Only When Lyrics Are Shown)**: Only when lyrics display is enabled or active in the Dynamic Island media player does Resia query public lyrics endpoints — **LRCLIB** (`lrclib.net`), **NetEase Cloud Music** (`music.163.com`), and **Kugou** (`lyrics.kugou.com`) — using only track title, artist, and duration, without account credentials or personal identifiers.
- **Album Artwork Lookup**: Queries Apple's public iTunes Search API when a supported media player does not supply artwork directly, downloading artwork strictly over HTTPS from allowlisted music CDNs.
- **Optional Local AI Quota & Session Progress Monitor (Off by Default)**: Disabled by default for every provider (Claude Code, Codex, Cursor, and Antigravity/Gemini). Only when you explicitly opt in for a specific provider inside the AI Quota module does Resia:
  1. Read that tool's disclosed local credential file (or explicitly triggered Claude Keychain item) on your Mac to query its official usage/quota endpoint directly on your behalf; credentials are never sent to Resia or any unrelated third party;
  2. Tail that tool's recent local session transcripts (`~/.claude/projects`, `~/.codex/sessions`, `~/.cursor/projects`, `~/.gemini/antigravity/brain`, `~/.gemini/antigravity-cli/brain`) strictly on-device to show live task progress in the Dynamic Island and the latest recorded Codex usage when live usage is unavailable. Transcript contents are never uploaded.
- **Weather Widget**: Queries [Open-Meteo](https://open-meteo.com) with 2-decimal rounded coordinates only when the Weather widget is enabled.
- **Manual Update Check**: Queries GitHub Releases (`https://api.github.com/repos/sqoder/resia-release/releases/latest`) only when you explicitly click "Check for Updates…", without sending device identifiers or user data.
