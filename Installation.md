# 安装：从源码构建

本仓库（[gztcode/freefall](https://github.com/gztcode/freefall)）**不发布预编译包**：没有 DMG、MSI、AppImage，也没有 `curl | sh` 一行安装脚本。唯一的安装方式是在你自己的 Mac 上构建一次。

## 需要什么

- Apple 芯片上的 macOS 14 或更高版本（Intel Mac 见 [常见问题](FAQ)）。
- 命令行工具：`xcode-select --install`。不需要完整 Xcode。
- Python 3.11+，或 [uv](https://docs.astral.sh/uv/)。

## 构建并打开应用

```bash
git clone https://github.com/gztcode/freefall && cd freefall
make app                      # Python 大脑放入 .venv，并生成 Freefall.app
open app/build/Freefall.app
```

`make app` 做三件事：建 `.venv`、按锁文件装好大脑（Python 侧）、用 Swift 构建出 `app/build/Freefall.app`。应用启动时会自己拉起这个大脑，你不需要单独开终端。

### 第一次打开

应用没有 Apple Developer ID 签名，所以 macOS 会拦一次：

1. 右键点击 `Freefall.app`，选择**打开**，在弹窗里再确认一次。
2. 如果仍被阻止：打开“系统设置”>“隐私与安全性”，在底部点击**仍要打开**。

只需一次。之后每次 `make app` 重新构建都不会再问。不需要把应用拖进“应用程序”；直接用 `app/build/Freefall.app`，或者复制到 `~/Applications` 都可以。

### 首次设置

1. 授予三项权限（见下表）。
2. 选一个模型，粘贴密钥（保存在登录钥匙串，不写入文件）。
3. 看一遍它会发送什么、发给谁，然后跑一次**试运行**：它在你真实的屏幕上规划步骤并显示将在哪里操作，但不点击任何东西。
4. 还没有密钥？在模型列表里选 **Demo**：脚本化模型，离线、无需密钥。

## 需要的系统权限

| 权限 | 用途 |
| --- | --- |
| 屏幕录制 | 给模型看的画面 |
| 辅助功能 | 点击按钮、聚焦输入框、插入文字、发送输入，并感知你碰了鼠标或键盘 |
| 麦克风 | 按住说话，只在按住说话快捷键（默认 ⌃Space）期间打开 |
| 输入监控 | 只在 macOS 拒绝只监听式的输入钩子时才需要 |

## 只想用命令行

```bash
make brain-only               # 只装 Python 大脑，freefall 命令在 .venv 里
source .venv/bin/activate
freefall doctor               # 权限、密钥、缺失项，用简单的话说明
make demo                     # 脚本化试运行，无需密钥
```

手动安装大脑：

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"            # 需要麦克风再加 ,voice：".[dev,voice]"
```

## 自己打包 DMG

仓库里带着打包脚本与发布工作流：

- `scripts/build_dmg.sh`：本地生成 DMG；`scripts/check_dmg.sh` 校验产物。
- `.github/workflows/release.yml`：打 `v*` 标签时构建 DMG / AppImage / MSI，生成 `SHA256SUMS`、SBOM 与构建来源证明，**只生成草稿发布**，由维护者检查后再发布。

## 构建失败怎么办

- `freefall doctor` 会说明缺什么、该打开哪个系统设置页面。
- 应用提示找不到大脑：在仓库目录重新运行 `make app`（它会记录大脑位置），然后点重试。
- 其他安装问题先看 [常见问题](FAQ)，仍然不行就开 [issue](https://github.com/gztcode/freefall/issues)。
