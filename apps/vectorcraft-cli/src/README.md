# apps/vectorcraft-cli/src

## Overview
`apps/vectorcraft-cli/src` implements the `vectorcraft-cli` binary crate, providing headless automation, batch execution, format conversion, file inspection, PNG thumbnail generation, rendering benchmarks, performance budget verification, and an MCP stdio server backed either by a running desktop instance over TCP or an in-process `vectorcraft_mcp::Headless` session.

The directory is split between [main.rs](./main.rs) for CLI parsing, platform/preference initialization (reusing desktop modules for system fonts, Windows core affinity, and preference directories), MCP server hosting, and engine command orchestration, and [perf.rs](./perf.rs) for deterministic synthetic document generation and wall-clock/memory performance budget suites (`perf`).

## Interface
- [main.rs:main] CLI entry point returning ExitCode with global flag --safe-mode and subcommands mcp, run, commands, convert, info, thumbnail, bench, perf, help/-h/--help, -V/--version
- [main.rs:USAGE] Static CLI usage string extended by usage() with OPEN_EXTS and export_extensions()
- [main.rs:mcp] Subcommand flags: --connect ADDR, --headless, --automation-read-root DIR, --automation-write-root DIR, --allow-plugin-grants
- [main.rs:run] Subcommand flags: --in/-i FILE, --cmd/-c ID, --params/-p JSON, --commands FILE|-, --export/-o FILE, --scale/-s N, --ppi N, --allow-plugin-grants
- [main.rs:commands] Subcommand printing engine.commands catalogue JSON to stdout
- [main.rs:convert] Subcommand taking IN OUT and flags: --scale/-s, --ppi, --artboard/-a, --range/-r, --outline-text, --decimals, --replace-lossy, --editing-data, --preserve-editing, --legacy-name-encoding, --ai-version, --hidden-objects, --transparent-images
- [main.rs:info] Subcommand taking FILE and printing document warnings, file.info, artboards, object kind counts, and text.fonts as JSON
- [main.rs:thumbnail] Subcommand taking IN OUT and `--size`/`-s N` (1..=1024, default `THUMBNAIL_DEFAULT_SIZE = 256`), rendering the first artboard or art to a PNG (`THUMBNAIL_MAX_FILE = 256 MiB`, `THUMBNAIL_TIME = 20s`, atomic `write_whole`)
- [main.rs:bench] Subcommand taking FILE and flags: --size WxH (default 2880x1800), --iters N (default 5)
- [main.rs:MAX_COMMANDS_BYTES] Constant u64 = 64 * 1024 * 1024 maximum byte size for --commands input
- [main.rs:MAX_COMMANDS_STEPS] Constant usize = 100_000 maximum step count for --commands input
- [main.rs:Step] Internal batch step enum: Cmd(String, Value) | Export(String)
- [main.rs:mac_fonts] Platform module shared via #[path = "../../vectorcraft/src/mac_fonts.rs"] on macOS
- [main.rs:prefs_dir] Shared preferences/stores module via #[path = "../../vectorcraft/src/prefs_dir.rs"]
- [main.rs:system_fonts] Platform module shared via #[path = "../../vectorcraft/src/system_fonts.rs"] on Windows
- [main.rs:windows_cores] Platform module shared via #[path = "../../vectorcraft/src/windows_cores.rs"] on Windows
- [perf.rs:run] Public subcommand entry point pub fn run(args: &[String]) -> Result<(), String> with flags: --paths N (default 50000), --deep, --native-io, --artboards 1..4
- [perf.rs:synthetic] Public function pub fn synthetic(n: usize) -> Result<Document, String> building an n-path synthetic Document on SYNTHETIC_PAGE
- [perf.rs:SYNTHETIC_PAGE] Constant (f64, f64) = (1600.0, 1200.0) points

## Invariants
- [main.rs:#![deny(unsafe_code)]] Denies unsafe code across the CLI crate except inside the shared #[path] desktop font/core modules
- [main.rs:main] --safe-mode is only recognized as the first CLI argument and calls vectorcraft_engine::cmd::plugin::start_in_safe_mode() before any subcommand attaches stores
- [main.rs:stdout_failed] BrokenPipe on stdout exits cleanly with code 0; other stdout write errors exit with code 1 (and in run, BrokenPipe stops further stdout emission while remaining batch steps continue executing)
- [main.rs:help_requested] --help/-h scanning skips the argument immediately following any flag in valued so flag values like -h are not misinterpreted as help requests
- [main.rs:mcp] Rejects --headless with --connect, --allow-plugin-grants with --connect, --allow-plugin-grants with --automation-read-root/--automation-write-root, --safe-mode with --connect, and --automation-read-root/--automation-write-root with --connect; confined MCP servers skip with_stores and call file_access::confine_process
- [main.rs:convert] Requires exactly two positional file arguments (IN, OUT), requires --ppi to be finite and > 0.0, forbids --artboard or --range when OUT is a .ait template (is_template), and only passes scale/ppi via with_pixel_scale when writable_format reports raster == true
- [main.rs:thumbnail] Enforces `--size` in `1..=THUMBNAIL_MAX_SIZE` (1024), rejects input files exceeding `THUMBNAIL_MAX_FILE` (256 MiB) or documents with no non-transparent pixels, exits the process with code 1 if rendering exceeds `THUMBNAIL_TIME` (20s), and writes atomically via `write_whole` (`create_new` temp file + `sync_file` + `rename`) leaving `OUT` untouched on failure
- [main.rs:read_commands] Caps --commands reads to MAX_COMMANDS_BYTES (64 MiB) and requires valid UTF-8 text
- [main.rs:parse_commands] Strips an optional UTF-8 BOM, caps parsed steps at MAX_COMMANDS_STEPS (100000), and accepts either a JSON array or newline-delimited JSON objects (skipping blank lines)
- [main.rs:command_step] Requires each step to be a JSON object with exactly one of string "command" or "id" (not both), optional null or object "params", and no unknown keys
- [main.rs:run] Allows --commands - at most once, requires --params/-p to be a JSON object immediately following a --cmd/-c, requires --ppi to be finite and > 0.0, ensures a blank document if --in is omitted and the first step is not file.new, and resolves "$N" step references via vectorcraft_engine::steps::resolve
- [perf.rs:run] --native-io rejects n > 50000 and cannot be combined with --deep; --artboards requires --native-io and must be in 1..=4; budget overruns return Err unless machine load exceeds 75% of available cores (noisy), which prints a warning and returns Ok(())
- [perf.rs:native_io] Asserts pdfCompatible: false omits PDF content, compression and preview presence match the preview flag, and native save/open round-trips preserve doc.artboards.len()
- [perf.rs:edit_drags] Asserts each handle and segment drag appends exactly one undo entry to history.undo

## Side Effects
- [main.rs:main] Initializes Windows core affinity (windows_cores::install), system/user fonts (system_fonts::install, mac_fonts::install, prefs_dir::install_fonts), shared language packs (prefs_dir::use_language_packs), optional plugin safe mode, writes to stdout/stderr, and exits via ExitCode or std::process::exit
- [main.rs:with_stores] Attaches desktop preference directories and stores (scripts, script data, metadata templates, new document profiles, proof setups, ICC profiles, color settings, plugins, PDF presets, custom dictionary, arrowheads, bevels) to Headless::session
- [main.rs:accepting_grants] Calls session.allow_plugin_grants_from_requests() when --allow-plugin-grants is set, allowing plugin.install grants to be recorded in the plugin store
- [main.rs:mcp] May call file_access::confine_process to restrict process-wide file access, open a TCP Remote connection to DEFAULT_ADDR or --connect ADDR, install vectorcraft_mcp::logging, and serve MCP JSON-RPC over stdin/stdout with diagnostics on stderr
- [main.rs:run] Reads input documents and --commands files or stdin, executes engine commands and exports/saves templates to the filesystem, and writes JSON step results to stdout
- [main.rs:convert] Opens input files and exports output files or .ait templates via Headless engine commands and prints the JSON result to stdout
- [main.rs:info] Opens the target file via app.open and prints JSON metadata to stdout
- [main.rs:thumbnail] Spawns a 20s deadline exit thread, reads input file metadata and contents via app.open, renders a PNG via vectorcraft_render::encode::first_artboard, and atomically writes OUT via write_whole
- [main.rs:bench] Opens the target file via app.open, runs CPU rendering loops via vectorcraft_render::Renderer, and prints timings to stdout
- [perf.rs:load_average] On non-Windows platforms, spawns `sysctl -n vm.loadavg` or reads `/proc/loadavg`
- [perf.rs:busy_cores] On Windows, calls `winsafe::GetSystemTimes` across a 1-second `std::thread::sleep`
- [perf.rs:rss_mb] On non-Windows platforms, spawns `ps -o rss= -p <pid>` and reads `/proc/self/status`; on Windows, calls `GetProcessMemoryInfo` on the current process handle
- [perf.rs:run] Prints performance budget tables, warnings, and optional --deep/--native-io measurements to stdout

## Verification
- Run: `cargo test -p vectorcraft-cli`
