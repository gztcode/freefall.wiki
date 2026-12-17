# 常见问题

**我需要 API 密钥吗？**
试用不需要：Demo 模型是脚本化的，可离线运行；通过 Ollama 使用的本地模型也无需密钥。真正干活时，一个 OpenRouter 密钥就能用大多数模型；OpenAI、Anthropic 和 Gemini 的密钥可直接使用。

**我的密钥去了哪里？**
应用把它们保存在你的登录钥匙串中，并把大脑需要的密钥作为该进程的环境变量交给它启动的大脑。你自己启动的大脑和命令行读取你的环境变量。密钥永远不会写入文件或日志；服务商错误里回显的密钥会在显示或记录前被清除。

**什么会离开我的 Mac？**
整个屏幕（私密模式下是单个应用的窗口）、按住说话期间或实时模式开启时的声音，以及你正在使用的应用的文字，会发给你选择的服务商。详见[安全](Safety)和 README 的[离开你电脑的内容](https://github.com/gztcode/freefall/blob/main/README.zh-CN.md#what-leaves-your-computer)。没有遥测。什么都不该离开这台机器时，请选本地模型。

**它会接管我的鼠标吗？**
只在驾驶模式下，而且你必须在设置中允许。试运行不发布任何东西，后台模式在你的应用里操作而指针保持不动。两次 Esc 在所有模式下都会停止一切。

**`freefall models` 里的 `network (cache write failed)` 是什么意思？**
列表是新的，但 Freefall 无法把它保存下来供离线使用。检查[配置](Configuration)里 `data_dir` 下的 `catalog` 文件夹是否可写，然后用 `--refresh` 重试。

**我需要 Xcode 吗？**
不需要。命令行工具可以构建和测试一切（`xcode-select --install`）。

**应用说找不到它的大脑。**
在 Freefall 仓库里运行 `make app`（它会记录大脑所在位置），然后点重试。`make doctor` 会说明其他缺失的内容。

**Windows 或 Linux？**
本仓库只覆盖 macOS：代码在这里，但既不构建也不发布 MSI 或 AppImage。需要这些平台时，请按上游 [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) 的说明自行构建，并注意上游版本不含中文界面。

**Intel Mac？**
不支持，也未测试：本仓库只构建 Apple 芯片版本。源码安装（`make app`）会停在 `cryptography` 包：自版本 49 起，它不再为 Intel Mac 提供现成 wheel，pip 只能自己编译，这需要 Rust 工具链和 OpenSSL 3（macOS 只有 LibreSSL）。Freefall 不会固定到较旧的 `cryptography`，因为那些版本有已知安全公告。

若仍想尝试，风险自负：用 [rustup](https://rustup.rs) 安装 Rust，安装 OpenSSL 3（例如 Homebrew 的 `openssl@3`），然后：

```bash
export OPENSSL_DIR="$(brew --prefix openssl@3)"
make app
```

详情见 [cryptography 安装文档](https://cryptography.io/en/latest/installation/#building-cryptography-on-macos)。其他部分在 Intel Mac 上仍可能无法工作。

**为什么第一次打开被 macOS 拦住了？**
应用没有 Apple Developer ID 签名。右键点击 → **打开**，或到“系统设置 > 隐私与安全性”里点**仍要打开**，只需一次。见[安装](Installation)。

**语音识别成错误的语言。**
在 `~/.config/freefall/config.toml` 里写 `stt_language = "zh"`，重启大脑。见[语音](Voice)。

**界面是英文。**
这个分支已经把界面翻成简体中文。打开“设置 > 通用 > 语言 > 界面”，选**简体中文**，再点旁边的**重启 Freefall** 即可（默认是“跟随系统”）。
