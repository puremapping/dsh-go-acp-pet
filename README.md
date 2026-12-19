# dsh-go-acp-pet

[ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) 的 fork：让**外部 ACP agent**（Claude Code / Codex / 自定义 ACP，如 Hermes）的会话状态驱动 dsh-go 的状态宠物。

官方 2.1.1 里宠物只反映 DSH 原生引擎的会话——agent 页的 `PetStage` 明确写着 "It follows no conversation here"。本 fork 接上了这条线：外部 agent 干活时，桌上的宠物也跟着动。

基于上游 **v2.1.2**（`f5fd6e5`）。

## 改动

| 状态 | 触发 | 实现 |
|---|---|---|
| thinking / working | agent 回合中：无产出→thinking，工具/输出流→working | `_pageFocusProvider` 按**当前轮**活跃 item 判断（不能看历史轮次，见 commit `57973d5`） |
| notification | 有待审批 / 待回答 | approvals / questions 映射 |
| sweeping | 上下文压缩中 | compactions 映射 |
| attention | 回合完成（1.5s 无新回合） | 回合结束往 `PetEventBus` 发 `done` |
| error | 回合失败 | 发 `failed`（中断不算，保持"安静回 idle"） |
| juggling | 子代理运行中 | agent 的 subagent lanes 上报为外来 runs（宿主 run 列表看不到外部 agent 的子代理） |

sleeping / waking / roam / tap / tickle / drag 是 App 侧通用逻辑，本来就对所有宠物生效。

涉及文件：`app/lib/ui/pets/pet_stage.dart`、`app/lib/ui/chat/agent_chat_screen.dart`、`app/lib/pets/pet_signals.dart`、`app/tool/pet_theme_convert.py`（顺带修了一个 numbered reaction 动画被丢弃的上游 bug，见 commit 历史）。

## 下载

Release 附件 `xiaoji-acp-pet-arm64-debug.apk`：arm64 debug 签名，**内含本机运行环境包**（Ubuntu rootfs + Node + DSH harness + proot，由官方 `runtime.yml` workflow 构建）。

配套宠物包（小霁形象，16 动作）：见 [petpack/](petpack/) 与 `xiaoji-pet-pack.zip`。

## 构建

```
Flutter 3.47.9 / Dart 3.13.7（pubspec 要求 sdk ^3.13.4）
runtime/build-runtime.sh arm64-v8a   # 本机运行环境包，或用官方 CI artifact
flutter build apk --debug --target-platform android-arm64
```

Windows 构建注意：`ANDROID_HOME` / `ANDROID_SDK_ROOT` 必须指到 SDK 根目录；`kotlin.daemon.jvmargs` 建议 ≥2g。

## 许可与致谢

- **代码**：跟随上游 [AGPL-3.0](LICENSE)（`sdk/`、`examples/` 为 MIT），本 fork 的改动同样以 AGPL-3.0 发布；第三方声明见上游 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
- **品牌与素材**：DSH Go 名称、logo 与吉祥物不受 AGPL 覆盖（见上游 [ASSETS.md](ASSETS.md)）；本 fork 的宠物形象为自绘素材。
- **上游项目**：[ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go)（[官方 README](https://github.com/ccch1mneyyy/dsh-Go#readme) · [论坛](https://forum.chimneys.ai)），基于 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)。DSH Go 是非官方社区客户端，与 DeepSeek 无隶属关系。

按上游衍生品约定，发布本 fork 已链接回原仓库；如上游作者希望进一步沟通，可通过原仓库 Issues 联系。
