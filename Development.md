# 开发

本仓库是 [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) 的简体中文分支，构建、测试和 CI 与上游一致，只多了中文资源与本文档站。

## 目录

| 路径 | 内容 |
| --- | --- |
| `src/freefall/` | Python 大脑：规划、决策、安全闸门、执行器、语音、MCP |
| `app/` | macOS 应用（SwiftUI / AppKit），菜单栏、按住说话、伴随小助手 |
| `clients/` | Rust 客户端：Windows、Linux |
| `docs/` | 上游英文静态站；`docs/zh-site/` 是本仓库的中文文档站构建脚本 |
| `scripts/` | 安装、DMG、CI 门禁脚本 |
| `tests/` | Python 测试，全部离线 |

## 常用命令

```bash
make app                      # 构建应用与大脑
make brain-only               # 只装大脑
make demo                     # 脚本化试运行
make doctor                   # 环境自检
make test                     # Python 测试，然后 Swift 测试（与 CI 在 macOS 上一致）
make ci                       # 本地跑完整门禁：lint、schema、python、rust、swift、安全
```

单独的门禁目标：`make ci-lint`、`ci-schema`、`ci-python`、`ci-rust`、`ci-swift`、`ci-secrets`、`ci-deps`、`ci-workflows`、`ci-leaks`、`ci-conflicts`。

测试离线运行：不发真实输入、不联网，因此可以在任何机器上跑，也不会碰到你的桌面。

## 工作流

| 工作流 | 触发 | 作用 |
| --- | --- | --- |
| `ci.yml` | 每个 PR、每次推 main | 合并门禁，每个部分一个任务名 |
| `codeql.yml` | 定时与推送 | 代码扫描 |
| `pages.yml` | 推送 main 里的 README.zh-CN.md、`docs/zh-site/**` | 构建并发布中文文档站到 <https://gztcode.github.io/freefall/> |
| `release.yml` | 打 `v*` 标签 | 构建 DMG / AppImage / MSI 与校验和，生成**草稿**发布 |
| `scorecard.yml` | 定时 | OpenSSF 评分卡 |

工作流有机器检查的策略（`make ci-workflows`）：action 必须按 commit SHA 固定、默认只读 token、每个任务有超时、不允许 `pull_request_target` 与 `continue-on-error`。

## 发布

1. 打标签：`git tag v0.x.y && git push origin v0.x.y`。
2. `release.yml` 构建产物、`SHA256SUMS`、SBOM 与构建来源证明，存成**草稿**发布。
3. 维护者检查草稿后再手工发布。

本仓库没有配置签名与公证密钥，所以构建出来的应用是 ad-hoc 签名；需要签名的成品包时，要么在 `release` 环境里放 `MACOS_CERT_P12`、`MACOS_CERT_PASSWORD`、`MACOS_SIGN_ID`（公证再加 `NOTARY_KEY`、`NOTARY_KEY_ID`、`NOTARY_ISSUER`），要么自己本地签名。

## 中文界面的约定

- 英文是源语言：`String(localized:)` 的键就是英文文案，缺翻译时回退到英文。
- 译文只维护 `app/Resources/zh-Hans.lproj/Localizable.strings` 与 `InfoPlist.strings`。
- 语言选择在 `app/Sources/FreefallApp/AppLanguage.swift`：它只为这个应用写 `AppleLanguages`，切换后重启生效。
- 打包时 `app/scripts/bundle.sh` 把 `Resources/*.lproj` 复制进应用，`Info.plist` 的 `CFBundleLocalizations` 列出支持的语言。
- 新增文案要同时补英文键与中文译文。

## 文档站

```bash
npm install --no-save --no-package-lock markdown-it@14.1.0
node docs/zh-site/build.mjs          # 生成 _site/index.html
```

它把 `README.zh-CN.md` 渲染成带样式的单页，图片指向 raw 地址、文件链接指向 GitHub，所以站点不需要仓库副本。`FREEFALL_SITE_OUT` 可以改输出目录。

## 贡献

欢迎 Pull Request。请阅读 [CONTRIBUTING.md](https://github.com/gztcode/freefall/blob/main/CONTRIBUTING.md)：测试必须离线，不能让别人的机器上发生真实输入。中文翻译与本文档同样接受 PR。
