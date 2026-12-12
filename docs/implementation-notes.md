# 实现笔记

本文档记录把 Atuin 改造为 shell 进程内插件过程中的关键实现细节与踩坑记录。

## 1. Atuin 内部改造

### 1.1 常驻 Session 使用 multi-thread tokio runtime

`crates/atuin/src/session.rs` 持有一个多线程 `Runtime`：

```rust
let runtime = tokio::runtime::Builder::new_multi_thread()
    .worker_threads(8)
    .enable_all()
    .build()?;
```

选择 multi-thread 的原因：shell precmd 中的 `atuin_history_end` 必须等价于
官方的 `(atuin history end ... &)`。如果使用 current-thread runtime，
`runtime.spawn()` 只是把任务放进本地队列；builtin 返回 zsh 后没有
`block_on` 继续驱动 runtime，任务要等下一次 FFI 调用才真正执行——不是真正的
fire-and-forget。多线程 runtime 的 worker 会在 builtin 返回后立即消费任务。

对“worker 线程污染 zsh 主线程 / 难以卸载”的应对：

1. **不保留全局 TLS，也不保留全局错误槽**：FFI crate 不使用 `thread_local!`，
   错误直接作为返回值（`char *`，NULL = 成功）返回给调用方
2. **fork guard**：`$()`、`&`、管道等 fork 子进程在触碰 runtime 前被拒绝
3. **显式 shutdown**：`Session::drop` 在 Session 自己的 tokio runtime 内
   等待在途 history_end 计数归零，再关闭 SQLite pool，最后才 `shutdown_timeout(10s)`
4. **线程数受控**：`worker_threads(8)`，一个 shell 只常驻少量 worker

`Session::drop` 的调用链：

```text
zmodload -u / Remove-Module
  → cleanup_ / OnRemove
  → atuin_shutdown
  → Session::drop
  → runtime.block_on:
       等待 in-flight history_end 计数器归零（不保存 JoinHandle 列表）
       history.db pool close           # 等待 sqlx worker
       records.db pool close           # 等待 sqlx worker
       Settings::close_meta_store()    # 等待 meta.db 的 sqlx worker
  → Runtime::shutdown_timeout(10s)     # 等待 tokio worker 退出
  → dlclose
```

这里刻意**不再使用 `futures::executor::block_on`**：关闭数据库的动作全部在
Session 自己的 tokio runtime 内完成，避免为卸载路径引入额外 executor /
thread-local 状态。同时使用 `AtomicUsize + tokio::sync::Notify` 只记录在途
`history_end_async` 数量，而不是保存每个 `JoinHandle`，避免长生命周期 shell
中 `pending` 集合无限增长。

sqlx SQLite 连接不是 tokio task，而是自己的 `sqlx-sqlite-worker-*` 线程。
仅关闭 tokio runtime 后 zsh 仍会残留 3 个 sqlx 线程（history / records /
meta 三个 pool）。`Session::shutdown` 必须逐个 `pool.close().await`。
meta store 由 `Settings` 的进程级 `OnceCell` 持有，无法原地重建；为支持
`zmodload -u` 后重新 `zmodload`，其全局缓存改为可替换的
`OnceLock<Mutex<Option<Arc<MetaStore>>>>`，`close_meta_store()` 取出旧 store
关闭，下一次 `meta_store()` 再建新 pool。

### 1.2 Settings::new 与 meta store 的隐式依赖

`Session` 最初使用：

```rust
Settings::builder()?.build()?.try_deserialize()?
```

这**不会**注册 `Settings::host_id()` 需要的全局 meta store 配置。
在 `history_end` 需要把加密 record 写入 records.db 时，第一次调用 `Settings::host_id()`
会报 `meta store config not set — Settings::new() has not been called`。

正确写法是直接调用 `Settings::new()?`，它内部执行同样的配置解析并注册 meta store。

`Session::new()` 不接受 data-dir 参数，完全依赖 `Settings::new()` 解析出的
`settings.db_path` / `record_store_path` / `key_path` / `settings.data_dir`，因此
`ATUIN_DATA_DIR`、`ATUIN_HOME`（18.24 起的统一目录）、XDG 与 config.toml 中的
`data_dir` 都按官方优先级生效，FFI 也无法覆盖它。
底层 `Session::new_with_datadir(Option<&Path>)` 保留下来：FFI 内的私有辅助函数
`atuin_init_with_datadir` 在测试里显式传目录，让每个单元测试拥有独立
数据目录；导出符号 `atuin_init` 只是以 `NULL` 调用它，所以 shell 侧
始终跟随配置。

因为 meta store 是进程级全局状态（`Settings` 现在每个实例都带 `data_dir`，但
meta 池仍是进程内唯一），FFI 只维护
**一个进程级 session**（`static SESSION: Mutex<Option<SessionHandle>>`，命名与
starship wrapper 的 `ssp_init` / `ssp_shutdown` 对齐）：`atuin_init` 幂等
（已有 session 时成功且保留原 session）、`atuin_shutdown` 幂等、其余导出在无
session 时报 `session is not initialized`。`SESSION_PID` 原子变量放在锁之外，
fork 子进程无需先拿锁即可被拒绝。
所有调用由同一把锁串行化；`history_end(sync=0)` 的 spawned future 只捕获克隆的
Arc，因此调用返回即释放锁，而 `search_interactive` 在 TUI 期间持锁（等价官方
前台进程）。这也是为什么之前为多 session 加的 `LIVE_SESSIONS` 计数被移除：
单 session 下 `Drop` 可以无条件关闭 meta store。

### 1.2.1 shutdown → init 与进程级静态变量

单 session 允许 `atuin_shutdown()` 后重新 `atuin_init()`。为避免第二次 init 复用到上一次进程状态，
`Session::Drop` 调用 `Settings::shutdown_process_state()`：

- `close_meta_store()` 关闭 meta.db 的 sqlx worker 并把全局槽置空，下一次
  `meta_store()` 重新打开连接池。上游 18.24 把 `meta_store` 从静态方法改成
  `&self` 并用函数内 `OnceCell` 缓存，我们保留了可清空的
  进程级 `Arc<MetaStore>` 槽（`META_STORE: RwLock<Option<Arc<_>>>`），否则
  `dlclose` 前无法 join 它的 worker；
- 上游 18.24 删除了 `DATA_DIR` / `META_CONFIG` 这两个进程级路径缓存：`data_dir`
  现在是 `Settings` 的字段、`meta_store()` 直接从 `self` 取路径，所以每次
  `Settings::new()` 都会按 `ATUIN_DATA_DIR` / `ATUIN_HOME` / config.toml 重新解析，
  不会出现 history.db 用新目录、meta.db 留在旧目录的分裂状态（这段逻辑已随
  rebase 移除）；
- `reset_tui_input()` 释放 `in_process_event` 里缓存的终端句柄与缓冲输入，
  避免上一个 session 的 fd 与残留输入泄漏到下一个 session 或 `dlclose` 之后。

其余静态变量（`theme` / `history::all_user_author_filter` 的 `LazyLock`、
`atuin_domain::ATUIN_VERSION`、`DEFAULT_*_URL`）都是不可变缓存，destroy→create 无影响；
`settings/watcher.rs::SETTINGS_WATCHER` 只被 daemon 使用，不在本集成路径。

### 1.3 history_end 的本地记录链

官方 `atuin history end` 的本地路径不只更新 `history.db`：

```rust
db.update(&h).await?;
history_store.push(h).await?; // 加密后写入 records.db
```

常驻 Session 在启动时创建 `HistoryStore` 并缓存 host id 与 key，
避免每条命令重新读取。网络 sync 与 daemon 分支仍由官方二进制承担。

### 1.4 feature 是纯加法的

- 默认构建不包含 `in-process`，官方行为不变
- `crates/atuin/src/lib.rs` 让 `atuin` 二进制 crate 同时可作为 library
  使用；`#[cfg(feature = "in-process")] pub mod session;` 只新增进程内会话
- `Session` 不再在 `atuin-client` 中重复实现 history/search/TUI，而是调用
  `crates/atuin/src/command/client/{history,search}/...` 中的上游命令代码，
  同步上游功能时只需要跟上 CLI 实现

### 1.5 上游 v18.23.0 → v18.24.1 变更审阅

v18.24 是一个跨度很大的版本（153 个提交），大部分是 AI sessions/threads、
octavo、output capture、daemon 与 server 的内部演进。与进程内集成相关的部分如下。

**已适配**：

| 变更 | 处理 |
|---|---|
| `Settings::meta_store`/`host_id`/`last_sync`… 由静态方法改为 `&self`；`Settings` 去掉 `Clone` | rebase 时改为 `&self` + 进程级可清空 `Arc<MetaStore>`；`Settings` 重新 `derive(Clone)`，供 `Session::search` 复制一份应用 per-call override |
| `Settings.data_dir` 从 `Option<String>` 改为 `PathBuf`，删除 `effective_data_dir`/`DATA_DIR`/`META_CONFIG` | 删除对应静态缓存；路径全部来自 `Settings` 实例（见 1.2.1） |
| `current_context(settings)`、`OptFilters::{timezone, dialect}`、`ThemeManager::from_settings`、`interactive::history(&Arc<Settings>)` | `session.rs` 按新签名调用 |
| `history start` 重构为 `make_starting_history` + `handle_start(db, &h)`；`end_history_entry` 改 `&Arc<Settings>` | 保留我们的 `handle_start_with_cwd` 薄封装（显式 cwd），其余走上游结构 |
| **输出捕获标记协议**：OSC 133 → `\033]18188735;C|D;…\a`，旧 pty-proxy 保留 OSC 133；不再包裹 PROMPT/RPROMPT | **zsh 插件已移植**（`__atuin_mark_output_start/end` + `__atuin_needs_osc133_reset`），并加了 5 项插件测试 |
| **`ATUIN_HOME` 统一数据目录**（默认 `~/.atuin`，存在旧 XDG 数据时沿用） | 无需改代码：`Session` 一直跟随 `Settings`；文档已更新（`ATUIN_DATA_DIR` 仍作为 `data_dir` 的 env 覆盖生效） |
| **secrets 过滤扩展**：新增已知格式（GitHub/Slack/云 key…）、`*_PASSPHRASE=`、HashiCorp token | 无需改代码：进程内 `history_start` 走同一个 `History::should_save` → `contains_secret`。新增 C# 回归测试锁定该行为 |
| `accept-cd` / `return-cd` 键位动作 | 无需改代码：TUI 通过既有 `__atuin_accept__:` 协议返回 `cd -- '<cwd>'`（PowerShell 为 `Set-Location -LiteralPath`），插件用 `ATUIN_SHELL=zsh|powershell` 让上游按对应 shell 转义 |

**相关但进程内不提供（有意跳过）**：

- `atuin-ai-resume` / `atuin threads resume --shell-widget` widget：依赖 AI session
  捕获、`threads.db` 与 daemon，本模块只做历史搜索；插件不定义该 widget，用户仍可
  用官方 `atuin init zsh` 的对应 widget（两者可共存）。
- octavo 上传、output capture（`atuin pty-proxy` 本体）、MCP、`atuin config disable`
  （只影响 daemon/threads/octavo）、daemon 的 hook 超时与记录写入顺序、server/sync
  的认证与密码文件、bash/fish/nushell/xonsh 模板：都与进程内路径无关。
- `ATUIN_*` 环境变量覆盖 config.toml（#4438）：我们的插件只设置 `ATUIN_SHELL` /
  `ATUIN_SESSION` / `ATUIN_SHLVL` / `ATUIN_HISTORY_ID`，它们不是 `Settings` 字段或
  会被忽略；`ATUIN_DATA_DIR`/`ATUIN_CONFIG_DIR` 的既有语义不变。

### 1.5.1 上游 v18.24.2 → v18.28.0 变更审阅

v18.24.2 之后每个版本都在 `in-process` 分支上跟随 rebase，本节记录与进程内
集成相关的那部分（其余是 threads/MCP/octavo/daemon 的内部演进，进程内
feature 不包含）。**已适配**：

| 变更 | 处理 |
|---|---|
| 18.24.2：`Settings.data_dir`/`key_path` 改为 `AbsPathBuf`，`db_path`/`record_store_path`/`meta.db_path` 改为 `DbLocation` | `session.rs::new_with_datadir` 用 `AbsPathBuf::new` + `resolve` + `DbLocation::File` 钉住显式数据目录；FFI 锁同时升到 tokio 1.54.1（`AsyncFd::register`） |
| 18.24.4：删除 `print_error`（改用 `error::CliError`）；`interactive::history` 增加 `&Held` 消息 sink | `lib.rs` 新增 `mod error;`；`session.rs` 把 `Held` push 进 `userio::log::SINK` 并传给 TUI，实现每会话输出捕获 |
| 18.24.5：新增 `bind_ctrl_r`/`bind_up_arrow` 设置，`init` 计算后再按 shell 应用 `ATUIN_NOBIND` | 新增 `atuin_bindings` 导出；zsh `module.c` 写入 `$ATUIN_BIND_CTRL_R`/`$ATUIN_BIND_UP_ARROW`，pwsh 暴露 `Session.Bindings()`；两边的绑定逻辑据此决定是否绑定 |
| 18.24.6：TUI 的 what's new 覆盖层（`whats_new::dismisses`/`had_input`） | 事件循环保留上游的 `had_input`/`dismisses` 逻辑，只把事件源换成 `input_event_read()`；"已读"状态写 meta store，随会话的隔离数据目录走，插件无需处理 |
| 18.24.8：`config` 未知键告警（#4727，`settings/{aliases,unknown_keys}.rs`，`validate_str` 返回 `UnknownKeys`） | 只在 `atuin config`/`atuin config check`/`atuin doctor` 里使用，进程内路径不经过；`Settings::new()` 行为不变，`new_with_datadir` 的钉路径逻辑不受影响 |
| 18.25.0：时间处理从 `time` 迁移到 `jiff`（#4765）：`History.timestamp` 变成 `jiff::Timestamp`，`Settings.timezone`/`TimeZoneSpec` 变成非 `Copy` 的 DST-aware 时区 | `session.rs::search` 把 `settings.timezone` **clone** 进 `OptFilters`（原来按值 move，新类型不再 `Copy`）；其余（历史写入、TUI 预览、相对时间）都由上游内部处理，`make_starting_history` 仍不传显式时间 |
| 18.25.0：删除 `theme.max_depth`/`theme.debug`，`ThemeManager::from_settings` 移除（#4755） | 交互搜索改为 `ThemeManager::default()` + `load_theme(settings.theme.name)`，与 `atuin search` 一致；`[theme]` 现在只有 `name` |
| 18.26.0：剪贴板集中到 `atuin_common::clipboard`（#4836）：TUI 的 copy 键走 `clipboard::copy`，Linux 下由 `atuin __internal persist-clipboard` **helper 子进程**持有剪贴板，SSH 下退回 OSC 52；`atuin` crate 不再直接依赖 arboard | 进程内时当前进程是 zsh/pwsh，helper 会把 `/proc/self/exe` 当成 `atuin` 来启动，等于用 `__internal persist-clipboard` 调 shell。新增 `clipboard::copy_to_terminal`，Linux+`in-process` 直接发 OSC 52（与上游 SSH 路径一致）；macOS/Windows 仍走 arboard 直写（无需 helper）。helper 本身未改，CLI 行为不变 |
| 18.26.0：`history list/last/search` 新增 `--style json|ndjson`（`ListMode::from_flags` 多一个参数） | 进程内不经过 `Cmd::run`/`print_list`，`session.rs` 无影响 |
| 18.26.0：TUI 修复（窄终端布局、自定义列截断时的 preview、fuzzy ranking）、inspector 精确时间、theme 低对比度颜色、更多 secret patterns | 自动继承（TUI pty/搜索/secret 测试覆盖） |
| 18.27.0：`history start` 拆分：`make_starting_history(settings, …)` → `build_starting_history(…)`（只丢空命令/前导空格/NUL），设置相关处理移到 `History::prepare_for_storage`（strip、`history_filter`、`cwd_filter`、`secrets_filter`） | `handle_start_with_cwd` 改为同样的两步：先 `build_starting_history`，再 `prepare_for_storage(settings)`。否则进程内会绕过全部过滤（命令末尾空白、history/cwd 过滤、secret 过滤都会被存入库）——FFI 的 C#/zsh 测试里"含 secret 的命令返回 null"就是这个回归的网 |
| 18.27.0：新默认 feature `wrapped-gfx`（`atuin wrapped` 的 GPU/kitty/sixel 片头，`atuin-wrapped-gfx` 与 wgpu 仅在该 feature 下编译）、年底总结改版 | 进程内 FFI 不启用 `wrapped-gfx`；只有非可选的轻量 `atuin-wrapped-film`（driver feature）会进 FFI 依赖，wgpu 不会 |
| 18.27.0：secret 正则懒编译 + daemon 侧过滤、`store_failed` 对负 exit code/daemon 生效、搜索 TUI（空结果 ultracompact 提示、静态 preview 多行、Windows 才做 PowerShell 高亮）、FTS5 按 NUL 切分 | 自动继承（历史写入/搜索/TUI 都走上游代码；secret 过滤见上一行） |
| 18.28.0：设置新增 `[mcp] feedback`（`Settings.mcp`、`mcp_feedback_enabled()`，默认 true，只在官方 Hub 自动同步时生效） | 进程内不跑 MCP；`Settings::new()` 带上默认值即可，`new_with_datadir` 的路径钉法不受影响 |
| 18.28.0：时间区间解析重构（删除 `settings::RangeEnd`/`ParseRangeEndError`；新增 `Dialect::parse_range` + 顶层 `atuin_client::time_range` 模块） | 进程内搜索仍把 `--before`/`--after` 原始字符串交给 `OptFilters` 解析，`session.rs` 无 API 变化 |
| 18.28.0：CLI 错误不再打印两次（各 `run` 的 `#[instrument(err)]` 改为 `err(level = "debug")`） | 只是 CLI 日志级别；进程内不经过 `main` 的错误打印路径 |
| 18.28.0：threads.db 体积优化（二进制 UUID、去掉冗余索引、16 KiB 页 checkpoint）、sync index gap 修复、`atuin.lua` org 改为可函数、账号重置/登录密码隐藏、wrapped 习惯数据修正、bash 的 stty 静音、`atuin-common` 磁盘可用空间统计 | 不在 `in-process` feature 集，或不影响进程内路径（磁盘空间统计随 `atuin-common` 自动继承） |
| 版本号 18.24.6 → 18.28.0（18.24.7 … 18.28.0 release） | `ATUIN_VERSION` 从 checkout 的 `Cargo.toml` 自动派生，`atuin_version()` 跟随；`ATUIN_GIT_TAG` 与 `rust_src/Cargo.lock` 随之 bump（18.25 新增 `jiff` 并按上游锁钉 1.0.1；18.26 因剪贴板模块新增 arboard 及平台依赖；18.27 新增 `atuin-wrapped-film`；18.28 无新依赖，只跟随版本号） |

**相关但进程内不提供（有意跳过）**：daemon 搜索索引重构与竞态修复（#4730）、
`atuin pty-proxy` 在管道下不创建 pty、终端像素尺寸透传（#4734/#4619，进程内
不运行 pty-proxy）、移除旧 AI agent（#4764）与 `ctrl-]`→`ctrl-t` 的
`atuin resume` 绑定（进程内不绑定 AI resume）、`atuin setup` 重做与 Hub 登录
引导、octavo→hub 重命名与 `atuin.lua` Teams 配置、threads/MCP/Hermes/Amp 等
agent hook、nushell 的 helix 模式键位、`whats-new.txt` 文本更新（由上游 TUI
自带）；18.26 的官方模板改动（bash 延迟绑定、nushell、PowerShell 用
`[guid]::CreateVersion7()` 生成 `ATUIN_SESSION`）、mcfly 导入、`setup` 默认安装
agent mods、ai-harness、`gen_completions` 输出目录；18.27 的 `wrapped-gfx`
GPU 片头与年底总结改版、pty-proxy 的 Rex 集成、daemon 搜索索引重试、
threads/amp/copilot 解析、octavo 线程摘录、`setup` 拆分；18.28 的 MCP feedback
工具、`atuin.lua` 的 org、账号重置、threads.db 体积优化：进程内不走官方模板，
会话 UUID 由 FFI 会话提供，这些功能也都不在 `in-process` 的 feature 集里。

## 2. Rust FFI 层

### 2.1 Rust 2024 的 unsafe attribute

Rust 2024 edition 中 `#[no_mangle]` 是 unsafe attribute：

```rust
#[unsafe(no_mangle)]
pub extern "C" fn atuin_init() -> *mut c_char { ... }
```

### 2.2 fork guard

zsh 以下场景会 `fork()` 且不 exec：

| 场景 | 子进程运行 builtin? | fork guard |
| --- | --- | --- |
| `$(atuin_history_start ...)` | ✅ 危险 | 拒绝 |
| `atuin_history_start ... &` | ✅ 危险 | 拒绝 |
| `atuin_history_start ... \| cat` | ✅ 危险 | 拒绝 |
| `(atuin_history_start ...)` | ✅ 危险 | 拒绝 |
| `atuin_history_start ... > file` | ❌ 不 fork | 放行 |
| `cat \| atuin_history_start ...` | ❌ 不 fork（末位） | 放行 |

实现方式是在进程级 session 状态里记录创建时的 PID：

```rust
struct SessionHandle {
    session: Session,
    uuid: CString,
}
// 创建时的 PID 放在锁外的原子变量里，fork 子进程无需先拿锁即可被拒绝
static SESSION_PID: AtomicU32 = AtomicU32::new(0);
```

所有会触碰 tokio runtime 的入口先比较 `std::process::id()`。
`atuin_shutdown` 同样带 guard：fork 子进程不会 drop 父进程的 session。

### 2.3 输出指针先置 NULL

C 调用方常常复用同一个 `char **` 槽位。失败时如果保留上次的指针，
调用方可能误释放已释放的内存。所有带 out 指针的函数在参数校验**之前**执行：

```rust
if !id_out.is_null() {
    unsafe { *id_out = ptr::null_mut(); }
}
```

### 2.4 session UUID 不分配

最初 `atuin_session_uuid` 每次调用 `CString::new(...).unwrap().into_raw()`，
每次查询泄漏一个 CString。现在 UUID 在 session 创建时缓存到 `SessionHandle.uuid`，
调用方通过 out 参数拿到 session 持有的指针：

```rust
char *atuin_session_uuid(const char **out) {
    ...
    unsafe { *out = state.uuid.as_ptr(); }
    ptr::null_mut() // 成功
}
```

返回指针由 session 持有，文档明确“不可释放”。

### 2.5 错误直接作为返回值，不使用全局错误槽

FFI 不再维护 `Mutex<Option<CString>>` 或 `atuin_last_error`。每个可能失败的导出
都返回 `char *`：

- `NULL` = 成功；
- 非 NULL = Rust 分配的 UTF-8 错误信息，调用方用 `atuin_free` 释放。

辅助函数集中在 `ffi.rs` 开头（与 starship-native 风格一致）：
`string_into_c`、`error_string`、`panic_to_error`，以及把 panic 转成错误字符串的
`ffi_guard_error!`。这样每个调用自带错误值，没有共享可变状态，也就没有
TLS/全局析构器在 `dlclose` 后悬挂的问题；`with_session!` 宏把“取锁 → 取活动
session → fork 检查”集中在一处，锁中毒通过 `into_inner()` 恢复。

### 2.6 search 结果中的 NUL

命令历史是用户输入，可能包含任意字节（NUL 除外，因为 shell argv 是 C string）。
拼接结果时用 `CString::new` 失败则截断到第一个 NUL，而不是让整个搜索失败。

### 2.6.1 统一的 `Session::search` 与 C ABI

`Session::search(SearchOptions)` 是唯一的搜索入口，内部按 `SearchMode` 分派，
对齐上游 `atuin search` 的 `Cmd::run`：

- `SearchMode::NonInteractive`：走上游 query engine，返回
  `SearchResult::Entries(Vec<History>)`；
- `SearchMode::Interactive`：打开上游完整 TUI，返回
  `SearchResult::Interactive(Option<String>)`（`None` = 用户取消）。

`search_mode`/`filter_mode`/`shell_up_key_binding`/`keymap_mode` 会像 CLI 一样
先覆盖到 settings 副本，再进入对应分支；limit/cwd/authors 等非交互字段在
interactive 模式下被忽略。

C FFI 侧仍通过 `atuin_search_options_t` 传入非交互选项；`atuin_search` 只接受
`SearchResult::Entries`。`atuin_search_prefix` 对应 `search_prefix` 快速路径
（等价于 `search-mode=prefix + author=$all-user + limit=N`），zsh 的
`atuin_search_prefix` builtin 与 autosuggest strategy 直接使用它，不再绕通用
`atuin_search` + 参数拼装。

`atuin_search_interactive` 增加了 `shell_up_key_binding` / `keymap_mode` 两个参数
（`ATUIN_KEYMAP_MODE_*`），按参数选择最具体的快速路径：

| 条件 | 调用的 Session 方法 | 对应官方用法 |
| --- | --- | --- |
| `keymap_mode != auto` | `search_interactive_with` | vi widget：`atuin search -i --keymap-mode=vim-normal/vim-insert` |
| 仅 `shell_up_key_binding` | `search_interactive_up` | UpArrow：`atuin search -i --shell-up-key-binding` |
| 都没有 | `search_interactive` | Ctrl+R：`atuin search -i` |
| （非交互）`atuin_search_prefix` | `search_prefix(query, limit)` | autosuggest：`--cmd-only --author '$all-user' --limit N --search-mode prefix` |

zsh 侧由 `ATUIN_SEARCH_SHELL_UP_KEY_BINDING` / `ATUIN_SEARCH_KEYMAP_MODE` 参数传入，
插件里 UpArrow widget 设前者、vi widget 设后者；pwsh 侧由
`Invoke-AtuinSearch -ShellUpKeyBinding` 与
`Invoke-AtuinSearch -KeymapMode <AtuinKeymapMode>` 两个强类型参数直接传入
（官方 `-ExtraArgs` 字符串转发已移除，不再需要参数解析）。

### 2.6.2 会话统计（`atuin_stats`，对齐 starship_stats）

`Session` 内新增 `SessionStatsCounters`（`AtomicU64`）与 `created_at`，在
`history_start` / `history_end`(sync+async) / `search` / `search_prefix` /
`search_interactive_tui` 的关键点自增，`Session::stats()` 汇总为 `SessionStats`
快照（含 `in_flight_history_ends` 与 uptime）。FFI 导出 `atuin_stats(atuin_stats_t*)`
填充 C struct；zsh builtin `atuin_stats` 写 `ATUIN_STATS_*` 参数并（除非 argv
传 `-q`）打印摘要，argv `-v` 追加 interactive 明细；
C# 侧 `AtuinSession.GetStats()` / `GetStatsReport()`，psm1 提供
`Get-AtuinNativeStats`。因为计数器属于 session，destroy→create 后从零开始。

### 2.7 进程内交互式 TUI（`atuin_search_interactive`）

TUI 本身**不是重新实现**：`Session::search` 的 interactive 分支直接调用上游
`command::client::search::interactive::history()`，因此官方 TUI 的
tabs/inspector/预览、keymap、filter/search mode 循环等全部同步继承。

进程内特有的两个改动：

- **输出/终端由上游 `Stdout` 管理**：stdout 非 TTY 时自动落到 `/dev/tty`
  / `CONOUT$`，raw mode 与 alternate screen 由上游 RAII 恢复；panic 仍被
  `ffi_guard!` 隔离。
- **Unix 事件源替换为 `in_process_event.rs`**：上游默认的
  `crossterm::event` 会懒加载注册 SIGWINCH signal-hook，注册后永不注销。
  独立二进制无所谓，但在 `dlclose` 场景会留下指向已卸载代码的信号处理器，
  窗口一变尺寸就段错误。`in_process_event.rs` 只提供 `poll/read` 两个函数，
  内部自管 `/dev/tty` + `poll(2)` + 字节级 CSI/UTF-8 解析，并把解析结果翻译成
  crossterm `Event` 后交给上游状态机；窗口尺寸变化靠上游循环周期重绘感知。

  **为什么不直接调用现成的库？** 评估过三种"复用现成实现"的路径，结论是
  解码器必须自己维护，但**以 crossterm 的解析器为规范逐条对齐**：

  - `crossterm::event` 的 `parse_event` 是 `pub(crate)`，无法单独调用；而
    `crossterm::event::read` 会在 `event/source/unix/tty.rs` 里
    `signal_hook::low_level::pipe::register(SIGWINCH, ...)` 且永不注销——这正是
    本模块存在的原因，所以整条 crossterm 读取链路不可用。
  - `termwiz`（WezTerm）的 `InputParser` 是公开的字节流解析器、无信号处理器，
    但其解码只覆盖 legacy 序列（静态 `KeyMap` + UTF-8 + 鼠标），**不解码
    CSI-u/Kitty 协议**（`csi_u_encode` 只用于编码），而 kitty 协议正是我们
    必须支持的（上游会 push 对应的 enhancement flags）。
  - Ghostty 是 Zig 实现，不能在 Rust 里链接，只能作为**协议参考**；功能键码表
    与修饰键语义参考了 kitty 协议文档、Ghostty 的 input 解析以及 crossterm。

  因此解码器以 **crossterm 0.29 `event/sys/unix/parse.rs` 为规范**逐条移植
  （事件模型就是上游状态机消费的 `crossterm::event::KeyEvent`），并补上
  crossterm 自身缺失的 Kitty 功能键（如 F1–F12 的 57364–57375 区间）。

  **macOS 的 `/dev/tty` 陷阱（曾导致 TUI 卡死 + 100% CPU）**：macOS 上
  `/dev/tty` 是一个"克隆"设备（major 2, minor 0），`poll`/`select`/`kqueue`
  都对它无效（kqueue 直接返回 `EINVAL`），只有**具体的终端设备**
  （`/dev/ttysNNN`，major 16，也就是 stdin 指向的那个）才能被监听
  （见 crossterm issue [#996](https://github.com/crossterm-rs/crossterm/issues/996)）。
  之前直接 `open("/dev/tty")` + `libc::poll`，于是
  `input_event_poll(250ms)` 立刻返回 true、`read()` 又读不到字节，上游
  `interactive.rs` 的 `loop { read(); poll(ZERO) }` 就变成忙循环：界面停住、
  任何按键都收不到、CPU 100%。

  修复分两层：

  1. **fd 来源**：`Input::open` 在 macOS 上对 `STDIN/STDOUT/STDERR` 依次
     `isatty` + `ttyname` 拿到具体设备路径再打开（等价于 crossterm `tty_fd()`
     优先用 `STDIN_FILENO` 的做法；见 `terminal/sys/file_descriptor.rs`）。
     **不会再回退 `/dev/tty`**：kqueue 监听克隆设备会返回 `EINVAL`，那样只会在
     之后抛出一个难以理解的错误。设备节点打不开时（sandbox/chroot）改为
     **借用 stdin**（`Source::Borrowed`：只借 stdin，因为它是唯一保证可读的
     标准描述符；stdout 常常是只写的，而且把它设成非阻塞会破坏 TUI 自己的渲染。
     借用的描述符会在 `Drop` 里恢复 `O_NONBLOCK` 之前的 flags），它仍然是可监听
     的具体终端；三个描述符都不是终端时才返回带说明的错误。Linux/Windows 路径
     保持原样（`/dev/tty`），不影响已经验证正常的平台。
  2. **就绪检测**：改用 **mio**（`Poll` + `SourceFd` + `Interest::READABLE`），
     Linux 上走 `epoll`、macOS 上走 `kqueue`。mio 本来就在依赖树里
     （crossterm 的 `event/source/unix/mio.rs` 用的就是它），所以只是加了一条
     直接依赖，没有引入新的传递依赖；这也正好回答了"能不能复用 crossterm 的
     方法"——crossterm 0.29 **并没有**实现 kqueue（其源码里没有任何
     kqueue/kevent），它的办法就是换 fd + `filedescriptor` 的 `select` shim；
     而 crossterm 的**事件读取器我们不能直接调用**（它会注册永不注销的
     SIGWINCH signal-hook，这正是 `in_process_event.rs` 存在的原因，且
     `parse_event`/`tty_fd` 都是 `pub(crate)`），所以复用的是它内部同一套组件：
     mio + 具体终端设备。mio 是边沿触发（epoll `EPOLLET` / kqueue `EV_CLEAR`），
     因此每次就绪都必须排空，`drain()` 正是这么做的。
  3. 另外 `input.poll()` 会在报告就绪前先把字节读进缓冲区，保证"报了就绪就
     一定有数据"，从根上消除这类自旋；单测
     `poll_only_reports_ready_when_bytes_are_buffered` 守护该不变量。
  4. `Session::search_interactive_tui` 在 TUI **结束后**也会调用
     `reset_tui_input()`：借用的标准描述符要尽快恢复 flags，不能等到下一次搜索
     或 session 卸载（否则 zsh 会在非阻塞 stdin 上继续读）。

  该平台的特定代码已用 `cargo check --target x86_64-apple-darwin` 交叉验证
  （完整 atuin 会卡在 `zstd-sys` 的 C 构建脚本上，故用等价的最小 crate 验证
  `ttyname` + mio 注册 + `Input` 的 `Send` 约束）。

  解析范围与上游 TUI 启用的终端模式一致：

  - 按键（含 CSI/SS3 光标键、UTF-8）。内部不再用自定义 `Key` 枚举，而是直接
    构造 `KeyEvent { code, modifiers }`，**完整保留 Shift/Alt/Ctrl/Super/
    Hyper/Meta**：`alt-1..9`、`alt-b/f/d`、`ctrl-left/right`、`ctrl-delete` 都是
    上游默认绑定，早期版本丢掉修饰键后这些绑定全部失效；
  - `ESC <key>` 是 legacy 的 Alt/Option（metaSendsEscape）：解析 `ESC` 之后的
    内容并加上 `ALT`。早期版本把它当成裸 `Esc`，**按 Alt+任意键会直接关闭
    搜索**（在不支持 kitty 协议的终端上尤其明显）；
  - CSI-u / Kitty keyboard protocol (`ESC [ codepoint ; modifiers u`)：上游会
    push keyboard enhancement flags（`DISAMBIGUATE_ESCAPE_CODES |
    REPORT_ALL_KEYS_AS_ESCAPE_CODES | REPORT_ALTERNATE_KEYS`），支持该协议的
    终端（kitty/wezterm/foot 等）会用 CSI-u 上报所有按键；
  - Kitty **功能键**：裸 Shift/Ctrl/Alt/Super、CapsLock、PrintScreen、Pause 等
    上报为 BMP 私有区码位（`0xE000`–`0xF8FF`），映射为 `KeyCode::Null` 由上游
    忽略。早期版本走了 `char::from_u32`，导致**单独按 Shift 会往查询里插入
    一个私有区字符**（U+E061 等），打大写字母时出现乱码。小键盘
    （57399–57427）、F1–F35（57364–57398）、媒体键（57428–57440）按 crossterm
    的映射翻译成文本/`KeyCode`；事件类型 `:3`（release）直接丢弃（上游不请求
    event types，但容忍终端发送）；`:alternate` 只在按住 Shift 时生效；
  - SGR (`ESC [ < ... M/m`) 与 X10 (`ESC [ M ...`) 鼠标报告。上游会开启
    any-event mouse tracking，因此**必须**消费鼠标移动事件；否则它们会被
    误判为 `Esc` 直接取消 TUI。滚轮事件映射为 `ScrollUp`/`ScrollDown`，
    与上游 `handle_mouse_input` 的选择行为对接；不认识的按键上报为 `Moved`
    而不是丢弃整个事件流；
  - 括号粘贴 (`ESC [ 200 ~ ... ESC [ 201 ~`)：上游把它作为 `Event::Paste`
    插入查询而不是逐键执行，因此解析器会跨多次 read 收集完整 payload，并有
    1 MiB 上限（未终结的粘贴不会无限增长缓冲区）；
  - 完整但无法识别的 CSI 序列映射为 `KeyCode::Null`（上游忽略），避免未知
    终端报告意外触发 Esc 取消；
  - **不完整序列策略**：只有"缓冲区里恰好只有一个 `ESC`"才会在
    `PARTIAL_WAIT`(30 ms) 后当作 Escape；更长的未完成序列（`ESC [`、被拆包的
    SGR 报告、被拆包的 `ESC [ 200 ~`、半个 UTF-8 字符）会继续等待，最多
    `INCOMPLETE_TIMEOUT`(500 ms)，超时后作为 `KeyCode::Null` 整体丢弃。绝不会
    退化成 Esc（取消 TUI）或把后续字节当文本（污染查询）；
  - 非法 UTF-8（非法续字节、overlong、surrogate、超出 U+10FFFF）立即产出
    一个 U+FFFD 并只消费 1 字节，不会等待永远不会到达的字节；
  - 超大 CSI/SS3/SGR 序列（超过 `MAX_SEQ`=32 参数字节且仍未见结束字节）整体
    消费为 `KeyCode::Null`，不会把 `[` 和参数字节当文本泄漏进查询。
- **每次交互式搜索开始时清空输入缓冲区**（`Session::search_interactive_tui`
  调用 `reset_tui_input()`）：缓冲区是进程级全局的，上一次搜索残留的字节
  （取消后的 `[`、截断的报告、粘贴尾巴）否则会被当成下一次 Ctrl+R 的按键。
- Windows 上 `crossterm::event` 只做 `WaitForMultipleObjects` /
  `ReadConsoleInputW`，无回调无线程，所以仍直接走 crossterm 事件源；这里
  `reset()` 是 no-op（crossterm 没有公开的"清空待处理输入"接口）。

`enter_accept` 配置决定 Enter 是否返回 `__atuin_accept__:` 前缀；Esc /
Ctrl+C / Ctrl+G 返回取消，shell 保持原 buffer。

## 3. zsh 模块

### 3.1 头文件与链接

- 需要已 `./configure` 的 zsh 源码树生成 `Src/zsh.mdh` 与 `*.epro`
- 模块引用的 zsh 内部符号由宿主 `zsh` 二进制解析，因此链接参数为：
  - Linux: `-Wl,--allow-shlib-undefined -Wl,-z,lazy`
  - macOS: `-Wl,-undefined,dynamic_lookup`
- zsh 在所有平台硬编码模块后缀为 `.so`，macOS 上目标必须命名 `atuin_native.so`
- `INSTALL_RPATH`：Linux `$ORIGIN`，macOS `@loader_path`

### 3.2 metafy

Rust 返回的是 raw UTF-8。写入 zsh 参数前必须 metafy，否则非 ASCII 字节
会在 zsh 内部表示往返时损坏：

```c
static void set_str_param(const char *name, const char *val) {
    setsparam((char *)name, ztrdup_metafy(val ? val : ""));
}
```

### 3.3 变量传参的 builtin：用 zsh 变量交换输入输出

`module.c` 与 starship/zoxide 的 native 模块保持一致：history/search 类
builtin 不接收 argv，所有输入来自 zsh 参数，所有结果写回 zsh 参数；只有
`atuin_stats` / `atuin_version` 额外接受 `-v`/`-q` 这类纯显示标志。C 代码
不再自行解析 `--search-mode`/`--sync`/limit 等业务参数，复杂 argv 解析由
调用侧（zsh 脚本）用变量表达：

```zsh
# history start
ATUIN_HISTORY_COMMAND="$1"
ATUIN_HISTORY_CWD="$PWD"
ATUIN_HISTORY_ID=""
atuin_history_start >/dev/null 2>&1
export ATUIN_HISTORY_ID="${ATUIN_HISTORY_ID:-}"

# history end（默认 fire-and-forget；调试时设 ATUIN_HISTORY_SYNC=1）
ATUIN_HISTORY_EXIT="$EXIT"
ATUIN_HISTORY_DURATION_NS="${duration:-0}"
ATUIN_HISTORY_SYNC=0
atuin_history_end
```

完整协议：

| Builtin | 输入参数 | 输出参数 |
| --- | --- | --- |
| `atuin_history_start` | `ATUIN_HISTORY_COMMAND`, `ATUIN_HISTORY_CWD`, `ATUIN_HISTORY_AUTHOR`, `ATUIN_HISTORY_AUTHOR_KIND`, `ATUIN_HISTORY_INTENT` | `ATUIN_HISTORY_ID` |
| `atuin_history_end` | `ATUIN_HISTORY_ID`, `ATUIN_HISTORY_EXIT`, `ATUIN_HISTORY_DURATION_NS`, `ATUIN_HISTORY_SYNC` | — |
| `atuin_search` | `ATUIN_SEARCH_QUERY`, `ATUIN_SEARCH_MODE`, `ATUIN_SEARCH_FILTER_MODE`, `ATUIN_SEARCH_CWD`, `ATUIN_SEARCH_EXCLUDE_CWD`, `ATUIN_SEARCH_EXITS`, `ATUIN_SEARCH_EXCLUDE_EXITS`, `ATUIN_SEARCH_BEFORE`, `ATUIN_SEARCH_AFTER`, `ATUIN_SEARCH_LIMIT`, `ATUIN_SEARCH_OFFSET`, `ATUIN_SEARCH_REVERSE`, `ATUIN_SEARCH_INCLUDE_DUPLICATES`, `ATUIN_SEARCH_AUTHORS`, `ATUIN_SEARCH_SHELLS` | `ATUIN_SEARCH_RESULT` |
| `atuin_search_interactive` | `ATUIN_SEARCH_QUERY`, `ATUIN_SEARCH_SHELL_UP_KEY_BINDING`, `ATUIN_SEARCH_KEYMAP_MODE` | `ATUIN_SEARCH_SELECTED` |
| `atuin_stats` | （无输入参数；可选 argv `-v`/`-q`） | `ATUIN_STATS_*` |
| `atuin_session_id` | — | `ATUIN_SESSION` |
| `atuin_version` | （可选 argv `-q`） | `ATUIN_VERSION` |

`ATUIN_SEARCH_MODE` / `ATUIN_SEARCH_FILTER_MODE` 使用与 CLI 相同的字符串
（`prefix`、`fuzzy`、`global`、`session` 等）；`ATUIN_SEARCH_AUTHORS` /
`ATUIN_SEARCH_SHELLS` / `ATUIN_SEARCH_EXITS` / `ATUIN_SEARCH_EXCLUDE_EXITS` 是
zsh 数组（也接受标量，按单元素数组处理），分别对应上游可重复的 `--author` /
`--shell` / `--exit` /
`--exclude-exit`。`ATUIN_HISTORY_AUTHOR_KIND` 取 `user`/`agent`
（大小写不敏感），对应 `atuin history start --author-kind`。这样官方 autosuggest 的
`--author '$all-user' --search-mode prefix` 在 zsh 侧就是：

```zsh
ATUIN_SEARCH_QUERY="$1"
ATUIN_SEARCH_LIMIT=1
ATUIN_SEARCH_MODE=prefix
ATUIN_SEARCH_AUTHORS=('$all-user')
atuin_search
```

### 3.4 C shim 保持极薄

由于不再解析参数，`module.c` 只需要读取 zsh 参数、构造 C ABI 结构、
调用 FFI、把返回字符串写回 zsh 参数。原来的 `atuin_builtin_util.{h,c}` 和
`test_zsh_module_unit.c` 已删除，CMake 不再构建独立的 C 参数解析单元测试。

### 3.5 preexec 计时必须在 start 之前打点

如果分成两个 hook（先 start、后打点），`add-zsh-hook` 按注册顺序执行，
duration 恒为 0。最终 `_atuin_native_preexec` 内部先写
`__atuin_preexec_time`，再调用 `atuin_history_start`。

### 3.6 hook 的返回状态

preexec 的最后一条命令如果是 `[[ cond ]] || return`，在 cond 为假时会把
失败状态带回 hook，`set -e` 的脚本会因此提前退出。测试和 hook 函数都要以
显式 `return 0` 收尾。

### 3.7 与官方 `atuin init zsh` / `atuin init powershell` 的差异

插件与官方脚本行为一致的部分：

- zsh-autosuggestions：**无条件**定义 `_zsh_autosuggest_strategy_atuin_native`，
  并把 `"atuin_native"` 前插到 `ZSH_AUTOSUGGEST_STRATEGY`（变量未设置时直接设为
  `("atuin_native")`），因此插件在 zsh-autosuggestions 之前或之后 source 都生效。
  strategy 故意不叫官方的 `atuin`，避免与 `atuin init zsh` 安装的策略冲突；
  旧实现只在 `ZSH_AUTOSUGGEST_STRATEGY` 已存在时安装，属于与官方不一致的缺陷。
- 输出捕获标记使用官方同款 `__atuin_pty_proxy_owns_tty` 契约。18.24 起官方把
  OSC 133 换成了 `\033]18188735;C|D;…\a`（因为 OSC 133 与其它 prompt 工具冲突），
  并对旧 pty-proxy（`ATUIN_PTY_PROXY_ACTIVE=1`）保留 `133;C` / `133;D;<exit>;history_id=`。
  插件已同步：不再包裹 PROMPT/RPROMPT，旧 proxy 场景下首次命令前会发一个
  `133;B` 复位标记。
- 键位绑定尊重 `ATUIN_NOBIND`；pwsh 退出 TUI 后调用 `InvokePrompt` 并遵循
  `ATUIN_POWERSHELL_PROMPT_OFFSET`（未设置时按 prompt 行数推导）。
- 18.24.5 的 `bind_ctrl_r` / `bind_up_arrow`：官方 `init` 据此决定是否输出
  Ctrl+R / UpArrow 的绑定。插件通过新增的 `atuin_bindings` FFI/builtin 读取
  解析后的设置（zsh 写 `$ATUIN_BIND_CTRL_R` / `$ATUIN_BIND_UP_ARROW`；
  pwsh 用 `[AtuinNative.Session]::Bindings()`），两组键位分别受控；`ATUIN_NOBIND`
  仍是整体开关。没有 session 时（pwsh 延迟初始化、import 阶段）该接口直接解析
  `Settings::new()`，避免为了读两个布尔值提前打开数据库。

进程内无法提供、有意不做的官方功能（都需要外部 `atuin` 二进制 / daemon）：

- tmux popup 搜索（插件 `export ATUIN_TMUX_POPUP=false`，TUI 直接在当前终端绘制）；
- `atuin ai inline` 自然语言模式（`?` widget）；
- `atuin __internal prepare-search-index`（进程内 prefix search 直接查 SQLite）；
- PTY proxy 存活性探测以 `ATUIN_PTY_PROXY_ACTIVE` 近似：官方会再请求
  `atuin __internal pty-proxy-active` 确认 socket 存活，插件无法启动外部进程，
  但 proxy preamble 预设的 `__atuin_pty_proxy_owns_tty` 会被优先尊重。

### 3.7 非交互 shell 不注册 hook

在 `zsh -c` / 脚本中 source 插件时，preexec 会在每条 source 语句前触发
并携带空命令，污染测试历史。插件用 `[[ -o interactive ]]` 包住
`add-zsh-hook` 与 `zle -N` 注册。

### 3.8 交互式搜索 widget 不 fork

官方 widget 用 `output=$(_atuin_search_cmd)`，命令替换会 fork；进程内版本
直接调用 builtin：

```zsh
ATUIN_SEARCH_QUERY="$BUFFER"
atuin_search_interactive
```

builtin 把结果写入 `$ATUIN_SEARCH_SELECTED`（fork guard 只允许父进程），
widget 在返回后 `zle reset-prompt`，并按官方约定处理
`__atuin_accept__:` → `zle accept-line`。raw-mode TUI 退出后还要重新输出
`${zle_bracketed_paste[1]}`，与官方 widget 一致。

## 4. PowerShell 模块

### 4.1 LibraryImport 与自定义解析器

使用 .NET 7+ 源码生成器替代 `DllImport`。`LibraryImport` 需要 `partial` class，
字符串默认按 UTF-8 封送，AOT 友好。

`ATUIN_FFI_PATH` 用于显式指定 native 库；未设置时回退到默认解析
（程序集同目录）。CMake 会把 `libatuin_ffi.so` 复制到
`AtuinNative/bin/<Config>/net8.0`。

### 4.2 双环境块

Linux/macOS 上 PowerShell 的 `$env:` 和 .NET `Environment` 只更新 .NET
托管环境块，不调用 libc `setenv`。内嵌 Rust 通过 `std::env::var` 读取
`ATUIN_SHELL` / `ATUIN_SESSION` 会看不到。`AtuinEnvironment` 同时写两块：

```csharp
Environment.SetEnvironmentVariable(name, value);
if (!RuntimeInformation.IsOSPlatform(OSPlatform.Windows))
    _ = SetEnv(name, value, 1);   // P/Invoke libc setenv
```

### 4.3 模块 scope 与 global 函数

`atuin-native.psm1` 定义 `function global:PSConsoleHostReadLine`。该函数在
global session state 执行，无法直接访问模块私有函数。因此模块导入时保存
模块对象：

```powershell
$script:AtuinNativeModule = $ExecutionContext.SessionState.Module
```

global wrapper 再通过 `& $script:AtuinNativeModule { ... }` 调回模块内部。

### 4.4 OnRemove 清理链

模块移除时必须恢复 PSReadLine 入口并释放 native session：

1. 恢复/删除 `PSConsoleHostReadLine`
2. 清空 `ATUIN_SESSION` / `ATUIN_PID`
3. `Dispose()` native session → tokio `shutdown_timeout` → 释放 SQLite/key

集成测试会执行 3 次 import/remove 循环验证该路径。

### 4.5 进程内 TUI 的 PSReadLine 交互

模块导入时自动执行 `Enable-AtuinSearchKeys -CtrlR $true -UpArrow $true`
（等价于官方 init 脚本的最后一行），所以用户 source / Import-Module 后
Ctrl+R / UpArrow 立即可用，无需手动 bindkey。zsh 侧同样在交互 shell 中
安装官方 `atuin init zsh` 的整组默认 bindkey。

`Enable-AtuinSearchKeys` 的 Ctrl+R ScriptBlock 直接调用
`AtuinSession.SearchInteractive`。PSReadLine 在 handler 返回前不会读取输入，
因此 FFI 可以安全地在同一线程接管终端；返回后
`Set-AtuinCommandLine` / `AcceptLine` 恢复行编辑。pty 集成测试验证了这条
路径：Ctrl+R → TUI 打开 → Enter → 选中命令被 `AcceptLine` 执行。

pwsh 7.6 启动时会发送 ESC[6n 光标位置查询；pty 不是终端模拟器，必须由
测试应答，否则 PSReadLine 卡在启动阶段。

## 5. 构建系统

### 5.1 Cargo 增量构建

`add_custom_target(atuin_ffi ALL)` 每次构建都会跑 `cargo build`（cargo 自己秒退），
真正的 OUTPUT rule 挂在 `libatuin_ffi.so` 上，Ninja 只在输出缺失或依赖变化时执行：

```cmake
add_custom_command(
    OUTPUT "${FFI_SHARED}"
    COMMAND ${CARGO} build ${CARGO_RELEASE_FLAG}
    ...
)
```

### 5.2 Multi-Config

`CARGO_PROFILE_DIR`、`CARGO_RELEASE_FLAG`、`PWSH_OUT_DIR` 都通过
`$<IF:$<CONFIG:Release,...>` / `$<CONFIG>` 适配 Ninja Multi-Config 与 Visual Studio。
zsh 模块的 `LIBRARY_OUTPUT_DIRECTORY` 在 multi-config 下会自动追加配置子目录，
因此测试目标用 `zsh_src/build/$<CONFIG>`。

### 5.3 CMake 内联脚本的转义

zsh 测试逻辑不写进 CMake `COMMAND` 内联字符串。`${var}`、引号层级和
`$()` 在 CMake 与 zsh 两层展开下极易出错；统一提取为 `tests/*.sh`。

### 5.4 版本号、上游 pin 与依赖锁

三者的关系：

- **`ATUIN_GIT_TAG`**（CMakeLists 里的普通变量）：`ATUIN_SOURCE=AUTO` 时拉取的
  Atuin commit（也可以是 branch/tag）。它钉住的是**上游源码**，rebase
  `in-process` 之后要手动 bump；用普通变量而不是 cache，是为了让改文件里的 pin
  在已有 build 目录里也生效（一次性覆盖用 `-DATUIN_GIT_TAG_OVERRIDE=<commit>`）。
  本地 `ATUIN_SOURCE=…` 的 HEAD 与它不一致时只 warning。
- **`ATUIN_VERSION`**（CMake cache，空则自动）：从 `${ATUIN_SRC_DIR}/Cargo.toml`
  的 `version = "x.y.z"` 解析。`rust_src/build.rs` 通过环境变量拿到它（直接
  `cargo build` 时则自己读 `../atuin/Cargo.toml`），以
  `cargo:rustc-env=ATUIN_VERSION=…` 注入；`atuin_version()` 返回的就是它。
  Cargo 的 `[package].version` 只能是字面量，无法从依赖派生，所以
  `atuin-ffi` 自己的 crate 版本保持独立（当前 0.1.0），语义是 wrapper 版本。
- **`rust_src/Cargo.lock`**：bump 上游后必须刷新。v18.24.2 的 tty 助手用了
  tokio 1.54 的 `AsyncFd::register`，而旧锁停在 1.53.1，release 构建（FFI 的
  `default-features = false` 特性集）会直接编译失败。这个坑 debug 构建不会暴露，
  因为 atuin 仓库的 `cargo check` 用的是默认特性。
  刷新方式：在 `rust_src` 里直接 `cargo build --release`（或不带 `--locked` 的
  `cargo metadata`）。cargo 会把锁当作权威版本，只补新增/冲突的包，其余保持不动
  —— v18.24.8 的锁只补了 `serde_ignored` 和 `atuin-common/config`；v18.25.1 的
  `jiff` 迁移新增 `jiff`（按上游 `Cargo.lock` 钉回 1.0.1，而不是当时最新的
  1.0.2，保持与上游发布时验证过的版本一致）；v18.26.0 的剪贴板模块让 FFI
  （`default-features = false`）也编进 arboard 及 x11/wayland 依赖，锁一次只多
  该模块需要的包。不要用 `cargo update` 全量刷新：
  它会把几十个无关 crate 一起升级（见下一条 `locked-tripwire`）。
- **`--locked`**：CMake 里的 `cargo build`/`cargo test` 都带 `--locked`。这不是
  洁癖：上游 atuin 依赖 `locked-tripwire`（专门用来阻止不带 `--locked` 的
  `cargo install`），它的 `0.1.1002` 版本会在编译期 `compile_error!`，只有锁里
  的 `0.1.1` 是空 crate。`cargo update` 会把 0.1.1002 拉进来，必须
  `cargo update -p locked-tripwire --precise 0.1.1` 钉回去；`--locked` 保证
  构建不会重新解析依赖把 tripwire 打开，也让"更新了 pin 却忘记刷新锁"在
  构建时立即报错而不是静默换依赖。

## 6. 测试策略

| 层级 | 目标 | 工具 |
| --- | --- | --- |
| Rust 单元测试 | ffi.rs 全部导出函数 + TUI 状态机/编辑逻辑 | `cargo test` |
| C 系统测试 | dlopen 调用所有 FFI 导出，fork guard | `ffi_smoke` |
| zsh 集成测试 | 模块加载、history 往返、search、unload | `test_zsh.sh` |
| zsh 系统测试 | `$()`/`&`/管道/子 shell/进程替换后父进程仍可用 | `test_fork_zsh.sh` |
| zsh 生命周期测试 | 5 次 load/unload，检查线程数 | `test_unload_zsh.sh` |
| zsh 插件集成测试 | source 真实插件并驱动 hook | `test_plugin_zsh.sh` |
| zsh TUI pty 测试 | 真实按键驱动全屏 TUI、widget、取消与终端恢复 | `test_tui_zsh.py` |
| pwsh 单元测试 | Session/Environment 托管封装 | 无依赖 console runner |
| pwsh 集成测试 | Add-Type、manifest import、PSReadLine 恢复 | `test_pwsh.ps1` |
| pwsh TUI pty 测试 | SearchInteractive 选中/取消 + Ctrl+R handler | `test_tui_pwsh.py` |

运行方式见 `docs/testing.md`。

## 7. 跨平台移植注意

### Linux → macOS

- FFI 库后缀为 `.dylib`，zsh 模块仍为 `.so`
- 需要 `install_name_tool -id "@rpath/libatuin_ffi.dylib"` 重写 LC_ID_DYLIB
- zsh 可能使用长符号名（`boot_atuin_native` 而非 `boot_`）

### Linux → Windows

- zsh 模块不构建
- native 库为 `atuin_ffi.dll`，需要 MSVC Rust target
- PowerShell manifest 使用 `NestedModules` 加载 `AtuinNative.dll`
- `AtuinEnvironment` 只更新 .NET 环境块（Windows 无 libc setenv 问题）
