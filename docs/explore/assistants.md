---
title: Assistants
description: Hand this index to your own model — by prompt or through a local MCP server.
sidebar_label: Assistants
slug: /explore/assistants
---

# <Bi en="Assistants" zh="助手与 Agent" />

<Bi en="Two ways to use Westlake Drawer with your own model. Neither needs an account here, and neither sends your data anywhere: the site only supplies the resource list and the rules." zh="有两种方式把 Westlake Drawer 交给你的模型使用。都不需要在本站注册，也不会上传你的数据：站点只提供资源清单与规则。" />

## <Bi en="Copy a prompt" zh="复制提示词" />

<Bi en="Pick a direction and a goal, copy the prompt, and paste it into the assistant you already use. The prompt carries the resource list, an ordering task, and the limits: no explaining the material, no resources outside the list." zh="选好方向与目标，复制提示词，粘贴到你常用的助手。提示词里已经包含资源清单、排序任务和边界：不解释课程内容、不使用清单以外的资源。" />

<PromptBuilder />

## <Bi en="Connect an agent over MCP" zh="通过 MCP 连接 Agent" />

<Bi en="The server now lives in its own repository and installs as a package: **Westlake Knowledge MCP** ([westlake-drawer/mcp](https://github.com/westlake-drawer/mcp), npm `westlake-drawer-mcp`). It gives your agent the index and the curated paths, and answers **where to look**, not what the material says. No API key, no account, no telemetry; data is cached locally and a bundled snapshot keeps it working offline." zh="服务已独立成单独的仓库并以包的形式安装：**Westlake Knowledge MCP**（[westlake-drawer/mcp](https://github.com/westlake-drawer/mcp)，npm 包 `westlake-drawer-mcp`）。它把索引与策划学习路径交给你的 Agent，回答的是**去哪里找**，而不是材料讲了什么。不需要 API Key、不注册、无遥测；数据本地缓存，内置快照保证断网可用。" />

| Tool | Returns |
| :--- | :--- |
| `search_resources` | Notes and tools matching a query: title, URL, subject, course, repository. English and Chinese queries both work |
| `get_learning_path` | A curated path: ordered steps with a one-line reason |
| `get_resource` | One resource by site path or title |
| `list_majors` | Majors and subjects in the index, with counts |
| `refresh_cache` | Re-fetch the catalog data right now |

### <Bi en="Install" zh="安装" />

<Bi en="Three routes, easiest first. Full walkthroughs (config file locations, Windows notes, troubleshooting): [docs/installation.md](https://github.com/westlake-drawer/mcp/blob/main/docs/installation.md) · [中文](https://github.com/westlake-drawer/mcp/blob/main/docs/installation_zh.md)." zh="三种方式，按省事程度排序。完整逐步说明（配置文件位置、Windows 注意、排错）：[docs/installation.md](https://github.com/westlake-drawer/mcp/blob/main/docs/installation.md) · [中文](https://github.com/westlake-drawer/mcp/blob/main/docs/installation_zh.md)。" />

**<Bi en="Method 1 — Claude Desktop: double-click (no Node.js needed)" zh="方式一 —— Claude Desktop：双击安装（不需要 Node.js）" />**

<Bi en="Download `westlake-knowledge-mcp-0.2.1.mcpb` from [Releases](https://github.com/westlake-drawer/mcp/releases), double-click it, click Install. The bundle carries its own runtime and a data snapshot." zh="从 [Releases](https://github.com/westlake-drawer/mcp/releases) 下载 `westlake-knowledge-mcp-0.2.1.mcpb`，双击，点「安装」。包自带运行环境与数据快照。" />

**<Bi en="Method 2 — one command auto-registers everything" zh="方式二 —— 一条命令自动注册" />**

```bash
npx -y westlake-drawer-mcp setup
```

<Bi en="Detects Claude Desktop, Claude Code, Codex and OpenCode, writes each config (backing up every file it touches), and prints a per-client report. `--dry-run` previews; `--force` overwrites. Needs Node.js 18.17+." zh="自动检测 Claude Desktop、Claude Code、Codex 与 OpenCode，把服务写进各自配置（写入前自动备份），并打印逐客户端报告。`--dry-run` 预览；`--force` 覆盖。需要 Node.js 18.17+。" />

**<Bi en="Method 3 — manual paste (any MCP client)" zh="方式三 —— 手动粘贴（任何 MCP 客户端）" />**

<Bi en="Pick your client:" zh="选择你的客户端：" />

<McpSetup />

### <Bi en="Keep the data current" zh="保持数据最新" />

<Bi en="Automatic. The server fetches the two public catalog files from this site's mirror, caches them locally (6 h TTL with ETag revalidation) and refreshes in the background; the `refresh_cache` tool forces a refresh. When the network is unreachable, a bundled snapshot keeps it working." zh="全自动。服务从本站镜像拉取两个公开目录文件，本地缓存（6 小时 TTL、ETag 协商缓存）并在后台刷新；`refresh_cache` 工具可立即强制刷新。断网时内置快照兜底。" />

### <Bi en="Credit" zh="署名" />

<Bi en="MCP server and prompt design:" zh="MCP 服务与提示词设计：" /> [JiamingShi-JsPhys](https://github.com/JiamingShi-JsPhys).

### <Bi en="Privacy" zh="隐私" />

<Bi en="It reads only the two public catalog files (`search-index.json`, `paths.json`), caches them in your user cache directory, and sends nothing anywhere else — no API key, no telemetry, no conversation logs. `setup` writes only the client config files it registers, each with a backup." zh="它只读取两个公开目录文件（`search-index.json`、`paths.json`），缓存在你的用户缓存目录里，不向其他任何地方发送数据——无 API Key、无遥测、不记录对话。`setup` 只写它注册的客户端配置文件，且每个都先备份。" />
