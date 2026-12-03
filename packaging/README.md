# packaging

## Overview
The `packaging` root directory provides shared shell infrastructure, nightly release helpers, package validation, and icon asset generation used across VectorCraft's platform-specific packaging subdirectories (`freebsd`, `linux`, `macos`, `web`, `windows`). Its scripts centralize workspace metadata resolution, license/documentation bundling, cross-platform identity checks, nightly archive/icon generation, and raster/container icon generation so individual platform packagers do not duplicate setup or asset logic.

Specifically, `env.sh` is sourced by platform packaging scripts to export canonical build variables (`ROOT`, `VERSION`, `DIST`, `VECTORCRAFT_BUILD_SHA`, `VECTORCRAFT_BUILD_DATE`, `CARGO_TARGET_DIR`) and helper functions (`copy_docs`, `copy_font_licences`, `warn`, `sha256`). `check-app-specific.sh` validates VectorCraft-specific Flatpak manifest consistency (`id`, `command`, runtime/SDK, and permissions), while `icons.sh` regenerates committed multi-resolution PNG, hicolor theme, Windows `.ico` (via `xtask ico`), and macOS `.icns` (via `iconutil`) assets from `assets/app-icon/vectorcraft.svg`. For `nightly-v1` builds, `nightly-common.sh` enforces frozen clean git/version state and secret-free compilation, `nightly_paths.py` provides `OwnedBuildRoot` descriptor-relative symlink-free I/O, `nightly-archive.py` builds and header-verifies flat Linux nightly `.tar.gz` archives, and `nightly-icons.py` renders the deepened nightly icon suite (`vectorcraft-nightly*.png`, `.icns`, `.ico`).

## Interface
- [check-app-specific.sh:check-app-specific.sh] Bash script executing inline Python assertions over Flatpak packaging manifests
- [env.sh:ROOT] Exported workspace root path derived from script location
- [env.sh:workspace_version] Function parsing [workspace.package] version from $ROOT/Cargo.toml via awk
- [env.sh:VERSION] Exported package version defaulting to workspace_version with VECTORCRAFT_VERSION override
- [env.sh:DIST] Exported release artifact directory defaulting to $ROOT/dist/release
- [env.sh:VECTORCRAFT_BUILD_SHA] Exported git commit SHA from $ROOT when not already set
- [env.sh:VECTORCRAFT_BUILD_DATE] Exported UTC build date in YYYY-MM-DD format defaulting to current date
- [env.sh:CARGO_TARGET_DIR] Exported Cargo target directory defaulting to $ROOT/target
- [env.sh:warn] Function emitting GitHub Actions ::warning:: annotation or stderr warning
- [env.sh:copy_docs] Function copying workspace README/license/attribution docs, licenses/, and font licenses into a destination directory
- [env.sh:copy_font_licences] Function copying OFL.txt files from $CRAFT_FONTS_DIR/fonts/*/ as OFL-<family>.txt into a destination directory
- [env.sh:sha256] Function printing the SHA-256 hex digest of a file using sha256sum or shasum -a 256
- [icons.sh:icons.sh] Standalone script regenerating PNG, hicolor SVG/PNG, Windows .ico, and macOS .icns assets from assets/app-icon/vectorcraft.svg
- [icons.sh:render] Helper function invoking resvg -w <size> -h <size> <svg> <out> </dev/null
- [nightly-common.sh:nightly_init] / [nightly-common.sh:nightly_compile_gui] / [nightly-common.sh:nightly_build_gui] / [nightly-common.sh:nightly_refuse_signing_env] / [nightly-common.sh:nightly_copy_notices] / [nightly-common.sh:nightly_publish_archive] Shared nightly setup, secret-free compilation, version-query verification, notice copying, and exclusive (`xb` + `fsync`) archive publishing helpers
- [nightly_paths.py:OwnedBuildRoot] Context manager enforcing owner-only private cwd and descriptor-relative (`O_NOFOLLOW`, `dir_fd`) `reader`, `read_bytes`, `children`, and `create` helpers
- [nightly-archive.py:checked_entries] / [nightly-archive.py:member_info] / [nightly-archive.py:verify_headers] / [nightly-archive.py:linux_archive] Flat Linux USTAR `.tar.gz` packager and post-write tar header verifier (`APP_DOCS`, `MAX_MEMBER_BYTES`, `MAX_TOTAL_BYTES`, `MAX_MEMBERS`)
- [nightly-icons.py:read_png] / [nightly-icons.py:write_png] / [nightly-icons.py:deepen] / [nightly-icons.py:padded_master] / [nightly-icons.py:icns] / [nightly-icons.py:ico] / [nightly-icons.py:main] Pure-Python + `ffmpeg` generator producing `vectorcraft-nightly.png`, `vectorcraft-nightly-1024.png`, `vectorcraft-nightly.icns`, and `vectorcraft-nightly.ico`

### Subdirectories
- [freebsd](./freebsd/README.md) — packaging/freebsd provides package.sh, a bash script that builds (unless --skip-build is passed) and packages VectorCraft and vectorcraft-cli into a /usr/local-style FreeBSD .tar.gz archive for x86_64 or aarch64.
- [linux](./linux/README.md) — Provides Linux packaging scripts (stable, nightly, Flatpak) and freedesktop metadata to build and distribute VectorCraft as .tar.gz, .deb, .rpm, AppImage, Flatpak bundles, and Flatpak OCI images.
- [macos](./macos/README.md) — `packaging/macos` contains the shell scripts and Apple plist templates for importing a CI Developer ID certificate (`import-cert.sh`), building and signing/notarizing `VectorCraft.app` DMG and `vectorcraft-cli` zip release artifacts (`package.sh`), building/signing/verifying Apple-silicon nightly bundles (`nightly*.sh`, `nightly_plist.py`), and configuring bundle metadata, document UTIs, and hardened-runtime entitlements (`Info.plist.in`, `entitlements.plist`).
- [web](./web/README.md) — Static web release packaging script (`package.sh`) and hosting configuration templates (`.htaccess`, `_headers`) for building, validating, and serving the VectorCraft WebAssembly distribution bundle.
- [windows](./windows/README.md) — PowerShell scripts and WiX v4/v5 definitions for building, Authenticode-signing, policy-checking, nightly GUI archiving (`nightly.ps1`), and packaging Windows MSI installers and portable ZIP archives for VectorCraft.

## Invariants
- [check-app-specific.sh:set -euo pipefail] Enforces strict bash error, unset-variable, and pipeline handling
- [check-app-specific.sh:manifest] Requires ai.storyteller.vectorcraft.yml and ai.storyteller.vectorcraft.bundle.yml to define id == "ai.storyteller.vectorcraft", command == "vectorcraft", and identical runtime, runtime-version, sdk, and finish-args values
- [env.sh:VERSION] Exits with status 1 and an error message on stderr if VERSION is empty after reading VECTORCRAFT_VERSION and Cargo.toml
- [env.sh:copy_font_licences] Returns 0 without copying anything when CRAFT_FONTS_DIR is unset or empty
- [icons.sh:set -euo pipefail] Enforces strict bash error, unset-variable, and pipeline handling
- [icons.sh:resvg] Exits with status 1 if resvg is not available on PATH
- [icons.sh:MAC] Requires assets/app-icon/vectorcraft.svg to contain viewBox="0 0 512 512" (rewritten to -62.136 -62.136 636.272 636.272 for Apple icon margins) and exits 1 if the rewrite check fails
- [icons.sh:TMP] Cleans up the temporary directory via an EXIT trap
- [nightly-common.sh:nightly_init] Requires `VECTORCRAFT_BUILD_CHANNEL=nightly-v1`, exact nightly version matching `VECTORCRAFT_BUILD_SHA[:12]` and `VECTORCRAFT_BUILD_DATE`, clean `git status --porcelain`, absolute `CARGO_TARGET_DIR`/`DIST` without `..`, and `nightly_refuse_signing_env` (no CI signing keys during compilation)
- [nightly_paths.py:OwnedBuildRoot] Refuses non-owned or group/world-accessible cwd (`stat.S_IMODE & 0o077`), symlinks, `..` traversal, and files exceeding `limit`
- [nightly-archive.py:checked_entries] / [nightly-archive.py:verify_headers] Accepts only `vectorcraft`, `vectorcraft-bin`, `vectorcraft.png`, and `APP_DOCS`/`OFL-*.txt` (requiring all core members, `<= 128` members, `<= 512 MiB` per file, `<= 1 GiB` total) and verifies emitted USTAR records after writing
- [nightly-icons.py:read_png] / [nightly-icons.py:main] Requires `assets/app-icon/vectorcraft-1024.png` to be a 1024x1024 8-bit non-interlaced RGBA PNG

## Side Effects
- [check-app-specific.sh:python3] Changes working directory to workspace root, reads packaging/linux/flatpak/ai.storyteller.vectorcraft.yml and ai.storyteller.vectorcraft.bundle.yml via python3, and prints status to stdout
- [env.sh:DIST] Creates the $DIST directory via mkdir -p
- [env.sh:VECTORCRAFT_BUILD_SHA] Invokes git -C "$ROOT" rev-parse HEAD when VECTORCRAFT_BUILD_SHA is unset or empty
- [env.sh:warn] Writes warning output to stdout (when GITHUB_ACTIONS is set) or stderr
- [env.sh:copy_docs] Reads workspace doc/license files and copies them plus $ROOT/licenses/. into the destination directory
- [env.sh:copy_font_licences] Reads $CRAFT_FONTS_DIR/fonts/*/OFL.txt and writes OFL-<family>.txt files into the destination directory
- [env.sh:sha256] Spawns sha256sum or shasum -a 256 subprocesses
- [icons.sh:TMP] Creates a temporary directory via mktemp -d and removes it on exit
- [icons.sh:render] Runs resvg subprocesses to write vectorcraft-1024.png, vectorcraft-macos-512.png, hicolor PNGs (16..512), temporary ICO PNGs, and macOS iconset PNGs
- [icons.sh:cp] Copies assets/app-icon/vectorcraft-small.svg to assets/app-icon/hicolor/scalable/apps/ai.storyteller.vectorcraft.svg
- [icons.sh:cargo] Invokes cargo run -q -p xtask -- ico to write assets/app-icon/vectorcraft.ico
- [icons.sh:iconutil] Invokes iconutil -c icns to write assets/app-icon/vectorcraft.icns when iconutil is present, or logs a warning to stderr otherwise
- [nightly-common.sh:nightly_compile_gui] / [nightly-common.sh:nightly_publish_archive] Creates `$CARGO_TARGET_DIR/nightly-v1/...` and mktemp work dir, runs `cargo build --release --locked`, runs `$NIGHTLY_GUI --version`, and writes final archives exclusively (`open(..., 'xb')` + `fsync`)
- [nightly-archive.py:linux_archive] Writes and verifies flat `.tar.gz` archives inside `OwnedBuildRoot`
- [nightly-icons.py:main] Spawns `ffmpeg` subprocesses, creates/cleans `.nightly-work` under `assets/app-icon`, and writes `vectorcraft-nightly.png`, `vectorcraft-nightly-1024.png`, `vectorcraft-nightly.icns`, and `vectorcraft-nightly.ico`

## Verification
- Run: `bash -n packaging/check-app-specific.sh packaging/env.sh packaging/icons.sh packaging/nightly-common.sh && python3 -m py_compile packaging/nightly-archive.py packaging/nightly-icons.py packaging/nightly_paths.py && ./packaging/check-app-specific.sh`
