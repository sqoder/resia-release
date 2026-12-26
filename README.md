# Resia for macOS — Official Releases

本仓库用于分发 Resia macOS 安装包、更新清单与公开静态官网，不包含源码。

- **在线官网与交互演示**：https://sqoder.github.io/resia-release/
- **问题反馈与建议**：[GitHub Issues](https://github.com/sqoder/resia-release/issues)

## 系统要求
- **芯片架构**：Apple Silicon（`arm64` / M1 及以上，暂不支持 Intel Mac）
- **操作系统**：macOS 15.0 及以上

## 下载安装
前往 [Releases](https://github.com/sqoder/resia-release/releases/latest) 下载最新版 `.dmg`，打开后将 `Resia.app` 拖入「应用程序（Applications）」文件夹。

> **关于首次打开提示**：若当前版本标注为未公证测试包（ad-hoc 签名），首次拖入 `/Applications` 后如遇 macOS 提示“已损坏”或“无法验证开发者”，请在终端运行一次以下命令后重新打开：
> ```bash
> xattr -cr /Applications/Resia.app
> ```

## 隐私与开源许可
- [隐私政策](PRIVACY.md)
- [第三方开源声明](THIRD_PARTY_NOTICES.md)
