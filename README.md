# AI-DesktopPet — Android 悬浮桌宠助手

> [!WARNING]
> **开发中（WIP）｜尚未完成 API 联调，不建议作为稳定版本使用。**
> 本仓库是 [Stradust / Stardust](https://github.com/SGJ-bb/Stardust) 的非官方 Fork，并非原作者发布的版本。当前公开状态源于 GitHub 对公开 Fork 的可见性限制，不代表项目已正式发布。

## 当前开发进度（2026-12-21）

本项目旨在打造轻量化、支持自定义 API 的 Android 悬浮桌宠助手，专注于日常问答、自定义外观、屏幕感知与辅助操作。当前主要进行 Android 端轻量化和 API 兼容性改造。实际开发位于 `dev/api-compatibility` 分支，main 尚未合并这些代码。

- 已完成：移除本地首次启动激活短语要求，简化引导流程，默认关闭部分非必要功能。
- 已完成：增加 API 地址处理及 HTTP 错误诊断，初步接入 Responses 和 Anthropic Messages 非流式文本请求。
- 已验证：开发分支 GitHub Actions 构建成功，Debug APK 已安装并进行了连接测试。
- 尚未完成：稳定的端到端 AI 对话、Responses 流式解析及全面兼容性验证。

### 已知 API 问题

| 服务 | 实测结果 | 当前状态 |
| --- | --- | --- |
| AgentRouter | HTTP 401 / unauthorized_client_error | 服务端拒绝客户端授权；不尝试绕过平台限制 |
| OpenMinds | HTTP 400 / stream_required | 服务端要求流式请求；待实现 Responses SSE 解析 |
| 智谱 AI | HTTP 401 / 令牌已过期或验证不正确 | 认证失败，尚未独立确认密钥与客户端认证逻辑 |

上述结果仅代表当前测试环境，不意味着所有账号或模型均不可用。构建成功不代表 API 已可正常使用。

### 后续计划

- [ ] 完善 Responses 流式请求、SSE 事件解析及连接测试。
- [ ] 排查智谱认证问题，验证实际对话及错误处理。
- [ ] 验证悬浮窗、资源占用及其他功能兼容性。
- [ ] 精简与实用助手定位无关的社交、虚拟世界及情感互动功能（尚未实施）。
- [ ] 核实上游及第三方素材授权后，再考虑正式发布。

请勿将 API Key 提交到仓库或公开日志中。

---

## 项目结构与构建

- `android/`：Android 客户端，Kotlin、Material Design 3、OkHttp、Live2D WebView。
- `stradust-pc/`、`stradust-ios/`、`backend/`：保留的上游模块，不属于当前改造重点。
- Android 构建环境：JDK 17、Android SDK 34、Gradle 8.14。
- 开发分支通过 GitHub Actions 构建 Debug APK；测试产物不是正式发行版。

## 上游来源与致谢

本项目基于 [SGJ-bb/Stardust](https://github.com/SGJ-bb/Stardust)（Stradust Team）进行非官方修改，感谢原作者及贡献者。完整上游功能介绍请参阅原仓库 README。本项目的产品定位调整目前仅体现在文档中，相关原有功能仍可能存在于源码及 APK 中。

## 许可证

上游 README 声明项目代码采用 MIT License，Live2D SDK 采用 Live2D Proprietary Software License，第三方库遵循各自协议。具体授权及素材再分发条件仍需核实；本说明不构成新的授权声明。
