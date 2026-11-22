# crates/engine/examples

## Overview
`crates/engine/examples` contains nine standalone developer benchmark binaries for `vectorcraft-engine` and `vectorcraft-doc`. Each file is a runnable Cargo example (with `#![allow(clippy::unwrap_used, clippy::expect_used, clippy::panic)]`) that measures wall-clock or Linux thread CPU time across synthetic or repository-bundled documents, printing median latencies in milliseconds.

Architecturally, the directory splits into two benchmark patterns: end-to-end subsystem/command benchmarks (`anchor_bench.rs` for Direct Selection interaction and rendering, and `export_bench.rs` for `document.export`) and A/B algorithmic regression benchmarks (`appearance_rows_bench.rs`, `cut_path_select_bench.rs`, `direction_handles_bench.rs`, `layer_select_bench.rs`, `link_colors_bench.rs`, `selection_bench.rs`, and `stroke_targets_bench.rs`) that assert equivalence between an older O(n^2) or per-ID approach and a batched or `HashSet`-indexed approach before timing both alongside the shipped `Session`/`Document` implementation.

## Interface
- [anchor_bench.rs:main] Binary entry point benchmarking Direct Selection anchor/handle hit-testing, hover, drag, marquee, nudge, undo/redo, delete, and rendering
- [appearance_rows_bench.rs:main] Binary entry point benchmarking ID filtering strategies and appearance/stroke row edit commands
- [cut_path_select_bench.rs:main] Binary entry point benchmarking selection reconstruction and `path.cutAtAnchors` execution
- [direction_handles_bench.rs:main] Binary entry point benchmarking selection reconstruction and `select.object.directionHandles` execution
- [export_bench.rs:main] Binary entry point accepting positional CLI arguments `[FORMAT] [FILE...]` (defaulting to `svg` and sorted `*.vectorcraft` files in `../../examples`) to benchmark `document.export`
- [layer_select_bench.rs:main] Binary entry point benchmarking `layer.selectAll` and bulk selection add/remove operations
- [link_colors_bench.rs:main] Binary entry point benchmarking root-filtering strategies and `Document::map_solid_paints_in`
- [selection_bench.rs:main] Binary entry point benchmarking bulk `Selection` toggle, add, and inverse steps against per-ID operations
- [stroke_targets_bench.rs:main] Binary entry point benchmarking target deduplication strategies and `stroke.set` execution

## Invariants
- [anchor_bench.rs:iters] Clamps `ITERS` to at least 1 (default 7); [appearance_rows_bench.rs:iters], [cut_path_select_bench.rs:iters], [layer_select_bench.rs:iters], [link_colors_bench.rs:iters], [selection_bench.rs:iters], [stroke_targets_bench.rs:iters], and [export_bench.rs:main] enforce the same `.max(1)` minimum (whereas [direction_handles_bench.rs:iters] defaults to 7 without `.max(1)`)
- [anchor_bench.rs:bench] Asserts via `assert_eq!` that clicking an anchor selects 1 anchor, dragging an anchor or handle records 1 undo step, and dragging a handle leaves the anchor position unchanged
- [anchor_bench.rs:exec] Panics if any invoked `Session::execute` command returns `Err`
- [appearance_rows_bench.rs:bench] Asserts via `assert_eq!` that `in_list`/`in_set` and `in_kind_list`/`in_kind_set` retain identical `NodeId`s in identical order before timing
- [cut_path_select_bench.rs:bench] Asserts via `assert_eq!` that `one_by_one` and `one_call` produce identical `Selection` structs matching `path.cutAtAnchors` before timing, and alternates execution order across iterations
- [cut_path_select_bench.rs:measure] Computes Linux thread CPU delta via `saturating_sub` (returning `f64::NAN` if the post-call read fails); [link_colors_bench.rs:measure] enforces the same contract
- [direction_handles_bench.rs:bench] Asserts `items.len() == n` and verifies via `assert_eq!` that `one_by_one`, `with_set`, and `select.object.directionHandles` yield matching selected objects and anchors
- [layer_select_bench.rs:main] Asserts via `assert_eq!` that `old_command` and `new_command` (`layer.selectAll`), as well as `old_step` and `new_step`, produce identical `Selection` states and JSON replies before timing
- [layer_select_bench.rs:row] Guards speedup division against zero using `n.max(1e-9)`; [selection_bench.rs:row] uses `new.max(1e-9)`
- [link_colors_bench.rs:bench] Asserts via `assert_eq!` that `roots_by_search`, `roots_by_set`, and `Document::map_solid_paints_in` visit the same paints in the same order, return the same changed count, and produce equal `d.layers` before timing in alternating order
- [selection_bench.rs:time] Asserts via `assert_eq!` that `old` and `new` selection transforms produce identical `Selection` states before timing
- [stroke_targets_bench.rs:bench] Asserts via `assert_eq!` that `listed` and `with_set` produce identical target lists equal to `leaves` before timing
- [stroke_targets_bench.rs:whole_command] Asserts `r["objects"] == n` after executing `stroke.set` and undoes each run via `edit.undo` outside the timed section

## Side Effects
- [anchor_bench.rs:iters] Reads the `ITERS` environment variable; also read by [appearance_rows_bench.rs:iters], [cut_path_select_bench.rs:iters], [direction_handles_bench.rs:iters], [export_bench.rs:main], [layer_select_bench.rs:iters], [link_colors_bench.rs:iters], [selection_bench.rs:iters], and [stroke_targets_bench.rs:iters]
- [appearance_rows_bench.rs:cpu_ns] Reads `/proc/thread-self/schedstat` from the filesystem to obtain thread CPU time on Linux; also done by [cut_path_select_bench.rs:thread_cpu_ns], [direction_handles_bench.rs:cpu_ns], [link_colors_bench.rs:thread_cpu_ns], and [stroke_targets_bench.rs:cpu_ns]
- [export_bench.rs:main] Reads CLI arguments via `std::env::args()`, scans `<CARGO_MANIFEST_DIR>/../../examples` when no files are supplied, reads input documents via `document.open`, creates `std::env::temp_dir()/vectorcraft-export-bench-<pid>`, writes exported output files via `document.export`, queries file metadata, and removes the temporary directory
- [anchor_bench.rs:row] Writes formatted timing tables to stdout via `println!`; stdout output via `println!` also occurs in [appearance_rows_bench.rs:main], [cut_path_select_bench.rs:main], [direction_handles_bench.rs:main], [export_bench.rs:main], [layer_select_bench.rs:main], [link_colors_bench.rs:main], [selection_bench.rs:main], and [stroke_targets_bench.rs:main]

## Verification
- Run: `cargo test -p vectorcraft-engine`
