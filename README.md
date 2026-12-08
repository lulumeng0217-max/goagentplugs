# goagent 插件市场（官方源）

这是 goagent 的**官方插件市场仓库**：只放市场索引与发布说明，安装包放在 GitHub Release。
goagent 的「设置 → 插件」会读取本仓库 `main` 分支的 `index.json`，按当前平台选择 Release 资产安装。

```
.
├── index.json      # 市场唯一入口：插件元数据 + 版本 + 平台资产指针（url/size/sha256/sig）
└── README.md
```

安装包在 **Releases**：`https://github.com/lulumeng0217-max/goagentplugs/releases`

## 客户端怎么用

1. 打开 goagent → 设置 → 插件 → 市场，点「刷新」。
2. 选插件 → 安装确认（名称/版本/发布者/来源/入口/宿主服务/权限）→ 安装。
3. 后端流程：解析版本 → 下载 zip → 校验 SHA-256（+ Ed25519 签名）→ 解压并核对清单 → 试运行探针 → 写 `plugins.local.json` → `Reconcile` 热加载。
4. 更新、启停、卸载都在同一个面板；本地 zip 安装走同一条流水线，但标注「来源未校验」。

当前只发布了 `windows/amd64` 资产；其它平台安装会返回 `MARKET_PLATFORM_UNSUPPORTED`。

## 已发布插件

| id | 版本 | 平台 | 说明 |
|---|---|---|---|
| `browser` | 1.0.0 | windows/amd64 | 浏览器自动化（Stagehand + Chrome），需要宿主提供 `llm` 服务 |
| `desktop` | 1.0.0 | windows/amd64 | 桌面壳窗口 `open_window` / `close_window`，仅在桌面壳里生效 |

## 为什么仓库里不放源码和 zip

市场仓库的职责是**分发**，不是源码托管：

- 二进制进 git 会让每次发布永久增大仓库，克隆越来越慢；GitHub 对单文件还有 100 MB 限制。
- Release 资产是不可变、可回滚的独立对象，配合 `sha256` / `sig` 正好做完整性校验。
- 插件源码在独立仓库 [PlugsManager](https://github.com/lulumeng0217-max/PlugsManager)（依赖宿主模块 `gitee.com/meng-cl/goagent`）；本仓库只保存**索引**，安装包放 Release，避免源码与产物混在一起。

这也是主流做法：

- **Obsidian**：社区索引只存「插件仓库地址」，安装包在各自仓库的 Release。
- **VS Code / npm / Homebrew**：中心索引 + 独立的包/资产存储，二进制不进索引仓库。
- **Raycast**：源码在 monorepo，CI 构建产物发布到商店，同样不把构建产物提交进 git。

## 发布新版本（维护者）

在 PlugsManager 源码仓库里（`pluginpack` 命令随宿主模块一起提供，可用 `go run gitee.com/meng-cl/goagent/cmd/pluginpack`）：

```powershell
# 1. 构建（版本号必须与插件握手版本一致，且是 major.minor.patch）
go build -trimpath -ldflags "-s -w" -o dist/browser/bin/plugin-browser.exe ./plugins/browser

# 2. 打包 + 签名
go run ./cmd/pluginpack pack --dir dist/browser --id browser --version 1.0.1 `
  --entry bin/plugin-browser.exe --inject tools,llm --inject-optional fsscope,prompt,subagents --out dist
go run ./cmd/pluginpack sign --key <发布机私钥> --id browser --version 1.0.1 `
  --platform windows/amd64 --zip dist/browser-1.0.1-windows-amd64.zip

# 3. 到本仓库（goagentplugs）创建 Release（tag 用 v1.0.1）并上传 zip，4. 更新本仓库 index.json：
#    latest、versions[]、assets["windows/amd64"] 的 url/size/sha256/sig
#    5. git push main
```

规则：

- `index.json` 的版本号必须严格 `major.minor.patch`；`latest` 必须指向已存在的版本。
- `assets` 的 `url` 必须是 `https`；下载会跟随跳转并校验 host（`github.com` / `release-assets.githubusercontent.com` 等）。
- `sig` 用 Ed25519 对 `goagent-plugin-v1\n<id>\n<version>\n<platform>\n<sha256>` 签名；官方公钥已内置在 goagent 二进制里。
- 私钥只保存在发布机，绝不提交到本仓库；轮换公钥时同步更新 goagent 的 `cmd/react/market_keys.go` 与历史版本的 `sig`。

## 安全说明

签名只代表「是这个发布者发布的」，不代表代码安全。安装前请自己确认入口、申请的宿主服务与权限；
本地 zip 没有可验证发布者，客户端会固定标注「来源未校验」，并且不提供「更新」按钮。
