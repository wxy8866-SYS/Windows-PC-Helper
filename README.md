# 电脑小助手 / Windows PC Helper

[简体中文](#简体中文) · [English](#english)

A small Windows utility for cleaning up your PC, recovering desktop icons, uninstalling apps, and managing startup items. No Python or extra dependencies needed — just run the executable.

> Current version: **v1.5.1**  
> Supported OS: **Windows 10 / 11 (64-bit)**  
> Executable: `电脑小助手.exe` (about 12 MB)

---

<a id="简体中文"></a>

## 简体中文

### 直接下载

[下载 电脑小助手.exe（v1.5.1，GitHub 直链）](https://raw.githubusercontent.com/wxy8866-SYS/Windows-PC-Helper/main/%E7%94%B5%E8%84%91%E5%B0%8F%E5%8A%A9%E6%89%8B.exe)

备用：[Gitee 下载](https://gitee.com/wxy_05WXY/windows-pc-helper/raw/main/%E7%94%B5%E8%84%91%E5%B0%8F%E5%8A%A9%E6%89%8B.exe)

> GitHub 链接可匿名直接下载；Gitee 对超过 10 MB 的文件限制匿名访问，若提示 `large file require login for access`，请先登录 Gitee。

---

### 它能做什么

#### 总览 / 一键体检
- 打开程序先看总览：已装应用、桌面图标缺失、可清理空间、开机自启动四项概况
- 点「一键体检」一次完成应用、缓存、自启动项扫描，再决定处理什么
- 左侧导航直达桌面图标、深度卸载、磁盘清理、开机自启、卸载残留五个功能页
- 「关于本工具」面板可检查更新、打开操作日志和项目主页

#### ① 桌面图标 / 已装应用
- 扫描电脑上已安装的程序，并与桌面、开始菜单里的快捷方式做对比
- 找出「程序还在、桌面图标却不见了」的应用
- 一键从开始菜单恢复桌面图标；找不到主程序时可以手动指定 `.exe`
- 支持关键词搜索，按名称 / 发布者 / 安装位置过滤
- 「清理失效图标」可找出指向已删除程序的桌面快捷方式，确认后送回收站
- 也可以直接把选中的应用送到「深度卸载」页处理

#### ② 深度卸载
- 扫描全部程序：注册表卸载项、微软商店应用与无卸载登记的绿色软件
- 调用软件自带的卸载程序完成卸载，结束后**自动扫描残留**并记账
- 常规扫描残留的安装文件夹、`AppData` / `ProgramData` 目录以及注册表项
- 深度扫描额外覆盖日志 / 缓存、快捷方式、注册表启动项与卸载登记残留
- 逐项勾选后清理；文件先进回收站，注册表项删除前会自动导出 JSON 备份
- 顽固残留可选「强制删除」：二次警告并确认后永久删除，系统关键路径一律拒绝
- 支持微软商店应用入口；商店应用会在 Windows 设置页中完成卸载
- 支持一键打开残留文件所在位置

#### ⑤ 卸载残留
- 扫描以前卸载的软件留下的文件、日志与注册表项
- 依据本工具记录的卸载历史，另加智能扫描：常见安装目录中的孤立文件夹与失效快捷方式
- 卸载历史可查看、删除单条或清空；扫描结果逐项确认后再清理
- 扫描过程只读，不会自动删除任何内容

#### ③ 磁盘清理
- 扫描用户临时文件、Windows 临时文件、Edge / Chrome / Firefox 缓存、错误报告、缩略图缓存、Windows 更新缓存等
- 显示每类可释放的空间大小，按类别勾选清理
- 以比例条展示磁盘占用概览和可用空间
- 「系统清理…」可打开 Windows 自带磁盘清理，处理 Windows.old 等高级项目
- 提供回收站查看与清空入口

#### ④ 开机自启动管理
- 列出注册表 `Run` 项、启动文件夹和任务计划程序中的自启动项目
- 自动过滤系统维护任务，避免列表被无关项目淹没
- 一键禁用 / 启用，禁用前自动备份配置，随时可以恢复
- 支持打开启动项所在位置；系统级项目需要管理员权限

---

### 安全设计

这个工具的原则是「先扫描、再确认、可恢复」：

- 所有扫描操作只读，不会偷偷改动系统
- 删除文件前必须勾选并二次确认
- 删除的文件一律先进入**回收站**，不会直接抹掉
- 不扫描桌面、文档、下载等个人文件夹，也不会删除个人目录整体
- 自启动项和注册表改动会先备份到 `%LOCALAPPDATA%\PCHelper`，可一键恢复
- 所有操作写入 `actions.log`，方便事后追溯
- 默认以普通权限启动；需要时再切换到管理员模式

---

### 使用方法

1. 下载 `电脑小助手.exe`，放到任意文件夹
2. 双击运行；默认普通权限即可使用大部分功能
3. 需要管理系统级启动项或任务计划程序时，点右上角「切换到管理员模式」，并在 UAC 提示中点击「是」
4. 在功能页里按需扫描、勾选、确认
5. 清理完成后，确认回收站里没有误删内容，再点「清空回收站」彻底释放空间

> 提示：本工具不内置 Geek Uninstaller。它是第三方商业软件，直接捆绑有授权风险。这里实现的是同类核心能力：调用官方卸载程序 + 残留扫描 + 逐项确认清理。

---

### 目录说明

本仓库只发布可直接运行的程序和说明文档，不包含源码。

| 文件 | 说明 |
|---|---|
| `电脑小助手.exe` | 中文版主程序，单文件绿色版 |
| `PC Helper.exe` | 英文版主程序，单文件绿色版 |
| `README.md` | 本说明文件（中英双语） |
| `SHA256.txt` | 程序文件校验值 |
| `version.json` | 最新版本信息，供程序内「检查更新」读取 |

---

### 更新记录

#### v1.5.1
- 修复扫描历史卸载残留时可能弹出 WinError 206（文件名或扩展名太长）的问题
- 历史残留扫描改为只列有明确证据的项目：卸载历史、失效卸载登记、指向已删除程序的快捷方式
- 不再把正常软件目录、系统目录和临时目录误报为卸载残留

#### v1.5
- 应用扫描覆盖注册表、微软商店与无卸载登记的绿色软件目录
- 卸载完成后自动深度扫描残留，并把卸载记录写入历史
- 深度扫描新增日志 / 缓存、快捷方式、注册表启动项与卸载登记残留
- 新增「强制删除」：二次警告与确认后永久删除顽固残留，系统关键路径拒绝操作
- 新增「卸载残留」页签：按卸载历史与智能扫描查找以前卸载软件的遗留内容

#### v1.4
- 新增「检查更新」：手动从 Gitee 仓库读取最新版本，发现新版本时提示并打开项目主页
- 加入 version.json 版本描述文件，更新检查更稳定
- 默认改为普通权限启动，需要时再切换到管理员模式
- 自启动管理覆盖任务计划程序；新增微软商店应用卸载入口
- 清理范围新增 Firefox 缓存、Windows 更新缓存与磁盘占用可视化

#### v1.2
- 界面重构：深色侧边栏导航 + 总览仪表盘，替代原来的顶部页签
- 新增「一键体检」：一次完成应用、缓存、自启动项扫描，并汇总到总览
- 四张统计卡片：已装应用、桌面图标缺失、可清理空间、开机自启动
- 新增首次使用引导、使用说明、操作日志、项目主页入口
- 高 DPI 适配，窗口按屏幕尺寸自适应并居中
- 界面异常自动写入操作日志并提示，不再静默失败
- 表格支持隔行底色、空状态提示，危险操作按钮改为红色样式

#### v1.1
- 扫描速度提升：应用与快捷方式扫描从约 7.5 秒降到 0.5 秒级
- 四个页签改为复选框列表，支持全选 / 全不选、实时勾选计数、双击切换
- 应用列表新增关键词搜索
- 新增「清理失效桌面图标」功能
- 卸载残留、自启动项新增「打开位置」
- 删除注册表残留前自动导出 JSON 备份
- 新增程序图标和 exe 版本信息

#### v1.0
- 实现桌面图标检测与恢复、深度卸载残留清理、磁盘清理、开机自启动管理四大功能
- 适配桌面重定向 / OneDrive 桌面 / 多语言系统
- 运行时自动请求管理员权限

---

<a id="english"></a>

## English

### Download

[Download PC Helper.exe (English UI, v1.5.1, GitHub direct link)](https://raw.githubusercontent.com/wxy8866-SYS/Windows-PC-Helper/main/PC%20Helper.exe)

Alternative: [Chinese version (电脑小助手.exe)](https://raw.githubusercontent.com/wxy8866-SYS/Windows-PC-Helper/main/%E7%94%B5%E8%84%91%E5%B0%8F%E5%8A%A9%E6%89%8B.exe) · [Gitee Chinese version](https://gitee.com/wxy_05WXY/windows-pc-helper/raw/main/%E7%94%B5%E8%84%91%E5%B0%8F%E5%8A%A9%E6%89%8B.exe)

> This repository contains both language builds. Gitee hosts the Chinese build only.

> The GitHub link works anonymously. Gitee blocks anonymous downloads for files larger than 10 MB; if you see `large file require login for access`, sign in to Gitee first.

---

### What it does

#### Overview / Quick Check
- See four key metrics at a glance: installed apps, missing desktop icons, reclaimable space, and enabled startup items
- Run one quick check to scan apps, caches, and startup items together
- Left sidebar navigation for Desktop Icons, Deep Uninstall, Disk Cleanup, Startup Manager, and Uninstall Leftovers
- The "About" panel provides Check for Updates, operation log, and project homepage shortcuts

#### 1. Desktop Icons / Installed Apps
- Scan installed applications and compare them with desktop and Start Menu shortcuts
- Find apps that are still installed but no longer have a desktop icon
- Restore desktop icons from Start Menu shortcuts with one click; manually pick an `.exe` when needed
- Keyword search by name, publisher, or install location
- Clean broken desktop shortcuts after confirming
- Send selected apps directly to Deep Uninstall

#### 2. Deep Uninstall
- Scan all programs: registry uninstall entries, Microsoft Store apps, and portable apps without an uninstaller
- Launch the application's own official uninstaller; leftovers are scanned automatically afterward and recorded in history
- Scan leftover install folders, `AppData` / `ProgramData` directories, and registry entries
- Deep scan additionally covers logs / caches, shortcuts, registry startup entries, and stale uninstall records
- Review each leftover item, then clean selected files and registry entries
- Files go to the Recycle Bin, and registry entries are exported to a JSON backup before deletion
- Stubborn leftovers can be permanently deleted with Force Delete: two warnings and confirmations, and system-critical paths are always refused
- Includes an entry point for Microsoft Store apps; actual uninstall happens in Windows Settings
- Open the location of leftover files with one click

#### 5. Uninstall Leftovers
- Scan files, logs and registry entries left behind by software uninstalled in the past
- Uses this tool's uninstall history plus a heuristic scan for orphaned folders and broken shortcuts
- View, remove individual records or clear the uninstall history; review each scan result before cleaning
- Scanning is read-only and never deletes anything automatically

#### 3. Disk Cleanup
- Scan user temp files, Windows temp files, Edge / Chrome / Firefox caches, error reports, thumbnail caches, and Windows Update cache
- Show reclaimable space per category and clean only what you select
- Visual bar for disk usage and free space
- "System Cleanup…" opens Windows Disk Cleanup for advanced items such as Windows.old
- View and empty the Recycle Bin

#### 4. Startup Manager
- List startup entries from Registry `Run` keys, Startup folders, and Task Scheduler
- Filter out system maintenance tasks automatically
- Disable or enable entries with one click; configurations are backed up before disabling and can be restored anytime
- Open the location of a startup item; system-level changes require administrator rights

---

### Safety first

The design principle is **scan first, confirm next, keep it recoverable**:

- All scans are read-only and never change the system silently
- You must select items and confirm before anything is deleted
- Deleted files always go to the **Recycle Bin** first
- No scanning of Desktop, Documents, Downloads, or other personal folders
- Startup and registry changes are backed up to `%LOCALAPPDATA%\PCHelper` and can be restored
- Every action is written to `actions.log`
- Runs with standard user rights by default; elevate only when needed

---

### How to use

1. Download `电脑小助手.exe` and place it in any folder
2. Double-click to run; most features work with standard permissions
3. To manage system-level startup items or scheduled tasks, click **Switch to Administrator Mode** at the top right and accept the UAC prompt
4. Scan, select, and confirm in each section
5. After cleanup, check the Recycle Bin for anything you still need, then empty it to free space

> Note: Geek Uninstaller is not bundled. It is third-party commercial software and bundling it would create licensing risks. This tool implements the same core workflow: official uninstaller, leftover scan, and item-by-item confirmation.

---

### Repository contents

This repository contains only the ready-to-run executable and documentation, not the source code.

| File | Description |
|---|---|
| `电脑小助手.exe` | Chinese build, single-file portable app |
| `PC Helper.exe` | English build, single-file portable app |
| `README.md` | This bilingual readme |
| `SHA256.txt` | SHA256 checksum of the executable |
| `version.json` | Latest version metadata for the in-app update check |

---

### Changelog

#### v1.5
- App scan now covers registry entries, Microsoft Store apps and portable apps without an uninstaller
- Leftovers are scanned automatically after uninstall, and each uninstall is recorded in history
- Deep scan adds logs / caches, shortcuts, registry startup entries and stale uninstall records
- Added Force Delete: permanent removal after two warnings and confirmations, with system-critical paths refused
- Added Uninstall Leftovers tab: finds leftovers of previously uninstalled software via history and heuristic scan

#### v1.4
- Added Check for Updates: reads the latest version from the Gitee repository and opens the project homepage when a newer version is found
- Added `version.json` for more reliable update checks
- Changed default launch to standard permissions, with optional administrator mode
- Startup Manager now covers Task Scheduler; added a Microsoft Store app entry point
- Added Firefox cache, Windows Update cache, and disk usage visualization to Disk Cleanup

#### v1.2
- Redesigned UI with a dark sidebar and overview dashboard
- Added Quick Check: scan apps, caches, and startup items in one pass
- Four stat cards: installed apps, missing desktop icons, reclaimable space, enabled startup items
- Added first-run guide, usage help, operation log, and project homepage entries
- High-DPI support and screen-size-aware window placement
- UI exceptions are logged and reported instead of failing silently
- Striped table rows, empty states, and red styling for dangerous actions

#### v1.1
- Faster scanning: app and shortcut scan reduced from about 7.5s to around 0.5s
- Converted the four sections to checkbox lists with select all / none, live counts, and double-click toggling
- Added keyword search to the app list
- Added broken desktop shortcut cleanup
- Added "Open location" for uninstall leftovers and startup items
- Exported JSON backups before deleting registry leftovers
- Added application icon and executable version info

#### v1.0
- Implemented four core features: desktop icon recovery, deep uninstall leftovers, disk cleanup, and startup management
- Supported redirected desktops / OneDrive Desktop / multilingual systems
- Requested administrator rights at startup
