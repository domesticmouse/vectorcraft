# apps/vectorcraft-web/src

## Overview
`apps/vectorcraft-web/src` (`vectorcraft-web`) implements the browser entry point and WASM host shell for VectorCraft. It wires `eframe::WebRunner` (WebGPU with WebGL2 fallback) with graphics-loss recovery restarts and `localStorage`-backed crash recovery, alongside platform adapters for the `window.vectorcraft` JS control/file API, bounded in-page captured file storage, startup/on-demand/background web-font fetching, browser shortcut suppression and paste deduplication, Web Locks coordination, Apple Pencil/touch pointer routing, and web `Services` (DOM drag-and-drop/paste/stylus/keyboard integration, `rfd` file pickers, `EyeDropper`, PDF iframe printing, and blob downloads).

## Interface
- [main.rs:main] Binary entry point; calls web::start() on wasm32 or prints a browser-only notice to stderr on non-wasm targets
- [api.rs:connect] pub fn connect(tx: Option<Sender<ControlRequest>>, inbox: Inbox, ctx: egui::Context)
- [api.rs:capture] pub fn capture(path: &str, bytes: &[u8]) -> bool
- [api.rs:sleep] pub(crate) async fn sleep(ms: i32)
- [api.rs:install] pub fn install() -> Result<(), JsValue>; installs window.vectorcraft via craft_web_api::page::PageApi plus inspect, openFile, captureDownloads, files, and readFile methods
- [demand.rs:MAX_TRIES] pub(crate) const MAX_TRIES: u32 = 5
- [demand.rs:Demand] pub(crate) struct Demand with start(&mut self, wanted: &[usize], now: f64) -> Vec<usize> and finished(&mut self, i: usize, ok: bool, now: f64) -> Option<i32>
- [fonts.rs:want_chars] pub fn want_chars(chars: &[char])
- [fonts.rs:load_startup_fonts] pub async fn load_startup_fonts() -> usize
- [fonts.rs:spawn_background_fonts] pub fn spawn_background_fonts(ctx: egui::Context)
- [keys.rs:kept_from_browser] pub(crate) fn kept_from_browser(key: &str, code: &str, modifiers: Modifiers, alt_graph: bool) -> bool
- [keys.rs:drop_paste_key_presses] pub(crate) fn drop_paste_key_presses(events: &mut Vec<egui::Event>)
- [keys.rs:keep_app_keys] pub(crate) fn keep_app_keys() (wasm32)
- [locks.rs:WebLocks] pub struct WebLocks (wasm32) with start(prefix: &'static str) -> Option<Self>, held(&self, area: &str) -> bool, and hold(&self, area: &str) -> Option<Hold>
- [pencil.rs:Pointers] pub struct Pointers with take(&mut self) -> Vec<Event> and stylus(&self) -> StylusFeed
- [pencil.rs:SharedPointers] pub type SharedPointers = Rc<RefCell<Pointers>> (wasm32)
- [pencil.rs:install] pub fn install(runner: &eframe::WebRunner, canvas: &web_sys::HtmlCanvasElement, pointers: &SharedPointers) -> Result<(), wasm_bindgen::JsValue> (wasm32)
- [saved_files.rs:MAX_SAVED] pub const MAX_SAVED: usize = 16
- [saved_files.rs:SavedFiles] pub struct SavedFiles with keep(&mut self, path: &str, bytes: &[u8]), get(&self, name: &str) -> Option<&[u8]>, and list(&self) -> impl Iterator<Item = (&str, usize)>
- [web.rs:Inbox] pub(crate) type Inbox = Arc<Mutex<Vec<(String, Vec<u8>)>>>;
- [web.rs:start] pub fn start()

## Invariants
- [api.rs:Drop for Waiting] Dropping a pending control request before a reply arrives calls ticket.give_up() so timed-out requests do not execute late
- [api.rs:send] Returns {"ok": false, "error": "VectorCraft is not running yet"} when TX is unset/disconnected; [api.rs:Waiting::poll] polls every POLL_MS (16 ms) and returns {"ok": false, "error": "request dropped"} on channel disconnect
- [api.rs:connect] Only updates TX when tx is Some(...), preserving the existing control channel across graphics restarts
- [demand.rs:Demand::start] Ensures each font face index is fetched at most once concurrently (State::Loading), never refetched after State::Loaded, and retried after State::Failed only when tries < MAX_TRIES (5) and (now >= retry_at || now < failed_at)
- [demand.rs:Demand::finished] Uses exponential backoff RETRY_MS << (tries - 1).min(4) (from RETRY_MS = 30_000 ms up to 480_000 ms) and returns None once loaded or when tries reaches MAX_TRIES
- [fonts.rs:fetch] Enforces Subresource Integrity (init.set_integrity), HTTP response.ok(), and aborts via AbortController after STARTUP_TIMEOUT_MS (20_000 ms) or BACKGROUND_TIMEOUT_MS (120_000 ms)
- [fonts.rs:spawn_background_fonts] Caps concurrent background font fetches at BACKGROUND_PARALLEL (4) and starts the background queue at most once per page (BACKGROUND_STARTED) while updating REPAINT to the latest ctx
- [fonts.rs:fetch_demand] Adds 1_000 ms (wait.saturating_add(1_000)) to retry sleep to account for browser timer coarsening
- [keys.rs:kept_from_browser] Intercepts only Ctrl/Cmd presses without AltGraph, explicitly excluding Key::C, Key::V, Key::X, and Key::R, and delegates binding checks to vectorcraft_ui_egui::shortcuts::runs_a_shortcut
- [keys.rs:drop_paste_key_presses] Drops pressed Key::V events with modifiers.command only when an egui::Event::Paste(_) is present in the same frame's events, leaving releases and text-less Cmd+V intact
- [keys.rs:keep_app_keys] Skips key interception while e.is_composing() is true or when !to_the_app(&e) (target is neither HtmlCanvasElement nor an HtmlInputElement immediately following HtmlCanvasElement)
- [locks.rs:trusted] A Web Locks snapshot is trusted only when 0.0 <= (now - asked) <= FRESH_MS (60_000.0 ms); [locks.rs:WebLocks::held] treats every area as held when the snapshot is stale/untrusted
- [locks.rs:Drop for LockHold] Holds each browser Web Lock open via an unresolved JS Promise in RELEASE and resolves it upon Drop
- [pencil.rs:PEN_DEVICE] Uses TouchDeviceId(1) for pen and TouchDeviceId(2) for fingers (FINGER_DEVICE) so egui does not treat pen+finger as a pinch
- [pencil.rs:Pointers::feed] Maps Pointer Events button ERASER_BUTTON (5) to Primary + eraser=true and button 0 to eraser=false, clamps pen pressure to [0.0, 1.0], cancels active fingers when a pen lands (palm rejection), ignores new fingers while pen is down, and leaves touch/IME events to eframe until touch::pen_seen() is true
- [pencil.rs:install] Checks Reflect::has(&e, "getCoalescedEvents") before calling get_coalesced_events() to avoid aborting on older Safari versions
- [saved_files.rs:SavedFiles::keep] Keys files by the last '/' or '\' path component (file_name), deduplicates by name (newest last), and evicts oldest entries to cap storage at MAX_SAVED (16) files
- [web.rs:MAX_RESTARTS] [web.rs:WebShell::restart] Graphics restart attempts after WebGL/WebGPU loss are bounded by MAX_RESTARTS = 3; exceeding it destroys the runner, calls recovery::leave via [web.rs:give_up], removes the canvas, and displays a recovery notice
- [web.rs:start] WebLocks::start(RECOVERY_PREFIX) and crate::fonts::load_startup_fonts() are awaited before starting eframe::WebRunner, and WebLocks are preserved in Host across graphics restarts
- [web.rs:WebShell::ui] [web.rs:services] Host-captured pastes and dropped files are consumed once in the UI phase (not in logic), and shared inbox mutexes recover from poisoning via unwrap_or_else(|e| e.into_inner())
- [web.rs:services] In script_async, picked script files exceeding MAX_SOURCE_BYTES (file.inner().size() > MAX_SOURCE_BYTES as f64) are delivered with None bytes instead of being read into memory
- [web.rs:track_paste] Paste events are captured before eframe's listener, leave non-empty non-address text to egui, and accept only the first attached file whose FILE_HEAD bytes match file_flavour(..., &PASTE_ORDER)
- [web.rs:WebShell::raw_input_hook] Host pointer events are drained into raw.events and crate::keys::drop_paste_key_presses strips duplicate paste key presses before VectorcraftApp::raw_input_hook runs
- [web.rs:BrowserStore] [web.rs:local_storage] [web.rs:download] [web.rs:print_pdf] Storage, download, and PDF print helpers return Result<_, String> without panicking; recovery entries are base64-encoded under RECOVERY_PREFIX ("vectorcraft-recovery/")
- [web.rs:print_pdf] Any existing #vectorcraft-print-frame (PRINT_FRAME_ID) and its src object URL are revoked and removed before inserting a new hidden print iframe

## Side Effects
- [main.rs:main] On non-wasm32 targets prints an error message to stderr via eprintln!; on wasm32 delegates to web::start()
- [api.rs:TX] [api.rs:CTX] [api.rs:INBOX] [api.rs:CAPTURE] [api.rs:SAVED] Mutates thread-local control channel, egui context, file inbox, download-capture toggle, and in-memory saved files
- [api.rs:install] Mutates global window.vectorcraft JS object via PageApi::install() and js_sys::Reflect::set; [api.rs:sleep] schedules window.set_timeout; [api.rs:repaint] calls egui::Context::request_repaint()
- [fonts.rs:BACKGROUND_STARTED] [fonts.rs:DEMAND] [fonts.rs:REPAINT] Mutates thread-local font fetch state and repaint context
- [fonts.rs:fetch] Issues HTTP GET requests via window.fetch_with_str_and_init and sets/clears browser timeouts; [fonts.rs:load] mutates FontDb::global().add_font() and logs warnings via log::warn!
- [fonts.rs:fetch_demand] [fonts.rs:spawn_background_fonts] Spawns local futures via wasm_bindgen_futures::spawn_local and calls ctx.request_repaint()
- [keys.rs:keep_app_keys] Registers a permanent capturing keydown listener on window (leaked via on_key.forget()), calls e.prevent_default() on matched chords, and logs errors via log::error!
- [locks.rs:RELEASE] Mutates thread-local BTreeMap of lock-release JS Functions; [locks.rs:WebLocks::start] registers a permanent 10_000 ms set_interval timer on window (leaked via tick.forget()) and spawns local refresh futures
- [locks.rs:WebLocks::refresh] [locks.rs:WebLocks::hold] Calls browser navigator.locks.query() and navigator.locks.request() via js_sys::Reflect
- [pencil.rs:install] Registers capturing non-passive pointer* and touch* listeners on window via eframe::WebRunner::add_event_listener_ex; calls e.stop_immediate_propagation(), e.prevent_default(), canvas.focus(), runner.logic() on pointerup, and runner.egui_ctx().request_repaint()
- [pencil.rs:Pointers::feed] [pencil.rs:Pointers::pen_sample] Mutates StylusFeed samples and global touch source via vectorcraft_ui_egui::touch::set_source
- [web.rs:start] Initializes eframe::WebLogger (LevelFilter::Info), registers missing-glyph font callback via vectorcraft_ui_egui::on_missing_glyphs, acquires Web Locks, loads startup fonts, calls crate::keys::keep_app_keys(), and spawns the async runner task
- [web.rs:run] [web.rs:detect_language] [web.rs:fresh_canvas] [web.rs:give_up] [web.rs:notice] Reads window.location.search and navigator.languages, mutates DOM elements (#vectorcraft_canvas, #vectorcraft_loading), starts eframe::WebRunner (WebGPU or WebGL2), registers wgpu device-lost callback, connects/installs window.vectorcraft (crate::api), installs pointer listeners (crate::pencil), and spawns background font loading
- [web.rs:track_drag] [web.rs:track_paste] [web.rs:watch_canvas] Attaches leaked (Closure::forget) DOM event listeners on canvas (dragover, drop, webglcontextlost) and window (paste)
- [web.rs:services] [web.rs:eye_dropper] Opens async rfd::AsyncFileDialog pickers and browser EyeDropper.open() prompts, mutating shared inbox mutexes / mpsc channels and calling egui::Context::request_repaint()
- [web.rs:BrowserStore] Reads, writes, lists, and deletes base64 entries in browser window.local_storage() under vectorcraft-recovery/, and reads js_sys::Date::now() and WebLocks
- [web.rs:download] [web.rs:blob_url] Allocates Blob object URLs, injects and clicks a hidden <a> download element (unless captured by crate::api::capture), and schedules a 10_000 ms setTimeout to revoke the URL
- [web.rs:print_pdf] [web.rs:BrowserPrint] Allocates a PDF Blob object URL, appends a hidden <iframe> (#vectorcraft-print-frame) to document.body, and invokes content_window().print() on load

## Verification
- Run: `cargo xtask wasm`
