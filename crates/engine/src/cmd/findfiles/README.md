# crates/engine/src/cmd/findfiles

## Overview
`crates/engine/src/cmd/findfiles` implements a bounded, parallel, rules-filtered filesystem search engine for locating user files matching a caller-supplied `Visitor`. `rules.rs` defines `Rules`, which determines which directories are safe and appropriate to traverse (excluding OS system roots, installed application bundles/packages, app data directories, and shared user folders, while recognizing user home, temp, cloud storage, and Linux runtime/media locations) and normalizes Windows verbatim (`\\?\`) paths back to plain paths when safe.

`walk.rs` implements the asynchronous multi-threaded directory walker (`start`, `Search`, `Progress`, `Limits`, `End`) backed by a global thread-count pool (`POOL`, capped at 32 live threads total and 8 per search). It checks the root folder on a worker thread, enforces time/entry/folder/depth/file-read/hit budgets, skips symlinks and hidden or cloud-offline files, respects automation file-access scopes (`crate::file_access`), and isolates panics via `crate::guard::catch_panic`.

## Interface
- [rules.rs:Rules] Public struct configuring folder search boundaries (`home`, `user_content`, `refused`), with `pub fn system() -> Self` and crate-visible methods `listed`, `never_in`, `never`, `home_below`, `is_refused`, `refusal`, `refusal_unlisted`
- [rules.rs:plain] `pub fn plain(path: PathBuf) -> PathBuf` strips Windows `\\?\` / `\\?\UNC\` verbatim prefixes when portable
- [rules.rs:Siblings] `pub(crate) struct Siblings(u16)` bitmask of `SYSTEM_SIGNS` directory names (`of` under `#[cfg(test)]`, `note`)
- [rules.rs:Refusal] `pub(crate) enum Refusal` (`Apps`, `Shared`) explaining why a root folder is rejected
- [rules.rs:Listed] `pub(crate) struct Listed` holding lowercased directory metadata and detected system-root slice for rule evaluation
- [rules.rs:unprefixed] `pub(crate) fn unprefixed(p: &str) -> Option<String>` removes Windows `\\?\` and `\\?\UNC\` prefixes
- [rules.rs:without_verbatim] `pub(crate) fn without_verbatim(p: &str) -> Option<String>` unprefixes Windows paths only if all components are portable
- [walk.rs:Visitor] `pub trait Visitor: Send + Sync` defining `wants(&self, name: &str) -> bool`, `worth_reading(&self, _path: &Path) -> bool`, and `items(&self, path: &Path) -> Vec<usize>`
- [walk.rs:Limits] `pub struct Limits` (`Copy`, `Default`) specifying `seconds`, `entries`, `folders`, `depth`, `files`, `per_item`, `hits`
- [walk.rs:End] `pub enum End` (`Done`, `Found`, `Stopped`, `Time`, `Limit`, `Failed(String, &'static str)`)
- [walk.rs:Progress] `pub struct Progress` snapshot (`end`, `folder`, `hits`, `folders`, `files`, `read`, `skipped`, `unreadable`, `seconds`) with `state`, `stopped`, `error`, `failure`, and `keep_readable`
- [walk.rs:Search] `pub struct Search` handle for a running/completed search with `stop(&self)`, `progress(&self) -> Progress`, and `Drop` stopping the search
- [walk.rs:threads] `pub fn threads() -> usize` computing walker thread count from available parallelism and `vectorcraft_render::default_threads()`
- [walk.rs:threads_for] `pub(crate) fn threads_for(cpus: usize, render: usize) -> usize`
- [walk.rs:start] `pub fn start(folder: PathBuf, rules: Option<Rules>, limits: Limits, threads: usize, items: usize, visitor: Arc<dyn Visitor>) -> Result<Search, String>`
- [walk.rs:Pool] `pub(crate) struct Pool` (`new`, and `live` under `#[cfg(test)]`) bounding total concurrent walker threads
- [walk.rs:start_in] `pub(crate) fn start_in(...) -> Result<Search, String>` starting a search against a specific `Pool`

## Invariants
- [rules.rs:MAX_SIBLINGS] `folder_siblings` reads at most `100_000` directory entries to detect `SYSTEM_SIGNS` (`Siblings(u16)`)
- [rules.rs:without_verbatim] `plain`/`without_verbatim` only strip `\\?\` or `\\?\UNC\` when every component passes `portable` (non-empty, not `.`/`..`, no trailing `.`/space, no `< > : " / \ | ? *` or chars `< ' '`, and no Windows reserved device names)
- [rules.rs:Rules::refusal_with] A start folder is refused as `Refusal::Apps` if a `refused` ancestor is at least as deep as the deepest `bases` ancestor (`r >= b`), or if any component below the base (or volume root) triggers `never_in` or `is_refused`, and as `Refusal::Shared` if a `Shared`/`Public` folder directly under `Users` is traversed
- [rules.rs:Rules::never_in] Never enters folders matching `PACKAGE_EXTENSIONS`, `INSTALL_FOLDERS`, detected OS root system folders (`MAC_SYSTEM`, `UNIX_SYSTEM`, `WINDOWS_SYSTEM`), `Shared`/`Public` under `Users`, `LIBRARY_APP_FOLDERS` under `Library`, or `.`-prefixed/`HOME_APP_FOLDERS` inside a home directory
- [walk.rs:MAX_THREADS] `threads_for` clamps default threads to `2..=8`, and `start_in` clamps requested threads to `1..=MAX_THREADS` (8)
- [walk.rs:MAX_LIVE] `POOL` (`MAX_LIVE = 32`) caps total live walker threads across all concurrent searches via `Pool::reserve` CAS loop and `Alive::drop` release
- [walk.rs:start_in] Returns `Err` on `wasm32`, enforces `crate::file_access::check_read` on the root path, rejects non-UTF-8 root paths when `crate::file_access::current().is_some()`, and clamps `limits.seconds` to `0.0..=3600.0` (60.0 if non-finite)
- [walk.rs:Shared::list] Symlinks are never followed or read; non-Unicode names, hidden/offline entries (`hidden_and_offline` on macOS/Windows), `.`-prefixed folders, and folders at `depth >= limits.depth` are skipped; `home_below` is queued at most once (`home_queued`) and only if `check_read` succeeds in the captured `ScopeHandle`
- [walk.rs:Shared::keep] Item indices per hit are sorted and deduplicated, capped at `limits.per_item` per item and `limits.hits` total; reaching `limits.hits` ends with `End::Limit`, and all `items > 0` having at least one hit ends with `End::Found`
- [walk.rs:Progress::keep_readable] When `crate::file_access::current()` is `Some`, filters `hits` to valid UTF-8 paths passing `check_read` and strips the folder path and path-containing error message if `given` or `self.folder` is outside the read roots
- [walk.rs:walker] `walker`, `prepare`/`list`, and `visitor.items` run inside `crate::guard::catch_panic`; `Shared::lock` recovers from poisoned mutexes (`unwrap_or_else(|e| e.into_inner())`), and `Alive::drop` finishes the search with `End::Failed(INTERNAL, INTERNAL)` if all walkers exit without an `End`

## Side Effects
- [rules.rs:Rules::system] Reads OS environment variables (`USERPROFILE`/`HOME`, `APPDATA`, `LOCALAPPDATA`, `ProgramData`, `ProgramFiles*`, `ProgramW6432`, `SystemRoot`, `XDG_*_HOME`, `HOST_XDG_*_HOME`), queries `std::env::temp_dir()`, and calls `std::fs::canonicalize` on those paths and `/tmp`
- [rules.rs:folder_siblings] Reads directory entries and entry file types from the filesystem via `std::fs::read_dir`
- [walk.rs:POOL] Mutates process-wide global atomic `POOL` (`AtomicUsize`) when reserving and releasing walker threads
- [walk.rs:start_in] Spawns OS threads named `"vectorcraft-find"`, captures automation scope (`crate::file_access::ScopeHandle::capture`), and calls `crate::file_access::check_read`
- [walk.rs:Shared::prepare] Calls `std::fs::canonicalize` and checks directory metadata on the target root
- [walk.rs:Shared::list] Reads directories and file metadata (`std::fs::read_dir`, `DirEntry::file_type`, `DirEntry::metadata` in `hidden_and_offline`), checks `crate::file_access::check_read` for `home_below`, and invokes `Visitor` trait callbacks (`wants`, `worth_reading`, `items`)
- [walk.rs:Progress::keep_readable] Reads current automation file-access roots via `crate::file_access::current` and `crate::file_access::check_read`

## Verification
- Run: `cargo test -p vectorcraft-engine`
