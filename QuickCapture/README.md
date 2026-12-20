# 闪念速记 Windows 版（Rust 重构）

用 Rust 重写的 **闪念速记** Windows 桌面客户端。数据格式、云端协议和加密方式与
原 Python 版 `D:\QuickCapture\windows\main.py` 保持兼容，原有 `notes.db`、
`settings.json`、`.qcbak` 备份和云端笔记都可以直接继续使用。

当前版本：**v3.20**

![浅色主界面](docs/screenshots/main-light.png)

## 主要功能

- 本地笔记：新建、编辑、保存、置顶、删除、回收站恢复 / 彻底删除
- 标签：横向标签栏、标签管理（新增 / 删除）、按标签过滤
- 搜索：按解密后的笔记内容过滤
- 加密笔记：
  - 普通笔记内容使用 `ENC:`（与 Python 版相同的固定密钥 XOR 流 + Base64）
  - 加锁笔记使用 `LOCK:`（密码派生 XOR 流）和 `SHA-256(password)` 校验
  - 支持打开旧版加锁笔记、保存时自动重新加密
- Markdown 预览：标题、粗体、斜体、行内代码、代码块、列表、引用、分割线
- 导出 / 导入：
  - `.qcbak` 加密备份（PBKDF2-HMAC-SHA256 + XOR）
  - `.txt` 纯文本
  - `.docx` Word 文档
- 云同步：
  - 登录、注册（Cloudflare Turnstile 浏览器验证）
  - 启动时自动下载合并
  - 手动全量上传 / 下载、今日同步次数、退出登录
- 数据统计：总数、标签分布、最近 7 天柱状图
- 设置：标签管理、统计、深浅色切换、检查更新、导入导出
- 更新检查：启动后台检查 + 手动检查
- 中文界面与字体：优先加载系统的“微软雅黑 UI”，控件尺寸/配色/圆角尽量对齐
  customtkinter 版
- 数据迁移：首次启动时把 `%APPDATA%\QuickCapture` 的旧数据复制到程序目录

## 与 Python 版的变化

- **不再包含守护进程**：Rust 版不会生成、启动 `QuickCaptureDaemon.exe`，也不会
  写入 `.watchdog`。启动时会清理旧版残留的 `.watchdog` 标记。
- 对话框为应用内模态窗口，不再打开独立的 Tk Toplevel 窗口；功能、尺寸和控件
  布局尽量保持一致。
- 标签颜色改为确定性哈希，不再依赖 Python 每次启动随机化的 `hash()`。
- 修复了标签栏可能出现空白/滚动位置异常的问题，搜索框占位文字正常显示。
- 更新检查只在远端版本号确实更高时提示，避免服务器回退版本号时误报“新版本”。
- 回收站的单条“彻底删除”增加确认框。
- 修正了 Python 版自动同步在非主线程访问 SQLite 的问题（Rust 版所有数据库操作
  都在 UI 线程完成）。
- 导出 docx 为未压缩 zip（内容仍为标准 docx，可用 Word / python-docx 打开）。
- 如果锁定笔记被误删除，回收站里不会直接显示 `LOCK:` 密文，而是显示
  “内容已锁定”。
- 主界面换行、标签栏、滚动条等细节有少量视觉调整（例如搜索框占位文字正常显示），
  整体配色、尺寸和控件位置仍尽量对齐原版。
- 提示信息会写入程序目录下的 `quickcapture-panic.log`（仅发生 panic 时），方便排查。

## 数据兼容性

- `notes.db`：表结构、`ENC:` / `LOCK:` 内容、`locked_hash`、`updated_at` 等字段
  与原版一致；首次打开会自动补 `updated_at` 列并把旧明文内容迁移为 `ENC:`。
- `settings.json`：保留未知字段（例如 `last_sync`），读写格式与原版一致。
- 云端同步：请求头、`User-Agent`、API 路径、字段名与 Python 版一致；`turnstileToken`
  等注册参数也保持一致。
- `.qcbak`：可直接用 Python 版 `decrypt_backup` 解密，反之亦然。
- 加密算法为了兼容旧数据而保留，属于兼容格式，不适合作为高安全要求下的现代
  加密方案。

## 构建

环境要求：

- Windows 10/11 x64
- Rust 1.80 及以上（本机使用 `rustc 1.100.1`，`x86_64-pc-windows-gnu`）
- 运行时依赖 Windows 自带的 `winsqlite3.dll` 和系统 TLS（native-tls / SChannel）
- 使用 GNU 工具链时需要一个可用的 MinGW-w64 `dlltool`（`windows-sys` 生成
  import library 时需要）；使用 MSVC 工具链则可直接用 Visual Studio 生成工具
  构建
- 依赖已锁定在 `Cargo.lock`

```powershell
cd D:\QuickCapture\rust
.\build.ps1
```

（`build.ps1` 只是设置本机 `D:\Rust` 工具链的环境变量后执行
`cargo build --release --bin QuickCapture`；普通环境也可以直接
`cargo test --lib` + `cargo build --release --bin QuickCapture`。）

产物位于 `target\release\QuickCapture.exe`。`build.rs` 会把预编译的
`assets/app_res.o` 链接进 exe，因此不需要在构建时运行 windres。

> 本机环境的说明：`.cargo/config.toml` 使用 USTC crates.io 镜像并固定
> `linker = "rust-lld"`。如果改用 MSVC 工具链请删除对应的
> `[target.x86_64-pc-windows-gnu]` 配置或使用 `--target` 指定目标。
>
> 资源对象来自 `assets/app.rc`（图标 + manifest）。修改图标或 manifest 后，需要
> 用任意 Windows 资源编译器重新生成 `assets/app_res.o`，例如 MinGW：

```powershell
cd assets
windres -J rc -O coff -i app.rc -o app_res.o
```

## 运行 / 部署

1. 把 `QuickCapture.exe` 与原有的 `notes.db`、`settings.json` 放在同一个目录。
2. 直接运行 `QuickCapture.exe`。不需要 Python、`icon.ico` 或其它 DLL。
3. 不再需要 `QuickCaptureDaemon.exe`；该文件已从最终部署目录移除。

当前机器的最终部署位置为 `D:\QuickCapture\windows\dist\set\QuickCapture.exe`。
原来 Python 版的 `QuickCapture.exe`、`QuickCaptureDaemon.exe` 和 `kill.bat` 已备份到
`D:\QuickCapture\windows\dist\python_backup_3.20\`，需要回退时可直接恢复。

调试时可用环境变量 `QUICKCAPTURE_DATA_DIR` 指定数据目录（正常使用不需要）。
程序默认把数据写到 exe 所在目录，与 Python 版行为一致。

## 目录结构

```
src/
  main.rs              程序入口、窗口/图标、panic 日志
  lib.rs               核心库入口
  db.rs                SQLite（动态加载 winsqlite3.dll）、笔记仓库、云合并
  crypto.rs            ENC/LOCK 加密、SHA-256
  backup.rs            qcbak 加密备份
  cloud.rs             云端 API 客户端
  http.rs              native-tls HTTP Agent
  html.rs              HTML ↔ 纯文本
  import.rs            文本导入解析
  export.rs            txt / docx 导出
  markdown.rs          Markdown 规则解析
  settings.rs          settings.json 读写
  paths.rs             数据目录、旧数据迁移
  turnstile.rs         注册用 Turnstile 本地回调服务
  version.rs           版本检查与比较
  ui/
    app.rs             主窗口、编辑器、事件处理和异步消息
    modals.rs          登录、同步、设置、回收站、统计、标签、预览等模态窗口
    theme.rs           颜色、字体、全局样式
    widgets.rs         自绘按钮与输入框
assets/
  icon.ico, icon.png, icon_64.rgba
  app.rc, app.manifest, app_res.o
build.ps1              本机一键构建脚本
build.rs               链接 Windows 资源对象
docs/screenshots/      使用演示数据生成的界面截图
```

## 备注

- 程序会优先加载 `C:\Windows\Fonts\msyh.ttc`（Microsoft YaHei UI，索引 1），
  缺失时回退到其它中文字体和 egui 默认字体。
- 网络请求有 15 秒超时；Turnstile 验证最长等待 120 秒。
- API 地址：`https://qc.685132.xyz`；更新检查：`https://www.685132.xyz/update/check.txt`。
- `QUICKCAPTURE_API_BASE` 环境变量仅用于开发测试，可把 API 指向本地 mock 服务。
