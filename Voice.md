# 语音

## 按住说话

默认快捷键是 **⌃Space**，按住说话，松开后请求一完整智能体就开始工作。应用里也可以切换成常开麦克风（实时模式）。

- 说话时的部分转写会在你还没说完时就被理解，因此“打开 Safari，然后搜索 Jev”这类请求不必等你说完才动。
- 说出请求后想立刻停下：再按一次快捷键，或按 **Esc**。
- 回复默认只显示在屏幕上；在“设置 > 语音”打开**朗读回复**后，每条回复到达时都会朗读，在这台 Mac 上完成，无需密钥、无需网络。

## 听写语言

`--stt-language`（应用内：设置 > 语音）接受 ISO 639-1 代码，例如 `es`、`fr`、`de`、`pt-BR`、`ar`、`hi`、`zh`、`ja`、`ko`、`ru`。这个代码会传给语音转文字服务，并告诉规划模型如何理解你；**命令本身仍然是英文**。

短按片段被识别成错误的语言时，在 `~/.config/freefall/config.toml` 顶层写：

```toml
stt_language = "zh"
```

然后重启大脑（见[配置](Configuration)）。

## 语音留在这台 Mac 上

`--stt whisper-local`（应用内：设置 > 语音 >“语音保留在这台 Mac”）会把音频只发到字面回环地址（`127.0.0.1` 或 `::1`）上的 Whisper 服务器：不跟随重定向、忽略代理设置、不发送密钥。开启期间实时模式会被拒绝，因为实时模式要把麦克风音频流式发给模型；你的**请求文字**仍然会发给你选择的模型。

Freefall 不捆绑任何模型，服务器需要自己装一次（已用 whisper.cpp v1.9.5 测试）：

```bash
git clone --depth 1 --branch v1.9.5 https://github.com/ggml-org/whisper.cpp
cmake -S whisper.cpp -B whisper.cpp/build -DCMAKE_BUILD_TYPE=Release -DWHISPER_BUILD_SERVER=ON -DWHISPER_SDL2=OFF -DWHISPER_CURL=OFF
cmake --build whisper.cpp/build -j 8 --target whisper-server
curl -L --fail -o whisper.cpp/models/ggml-base.bin \
  https://huggingface.co/ggerganov/whisper.cpp/resolve/5359861c739e955e79d9a303bcbc70fb988958b1/ggml-base.bin
shasum -a 256 whisper.cpp/models/ggml-base.bin   # 60ed5bc3dd14eea856493d334349b405782ddcaf0028d4b5df4088345fba2efe
whisper.cpp/build/bin/whisper-server --host 127.0.0.1 --port 8178 \
  --inference-path /v1/audio/transcriptions -l auto -m whisper.cpp/models/ggml-base.bin
freefall doctor --stt whisper-local --stt-language zh   # 本地服务器是否应答
```

注意：

- 非英语请用多语言模型（不是 `.en`），并用 `-l auto`：服务器自己的默认值是英语。
- 换端口：`FREEFALL_WHISPER_LOCAL_BASE_URL=http://127.0.0.1:PORT/v1`。

## 从文件听写

```bash
freefall run --voice --provider gemini:gemini-3.1-flash-lite             # 麦克风
freefall run --voice-file hello.wav --provider gemini:gemini-3.1-flash-lite
freefall run --voice-file hola.wav --stt whisper-local --stt-language es # 只在本机转写
```

## 即时命令，不调用模型

这些请求在约一毫秒内完成，不需要密钥，也不必等模型：`向下滚动`、`下一个标签页`、`放大`、`按 cmd+t`、`点击`、`输入 hello`、`打开 Safari`，以及滚动后的“再来一次”“再多一点”。它们和其他操作一样经过安全闸门与当前模式。完整语法见 README 的[命令语法](https://github.com/gztcode/freefall/blob/main/README.zh-CN.md#command-grammar)。

其他请求交给规划模型：模型每行写一条命令（`click`、`type`、`press`、`drag`、`scroll`……），每行写完就立即执行。
