# Lumen 启动器

[English](README.md) | **简体中文**

现代化、功能全面的 **Minecraft Java 版** Windows 启动器，使用 **Tauri 2 + Rust + React + TypeScript** 构建。Lumen 主打浅色简约界面、高速并行下载以及参考 PCL CE 的交互体验。

## 功能特性

- **游戏与加载器安装** — 支持原版（正式版 / 快照 / 远古版）、Fabric、Quilt、Forge、NeoForge。
- **下载加速** — 内置官方源与 BMCLAPI 镜像测速，自动选择更快源并在失败时切换备用源；多线程并发下载、大文件 HTTP Range 分片、SHA1 校验与失败重试。
- **并行任务** — 可同时下载多个版本、加载器、模组、整合包、资源包与光影；右上角任务面板显示每个任务的阶段、文件数与字节进度，支持单独取消。
- **整合包** — 在线搜索并安装 Modrinth与 CurseForge整合包，也可导入本地文件或直接把压缩包拖进窗口；自动安装依赖加载器、下载模组并覆盖配置。
- **资源管理** — 按版本管理模组、整合包、资源包、光影包与世界。本地已安装文件收在可折叠的「已安装」区域（启用/停用、导入、打开目录）；在线结果合并 Modrinth 与 CurseForge 并标注来源，模组详情按游戏版本与加载器分组展示。
- **版本管理** — 多版本共存、切换当前版本、重命名、复制、补全/校验文件、删除、版本隔离；统计累计游玩时长与启动次数。
- **版本专属设置** — 每个版本默认跟随全局配置，只有手动保存专属设置后才会固定（内存、JVM 参数、窗口、隔离等），并可随时「恢复全局默认」。
- **账号系统** — 离线账号、微软正版（内置公共客户端开箱即用，也支持自定义 Azure Client ID）、第三方认证（authlib-injector / Yggdrasil 皮肤站）；微软令牌自动刷新。
- **Java 管理** — 自动扫描所有磁盘与注册表中的 Java，支持手动选择，并可一键下载 Eclipse Temurin JRE 8 / 17 / 21 / 25。
- **启动核心** — 自动或手动分配内存，`-Xms` 与 `-Xmx` 分别可调；额外 JVM / 游戏参数、G1GC 预设、窗口分辨率与全屏、进程优先级；游戏运行中首页按钮变为红色「结束游戏」。
- **界面外观** — 浅色简约主题、自定义强调色取色器、界面字体与命令行字体选择、页面/卡片错峰淡入动画、60fps / 24fps 动画帧率、现代化自定义下拉框。
- **运行日志** — 实时显示游戏 stdout / stderr 与安装器日志；首页常驻暗色日志卡，另有完整可筛选的日志页。
- **桌面快捷方式** — 初次启动自动在桌面创建快捷方式，之后可随时在「设置 → 关于」里重新创建。

## 界面截图

> 发布仓库后可在此补充截图，例如：
> `![Lumen 首页](shots/r27-home.png)`

## 技术栈

- **桌面外壳：** Tauri 2
- **后端：** Rust
- **前端：** React 18 + TypeScript + Vite
- **平台：** Windows 10/11 x64

## 开始使用

### 运行环境要求

- Windows 10/11 x64，已安装 WebView2 Runtime

### 源码构建要求

- Windows 10/11 x64，已安装 WebView2 Runtime
- [Node.js](https://nodejs.org/) 20+
- Rust stable（MSVC 工具链）
- Visual Studio C++ 生成工具（用于编译 Rust）

### 开发运行

```powershell
npm install
npm run dev        # 仅启动前端
npm run build      # 前端类型检查并打包到 dist/
npx tauri dev      # 开发模式运行完整桌面应用
```

### 发布构建

```powershell
npm run build
cd src-tauri
cargo test
cargo build --release --features custom-protocol
cd ..
npx tauri bundle --bundles nsis
```

构建产物：

- `src-tauri/target/release/lumen.exe` — 便携可执行文件
- `src-tauri/target/release/bundle/nsis/Lumen_<version>_x64-setup.exe` — NSIS 安装包

## 下载

当前版本：**1.3.5**

| 文件 | 说明 |
| --- | --- |
| `release/Lumen_1.3.5_x64-setup.exe` | 当前用户 NSIS 安装包 |
| `release/Lumen-1.3.5-portable.exe` | 免安装单文件便携版，双击即可运行 |

## 数据目录

Lumen 采用便携式设计，所有数据都保存在可执行文件同级的 `Lumen` 文件夹（`<exe 所在目录>\Lumen`），不读写 `%APPDATA%`。

| 路径 | 用途 |
| --- | --- |
| `Lumen\config.json` | 启动器配置与账号 |
| `Lumen\webview\` | WebView2 用户数据 |
| `Lumen\cache\` | 版本清单、搜索结果等界面缓存 |
| `Lumen\java\` | 启动器下载的 JRE |
| `Lumen\authlib\` | 第三方认证注入器 jar |
| `Lumen\.minecraft\` | 默认游戏目录（可在设置中更改） |

## 项目结构

```text
lumen-launcher/
├─ src/                      React + TypeScript 前端
│  ├─ pages/                 首页、下载中心、版本管理、资源管理、账号、
│  │                         Java 运行时、日志、设置、版本编辑、欢迎向导
│  ├─ components/            侧边栏、标题栏、任务面板、UI 基础组件
│  ├─ store.tsx              全局状态（配置、任务、日志、启动状态）
│  └─ api.ts                 Tauri 命令封装
├─ src-tauri/                Rust 后端（Tauri 2）
│  ├─ src/commands.rs        Tauri 命令
│  ├─ src/config.rs          配置读写与版本专属设置
│  ├─ src/state.rs           运行时状态（配置、任务、日志、运行中进程）
│  └─ src/core/              auth、curseforge、install、java、launch、loaders、
│                            manifest、mods、net、paths、shortcut、util、versions
└─ release/                  打包好的 Windows 构建产物
```

## 已知限制

- **微软登录应用名称：** 内置公共 OAuth 客户端在微软授权页会显示 “Prism Launcher”，这是由该 OAuth 应用的 Azure 注册信息决定的。如果希望显示 Lumen 的名称与图标，需要在 Microsoft Azure 注册名为 Lumen 的应用、上传图标并通过 Mojang 应用审核（`aka.ms/mcreviewappid`），再将 Client ID 填入「设置 → 账号与登录」。
- **OptiFine：** 仅做检测，不提供安装。
- **CurseForge 整合包：** 世界/整合包的在线支持取决于 CurseForge 公共 API；本地 `.zip` 导入已支持。
- **平台：** 仅支持 Windows x64，启动参数与路径均为 Windows 实现。
- **界面语言：** 启动器界面目前为简体中文。

## 说明

Lumen 是原生 Windows 程序（`lumen.exe`），界面通过 Tauri 2 内嵌的系统 **WebView2**（Edge Chromium 内核）渲染，不打开浏览器标签页，也不依赖日常浏览器。本项目与 Mojang Studios、Microsoft 无关联。