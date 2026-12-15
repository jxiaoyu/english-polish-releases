# English Polish · Public Beta

[Website / 官网](https://english-polish.pages.dev/) · [Downloads / 下载](https://github.com/jxiaoyu/english-polish-releases/releases/latest) · [Feedback / 反馈](https://github.com/jxiaoyu/english-polish-releases/issues)

Native Mac menu bar app. Polish English, translate Chinese or mixed text, review changes, and replace text in place. This release adds manual update checks and targets macOS 13+ on Apple Silicon. Free beta, bring your own Gemini API key. [Check availability](https://ai.google.dev/gemini-api/docs/available-regions). Google usage charges may apply.

**This beta is ad-hoc signed and has not been notarized by Apple.** Use only the official downloads above. Compare the file's SHA-256 with SHA256SUMS using `shasum -a 256 <filename>`. A matching hash alone does not establish trust.

1. Open the DMG and drag EnglishPolish to Applications. Alternatively, extract the ZIP and move the app there. Quit any old copy first.
2. Launch from Applications. If macOS cannot verify the developer, review [Apple’s instructions](https://support.apple.com/en-us/102445). Proceed only if you trust the source. Stop if macOS reports malware or damage.
3. In the menu bar, open Settings, enter your own Gemini key and save. Grant Accessibility in System Settings → Privacy & Security so the app can read and replace text. Updates may require permission again.
4. Select a sample sentence in TextEdit, press Option + P. Return replaces, Command + Return copies, Esc cancels. Use Check for Updates… to check GitHub manually.

**Privacy** · Selected or automatically captured text is sent to Google Gemini. Your key is stored in a local config file, not Keychain. The Markdown mistake journal is enabled by default and may save original text in Documents. Disable it in Settings before use if needed. Avoid sensitive text. Never post keys, logs or private text in public issues.

## 中文安装指南

免费测试版，面向 Apple Silicon，构建目标为 macOS 13 及以上。需自备可用的 Gemini API Key，Google 可能收费。新增菜单栏手动检查更新。

**仅做了临时签名，未经 Apple 公证。** 请从上方官方发布页下载，按上方命令对照 SHA256SUMS 校验。校验值相同不等于来源可信。

1. 退出旧版，打开 DMG，把 EnglishPolish 拖到 Applications。也可解压 ZIP 后拖入应用程序。
2. 从应用程序打开。如果系统无法验证开发者，先阅读 [Apple 官方说明](https://support.apple.com/zh-cn/102445)。仅当你确认来源可信时，在系统设置 → 隐私与安全性中选择「仍要打开」。如果系统报告恶意软件或文件损坏，请停止安装。
3. 在菜单栏 Settings 填入自己的 Gemini Key 并保存。前往系统设置 → 隐私与安全性 → 辅助功能授权，更新后可能需要重新授权。
4. 在文本编辑中选中一句示例文字，按 ⌥P，回车替换、⌘↩ 复制、Esc 取消。菜单栏 Check for Updates… 可手动查询 GitHub。

**隐私**　选中或自动获取的文字会发送给 Google Gemini。Key 存在本机配置文件，未使用钥匙串。默认会在文稿目录保存 Markdown 错题记录，可能包含原文，可在设置中关闭。请勿处理敏感内容。公开反馈请只提供系统版本、使用的应用、复现步骤和脱敏示例。
