# 配置

配置分三层：应用内设置、可选配置文件、命令行与环境变量。后出现的优先。

## 应用内设置

设置窗口覆盖日常需要的一切：

- **模型**：规划模型（`vendor:model` 字符串）与快速决策模型。
- **语音**：是否朗读回复、“语音保留在这台 Mac”、听写语言。
- **语言**：设置 > 通用 > 语言 > 界面，可选“跟随系统 / English / 简体中文”。切换后点旁边的**重启 Freefall** 生效。
- **隐私**：私密模式、单个应用的说明、哪些应用不参与屏幕捕获。
- **模式与安全**：试运行 / 后台 / 驾驶 / 引导，以及是否需要确认。

密钥只保存在登录钥匙串（service `ai.freefall.app`），不会写进文件或日志。应用启动大脑时，把大脑需要的密钥作为该进程的环境变量传过去。

## 配置文件（可选）

大脑按以下顺序读取，越靠后越优先：

1. 内置默认值
2. `~/.config/freefall/config.toml`
3. 当前目录的 `freefall.toml`
4. `FREEFALL_*` 环境变量
5. 命令行参数

例子：短按说话的片段总是被识别成错误的语言时，在 `~/.config/freefall/config.toml` 顶层写语言代码：

```toml
stt_language = "zh"
```

改完需要重启大脑才生效：应用替你启动大脑时，退出应用再打开；自己启动的大脑则重新运行一次。

常见可写项（都是顶层键）：

| 键 | 作用 |
| --- | --- |
| `provider` | 默认规划模型，例如 `openrouter:anthropic/claude-haiku-5.5` |
| `decider` | 快速决策模型，例如 `openai:gpt-6-luna`，或 `local` 用离线启发式 |
| `stt` | 语音转文字后端；`whisper-local` 表示只在本机转写 |
| `stt_language` | 听写语言，ISO 639-1，例如 `zh`、`fr`、`ja` |
| `live_provider` | 实时模式使用的实时模型 |
| `data_dir` | 运行数据目录，默认 `~/.freefall` |
| `runs_dir` | 时间线目录，默认 `runs`（相对 `data_dir`） |
| `app_notes` | 设为 `false` 时永不发送单应用说明 |
| `confirmations` | 设为 `false` 关闭“发送/删除/付款/密码前询问” |

**安全边界**：当前目录下的 `freefall.toml` 会跟着仓库一起被克隆下来，所以它不能改服务商、语音后端、实时模型、grounding 模型、密钥来源列表和安全设置，这些只在 `~/.config/freefall/config.toml`、`--config` 指定文件和命令行里生效。

## 运行数据

默认都在 `~/.freefall/`：

- `runs/`：每次操作的时间线（观察、传输、推理、分发、应用响应、反馈）。`freefall replay runs/` 打印表格。
- `app-notes.json`：单应用说明，最多 10 个应用、每个 5 条。
- `catalog/`：`freefall models` 的模型列表缓存。

## 自检

```bash
freefall doctor                       # 权限、密钥名（只显示名字）、模型是否可用
freefall doctor --ping                # 真实请求测试服务商，可能产生费用
freefall doctor --ping --ping-spec gemini:YOUR_MODEL_ID   # 只测一个
freefall doctor --stt whisper-local --stt-language zh     # 本机 Whisper 是否应答
```

一次 ping 若在 20 个 token 内没有返回文本，就无法判断模型是否可访问，会显示为检查失败。

## 单应用说明

说明只在该应用是目标或位于最前面时随请求发送，绝不用于其他应用，也永远不会关闭确认：

```bash
freefall notes add Mail "Sign emails with 'Best, Sam'"
freefall notes                                                         # 列出
freefall notes remove Mail                                             # 删除某个应用的说明
freefall notes clear                                                   # 全部清空
```
