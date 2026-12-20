# dsh-projectless-session

[![GitHub Release](https://img.shields.io/github/v/release/jarvisluk/dsh-projectless-session)](https://github.com/jarvisluk/dsh-projectless-session/releases/latest)
[![npm version](https://img.shields.io/npm/v/dsh-projectless-session)](https://www.npmjs.com/package/dsh-projectless-session)
[![License: MIT-NC (Non-Commercial)](https://img.shields.io/badge/License-MIT--NC%20(Non--Commercial)-blue.svg)](LICENSE)

> **DeepSeek Harness (`dsh`) plugin** for starting a **session without workspace** — every projectless session gets an isolated, **date-organized scratch directory** with no pre-existing Git repository or workspace required.

[English](#english) | [简体中文](#简体中文)

## English

A **DeepSeek Harness** Web/Desktop **dsh plugin** that adds **Session without workspace**
to the existing Workspace picker. Start coding or chatting with AI agents immediately
without opening or creating a project folder first — every session receives its own
isolated, **date-organized scratch directory**:

```text
~/Documents/DSH/YYYY-MM-DD/session-HH-mm-ss-random/
```

![Session without workspace in the Workspace picker](docs/images/workspace-menu.png)

The plugin uses DSH's Cordis Host/Client extension APIs and does not modify
DeepSeek Harness source. Its UI follows the DSH Language setting and includes
complete English and Simplified Chinese dictionaries.

### How Projectless Sessions Work

DSH `0.2.x` disables its native blank-session composer when a Session has
no registered Workspace. To retain the complete native composer—including
agent preset, commands and attachments, access mode, model selection, and the
send button—the plugin uses this lifecycle:

1. The Host creates a directory through an authenticated DSH Connection
   endpoint on the shared `/api` channel.
2. The client registers that directory as a temporary Workspace.
3. DSH creates and opens a Session in the temporary Workspace, so the standard
   blank-session UI remains fully available.
4. After DSH accepts the first prompt and reports `blank === false`, the plugin
   deletes only the Workspace registration.
5. DSH keeps the Session, log, `cwd`, and directory; the conversation moves to
   the built-in **Ungrouped** section and remains resumable.
6. If the blank Session is left unused — the user switches away, DSH exits, or
   a previous leftover is found on startup — the plugin unregisters the
   Workspace, archives the unused Session, and removes the empty directory.

![The retained Session under Ungrouped](docs/images/ungrouped-session.png)

Deleting the registration after the first prompt does not delete the working
directory or Session history. Unused empty directories are removed only when
they still match the plugin's date/session shape and contain no user files.
Finder metadata such as `.DS_Store` does not keep the directory.

### Compatibility & Requirements

- DeepSeek Harness `0.2.0-rc.2` through `0.2.x` (tested with `0.2.1-rc.2`)
- Node.js `22.19` or later
- Local Web/Desktop profile

### Install the dsh Plugin

From npm (recommended):

```bash
dsh plugin --profile web add dsh-projectless-session
```

From GitHub source:

```bash
dsh plugin --profile web add github:jarvisluk/dsh-projectless-session
```

Offline, from the prebuilt tarball on the
[latest GitHub Release](https://github.com/jarvisluk/dsh-projectless-session/releases/latest)
— download the asset, then install that local file:

```bash
dsh plugin --profile web add /absolute/path/to/dsh-projectless-session.tgz
```

> **Do not hand pnpm a release-asset URL such as
> `https://github.com/…/releases/latest/download/dsh-projectless-session.tgz`.**
> That address is mutable and pnpm 11 (the DSH Desktop profile uses
> `nodeLinker: hoisted`) caches it by URL. On a cache hit pnpm writes the
> resolution with no `integrity` field, aborts with
> `ERR_PNPM_MISSING_TARBALL_INTEGRITY`, and can even resolve a stale version.
> The npm package, the `github:` shortcut, and a downloaded local file all pin
> an immutable artifact instead.

Restart a running `dsh web` process after installation. To uninstall:

```bash
dsh plugin --profile web remove dsh-projectless-session
```

### Key Features & Behavior

- Preserves every existing Workspace entry and DSH's native **Add workspace…**
  action.
- While a projectless blank session is open, the picker check sits on
  **Session without workspace** and the temporary directory is hidden from the
  project list.
- Creates an isolated working directory with a collision-resistant suffix.
- Uses DSH's complete native new-session UI before the first prompt.
- Uses the current DSH default agent preset, model, and permission preset;
  native selectors can change them before sending.
- Removes only the temporary Workspace registration after the first prompt.
- Unregisters unused blank projectless Workspaces if no prompt is sent.
- Keeps the Session resumable under **Ungrouped** across DSH restarts.
- Switches plugin copy live between English and Simplified Chinese with the DSH
  Language setting.
- Uses DSH's authenticated `/api` Connection channel for filesystem calls and
  removes its routes cleanly when the plugin unloads.
- Keeps **Add workspace…** on DSH's composed directory flow (native chooser or
  in-app browser) by mirroring it into the plugin picker's own slot.
- Restores DSH's built-in priority `0` Workspace picker automatically when the
  plugin is removed.

### Custom Date-Organized Scratch Directory Root

Override the plugin configuration in the Web profile's `cordis.patch.yml`:

```yaml
- id: dsh-projectless-session
  config:
    root: /absolute/path/to/DSH
```

### Development & Testing

```bash
npm ci
npm run verify
npm pack
```

Tests cover the bilingual dictionaries, directory safety constraints, local
date hierarchy, temporary Workspace lifecycle, picker selected-state remapping,
cleanup after the first accepted prompt, abandonment of unused blank
Workspaces, and rollback when Session creation fails.

## 简体中文

这是一个 **DeepSeek Harness**（`dsh`）Web/Desktop 插件（**dsh plugin**），在现有工作区选择器中加入
**无工作区会话**（**Session without workspace**）。无需提前打开或新建项目仓库，即可直接发起会话——每个无工作区会话都会获得一个按日期整理的独立临时工作目录（**date-organized scratch directory**）：

```text
~/Documents/DSH/YYYY-MM-DD/session-HH-mm-ss-random/
```

![工作区选择器中的无工作区会话](docs/images/workspace-menu-zh.png)

插件使用 DSH 的 Cordis Host/Client 扩展接口，不修改 DeepSeek Harness
源码。界面文案跟随 DSH Language 设置，完整支持英文和简体中文。

### 无工作区会话工作方式

在 DSH `0.2.x` 中，没有已注册 Workspace 的空白 Session 会禁用原生
编辑器。为了完整保留 Agent 预设、命令与附件、访问模式、模型选择和发送
按钮，插件采用以下生命周期：

1. Host 通过共享 `/api` 通道上已认证的 DSH Connection 接口创建目录。
2. 客户端把该目录注册为临时 Workspace。
3. DSH 在临时 Workspace 中创建并打开 Session，因此空白会话继续使用完整
   的原生界面。
4. DSH 接受首条消息并报告 `blank === false` 后，插件只删除 Workspace 注册。
5. DSH 保留 Session、日志、`cwd` 和目录；会话进入内置的**未分组**区域，
   之后仍可恢复和继续。
6. 如果空白 Session 没有被使用——用户切走、DSH 退出，或启动时发现上次残留
   ——插件会注销 Workspace、归档未使用的 Session，并删除空目录。

![保留在未分组区域的会话](docs/images/ungrouped-session.png)

首条消息后删除 Workspace 注册不会删除工作目录或会话历史。只有仍符合插件
日期/会话目录形态、并且里面没有用户文件的空目录才会被删除。`.DS_Store`
这类系统元数据不会阻止删除。

### 兼容性与运行要求

- DeepSeek Harness `0.2.0-rc.2` 至 `0.2.x`（已用 `0.2.1-rc.2` 验证）
- Node.js `22.19` 或更高版本
- 本机 Web/Desktop profile

### 安装 DeepSeek Harness (dsh) 插件

从 npm 安装（推荐）：

```bash
dsh plugin --profile web add dsh-projectless-session
```

从 GitHub 源码安装：

```bash
dsh plugin --profile web add github:jarvisluk/dsh-projectless-session
```

离线安装：从
[最新 GitHub Release](https://github.com/jarvisluk/dsh-projectless-session/releases/latest)
下载预构建压缩包到本地后再安装：

```bash
dsh plugin --profile web add /下载目录/dsh-projectless-session.tgz
```

> **不要把 Release 资产地址直接交给 pnpm**，例如
> `https://github.com/…/releases/latest/download/dsh-projectless-session.tgz`。
> 这个地址是可变的，而 pnpm 11（DSH Desktop profile 使用
> `nodeLinker: hoisted`）按 URL 缓存它：命中缓存时写出的解析结果没有
> `integrity` 字段，安装会以 `ERR_PNPM_MISSING_TARBALL_INTEGRITY` 失败，甚至
> 可能解析到过期版本。npm 包、`github:` 简写和下载到本地的文件都指向不可变
> 产物，请使用其中之一。

安装后重启正在运行的 `dsh web`。卸载：

```bash
dsh plugin --profile web remove dsh-projectless-session
```

### 核心特性与行为

- 保留已有 Workspace 和 DSH 原生的**添加工作区…**入口。
- 无工作区空白会话打开时，选择器的选中标记落在**无工作区会话**上，并隐藏
  临时目录，避免它出现在项目列表里。
- 创建带防冲突随机后缀的独立工作目录。
- 首条消息前完整复用 DSH 原生新会话界面。
- 使用 DSH 当前默认的 Agent 预设、模型和权限；发送前可以通过原生控件修改。
- 首条消息接受后只删除临时 Workspace 注册。
- 若未发送消息，会注销仍空白的无工作区 Workspace。
- Session 进入**未分组**，重启 DSH 后仍可恢复并继续。
- 跟随 DSH Language 设置即时切换英文或简体中文。
- 文件系统调用使用 DSH 已认证的 `/api` Connection 通道，并在插件卸载时干净移除路由。
- **添加工作区…** 继续使用 DSH 组合的目录选择流程（原生选择器或应用内浏览器），
  插件会把它镜像到自身选择器的插槽中。
- 卸载插件后，DSH 内置优先级 `0` 的 Workspace 选择器自动恢复。

### 自定义按日期整理的临时工作目录根路径

在 Web profile 的 `cordis.patch.yml` 中覆盖插件配置：

```yaml
- id: dsh-projectless-session
  config:
    root: /absolute/path/to/DSH
```

### 开发与测试

```bash
npm ci
npm run verify
npm pack
```

测试覆盖双语词典、目录安全约束、本地日期层级、临时 Workspace 生命周期、
选择器选中态映射、首条消息后的注销、未使用空白 Workspace 的回收，以及
Session 创建失败时的回滚。

## License

[MIT-NC (Non-Commercial)](LICENSE)
