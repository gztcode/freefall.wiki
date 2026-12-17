# Freefall 中文 Wiki

Freefall 是一个适用于 macOS 的语音与屏幕智能体：你说话，它看着屏幕，直接在你自己的 Mac 上操作。支持任意模型：OpenAI、Anthropic、Google Gemini、OpenRouter，或运行在你自己机器上的 Ollama、LM Studio、vLLM。

本 Wiki 是 [gztcode/freefall](https://github.com/gztcode/freefall) 的中文文档，内容取自仓库里的 [README.zh-CN.md](https://github.com/gztcode/freefall/blob/main/README.zh-CN.md)，按主题拆开并补充细节。网页版：<https://gztcode.github.io/freefall/>。

## 关于这个仓库

- 这是上游 [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) 的简体中文分支，加入了完整的中文界面与中文文档。
- **不发布预编译包**：没有 DMG、MSI、AppImage，也没有 `curl | sh` 一行安装脚本。请从源码构建。
- 需要 Apple 芯片上的 macOS 14 或更高版本；Intel Mac 不支持。

## 从这里开始

| 页面 | 内容 |
| --- | --- |
| [安装](Installation) | 从源码构建 `Freefall.app`、首次打开、需要的系统权限 |
| [配置](Configuration) | 设置窗口、`~/.config/freefall/config.toml`、密钥与数据目录 |
| [语音](Voice) | 按住说话、本机 Whisper、语言与命令语法 |
| [安全](Safety) | 试运行、四种模式、两次 Esc、确认、什么会离开你的 Mac |
| [常见问题](FAQ) | 密钥、屏幕、Intel Mac、Windows 与 Linux |
| [开发](Development) | 构建目标、离线测试、CI 门禁、发布流程 |

## 一分钟上手

```bash
git clone https://github.com/gztcode/freefall && cd freefall
make app
open app/build/Freefall.app
```

首次设置会让你选择模型、粘贴密钥，然后跑一次试运行；没有密钥就在模型列表里选 **Demo**。命令行自检用 `freefall doctor`。

遇到问题请开 [issue](https://github.com/gztcode/freefall/issues)。
