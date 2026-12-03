# packaging/linux

## Overview
The `packaging/linux` directory contains the Linux distribution build scripts, package manifests, and desktop integration metadata for VectorCraft. Its primary entry point, `package.sh`, compiles (unless skipped) `vectorcraft` and `vectorcraft-cli` in release mode, stages a shared FHS directory tree containing binaries, desktop entry, MIME definitions, AppStream metadata, hicolor icons, and documentation, and produces `.tar.gz`, `.deb`, `.rpm`, and `.AppImage` (with optional `.zsync`) artifacts in `$DIST`.

The remaining scripts and templates handle downstream packaging formats, nightly releases, and desktop integration. `nightly.sh` builds the app-owned GUI-only nightly tar (`vectorcraft-<version>-linux-x86_64-nightly.tar.gz`) via `nightly-archive.py`, `nightly-tar-launch.sh` provides the fixed `craft-common-actions` nightly tarball launcher, `nightly-launch.sh` provides the shared channel-isolated launcher for `package.sh` nightly builds (`tar`, `deb`, `rpm`, `AppImage`), and `nightly-arch-tar.sh` repackages a staged tree into the Arch nightly handoff tarball. `flatpak-bundle.sh` repackages a staged Linux tarball into a single-file `.flatpak` bundle (and optionally an OCI layout) using `flatpak-builder` and the bundle manifest in `flatpak/` while running a sandboxed smoke test by default, and `flatpak-oci.sh` wraps that OCI layout generation and optionally pushes tagged images (`$VERSION-$ARCH` and `stable-$ARCH`) to a container registry via `skopeo`. The `flatpak/` subdirectory holds both the Flathub from-source manifest (`flatpak/ai.storyteller.vectorcraft.yml`) and the release tarball bundle manifest (`flatpak/ai.storyteller.vectorcraft.bundle.yml`). Static metadata and packaging configuration files define the XDG desktop entry (`ai.storyteller.vectorcraft.desktop`), AppStream template (`ai.storyteller.vectorcraft.metainfo.xml.in`), custom MIME types (`ai.storyteller.vectorcraft.mime.xml`), thumbnailer entry (`ai.storyteller.vectorcraft.thumbnailer`), `nfpm` deb/rpm rules (`nfpm.yaml`), and package cache refresh hooks (`postinst.sh`).

## Interface
- [package.sh:--skip-build] Skip cargo release build and package existing binaries
- [package.sh:--formats] Space-separated target formats to build (default: "appimage deb rpm tar")
- [package.sh:--arch-tar-dir] Optional output directory for staging a Nightly Arch tarball handoff via `nightly-arch-tar.sh` (only valid when `IS_NIGHTLY=1`)
- [package.sh:-h | --help] Print usage header from script and exit 0
- [package.sh:has] Helper function checking whether a format token is in $FORMATS
- [package.sh:verify_sha256] Helper function verifying a file's SHA-256 digest via sha256sum -c
- [package.sh:CROSS_ARCH] Optional target architecture override (supports riscv64, x86_64, aarch64, arm64)
- [package.sh:CROSS_TARGET] Optional Rust target triple passed to cargo build --target
- [package.sh:CROSS_COMPILE] Optional binutils prefix used for strip
- [package.sh:EMULATOR] Optional emulator command used to run vectorcraft-cli --version when cross-compiling
- [package.sh:VECTORCRAFT_MAINTAINER] Maintainer string exported for nfpm (default: "VectorCraft maintainers <vectorcraft@storyteller.ai>")
- [package.sh:APPIMAGETOOL] Optional path to an existing appimagetool binary
- [package.sh:GITHUB_REPOSITORY] Repository slug used in AppImage zsync update info (default: "storytold/vectorcraft")
- [flatpak-bundle.sh:--no-test] Skip per-user Flatpak install and sandboxed smoke test
- [flatpak-bundle.sh:--oci] Also export an OCI layout directory alongside the .flatpak bundle
- [flatpak-bundle.sh:-h | --help] Print usage header from script and exit 0
- [flatpak-bundle.sh:TARBALL] Optional positional tarball path (default: $DIST/vectorcraft-$VERSION-linux-$ARCH.tar.gz)
- [flatpak-oci.sh:--push] Push the generated OCI layout to the container registry via skopeo
- [flatpak-oci.sh:-h | --help] Print usage header from script and exit 0
- [flatpak-oci.sh:TARBALL] Optional positional tarball path forwarded to flatpak-bundle.sh
- [flatpak-oci.sh:REGISTRY] Target OCI registry image (default: "ghcr.io/storytold/vectorcraft")
- [flatpak-oci.sh:TAG] Target OCI image tag (default: "$VERSION-$ARCH")
- [flatpak-oci.sh:GITHUB_TOKEN] Authentication token passed to skopeo --dest-creds when --push is used
- [flatpak-oci.sh:GITHUB_ACTOR] Registry username for skopeo --dest-creds (default: "storytold")
- [postinst.sh:exit 0] Post-install/post-remove script entry point refreshing desktop, MIME, and icon caches
- [nightly.sh:--arch] App-owned GUI-only nightly tar builder (`--arch x86_64` on Linux) producing `$DIST/vectorcraft-$VERSION-linux-x86_64-nightly.tar.gz` via `../nightly-common.sh` and `../nightly-archive.py`
- [nightly-arch-tar.sh:source_tree] Positional script (`source_tree work destination basename`) staging `bin/.vectorcraft-nightly/vectorcraft-bin` + `bin/vectorcraft` (`nightly-launch.sh`) into a `.tar.gz`
- [nightly-launch.sh:real_bin] POSIX `/bin/sh` launcher locating sibling `vectorcraft-bin` and passing `--launch-profile nightly-v1 --profile-root ...` (or forwarding `--version`/`-V`/`--help`/`-h`/`--launch-profile` directly)
- [nightly-tar-launch.sh:target] Generated `craft-common-actions` POSIX `/bin/sh` launcher starting `$dir/vectorcraft-bin` with `$XDG_DATA_HOME/ai.storyteller.vectorcraft.nightly`
- [ai.storyteller.vectorcraft.desktop:Desktop Entry] XDG desktop entry launching vectorcraft %F with WM class ai.storyteller.vectorcraft and declared MIME associations
- [ai.storyteller.vectorcraft.metainfo.xml.in:component] AppStream desktop-application metadata template with @VERSION@ and @DATE@ placeholders
- [ai.storyteller.vectorcraft.mime.xml:mime-info] Shared-mime-info declarations for application/x-vectorcraft, application/x-vectorcraft-template, application/x-ai-template, and application/x-affinity
- [ai.storyteller.vectorcraft.thumbnailer:Thumbnailer Entry] Freedesktop thumbnailer running `vectorcraft-cli thumbnail --size %s %i %o` for `application/x-vectorcraft` and `application/x-vectorcraft-template`
- [nfpm.yaml:contents] nfpm package specification producing .deb and .rpm packages from ${STAGE} using `${NFPM_NAME}`, `${NFPM_BIN}`, and `${NFPM_CLI}`
- [flatpak/ai.storyteller.vectorcraft.yml:id] From-source Flathub Flatpak manifest (`org.freedesktop.Platform` `25.08`, `org.freedesktop.Sdk.Extension.rust-stable`, `cups-client` v2.4.20 + offline `cargo` build of `vectorcraft`)
- [flatpak/ai.storyteller.vectorcraft.bundle.yml:id] Release Flatpak bundle manifest used by `flatpak-bundle.sh` (`no-debuginfo: true`, `cups-client` v2.4.20 + prebuilt `stage/` artifacts)

## Invariants
- [package.sh:ARCH] Only accepts riscv64, x86_64, aarch64, or arm64 (mapped to aarch64); exits 2 on unsupported architectures
- [package.sh:--arch-tar-dir] Exits 2 if `--arch-tar-dir` is passed on a non-nightly build or resolves to the same real directory as `$DIST`
- [nightly.sh:ARCH] Only accepts `--arch x86_64` on `Linux`, refuses to replace an existing `$OUTPUT`, and requires frozen clean nightly env/git state via `nightly_init`
- [nightly-launch.sh:real_bin] Exits 2 if no executable `vectorcraft-bin` exists in candidate paths, requires `HOME` when `XDG_DATA_HOME` is unset outside version/help/launch-profile queries, and never emits a duplicate `--` delimiter
- [nightly-tar-launch.sh:profile_root] Must match the `craft-common-actions` `nightly-launcher.sh.in` template byte-for-byte for the shared nightly producer
- [package.sh:APPIMAGE_RUNTIME_SHA256] AppImage packaging is restricted to architectures with a pinned runtime SHA-256 (x86_64 and aarch64) and exits 2 otherwise
- [package.sh:verify_sha256] Downloaded and cached appimagetool (v1.9.1) and type2-runtime (v20251108) binaries must pass SHA-256 verification before use
- [package.sh:OUT] Removes any pre-existing $OUT.zsync before running appimagetool so stale zsync files cannot mask a missing zsyncmake binary
- [package.sh:nfpm] Replaces literal ${STAGE} in nfpm.yaml with the staging path before invoking nfpm because nfpm does not expand environment variables in contents[].src
- [flatpak-bundle.sh:ARCH] Only accepts x86_64, aarch64, or arm64 (mapped to aarch64); exits 2 on unsupported architectures
- [flatpak-bundle.sh:TARBALL] Requires the input tarball to exist and contain an executable `bin/vectorcraft` binary, exiting 1 otherwise; for nightly builds (`FLATPAK_ID != $APP_ID`, i.e. `VECTORCRAFT_BUILD_CHANNEL=nightly-v1` or `VERSION=*-nightly*`), requires an executable `bin/vectorcraft-bin` in the tarball (exiting 1 otherwise) and rewrites desktop, metainfo, MIME, icon, and manifest files to `ai.storyteller.vectorcraft.nightly`
- [flatpak/ai.storyteller.vectorcraft.yml:finish-args] / [flatpak/ai.storyteller.vectorcraft.bundle.yml:finish-args] Both manifests must declare `id == "ai.storyteller.vectorcraft"`, `command == "vectorcraft"`, and matching `runtime`, `runtime-version`, `sdk`, and `finish-args` (checked by `packaging/check-app-specific.sh`)
- [flatpak-oci.sh:OUT_OCI] Requires $DIST/vectorcraft-$VERSION-linux-$ARCH-oci to exist after invoking flatpak-bundle.sh --oci --no-test, exiting 1 otherwise
- [ai.storyteller.vectorcraft.mime.xml:application/x-affinity] Matches *.afdesign and *.afpub only when magic bytes \x00\xff\x4b\x41 appear at offset 0 and nsrP at offset 8
- [ai.storyteller.vectorcraft.metainfo.xml.in:requires] Declares minimum display_length >= 760 and uses only AppStream 0.15-compatible URL types
- [nfpm.yaml:overrides] Uses version_schema: semver and requires GLIBC_2.35 (libc6 >= 2.35 on deb; libm.so.6(GLIBC_2.35)(64bit) on rpm) along with libgcc_s, libxkbcommon, and Vulkan or EGL
- [postinst.sh:exit 0] Treats cache update tools (update-desktop-database, update-mime-database, gtk-update-icon-cache) as optional, ignoring failures and always exiting 0

## Side Effects
- [package.sh:cargo] Invokes cargo build --release --locked (unless --skip-build) and strips binaries in $CARGO_TARGET_DIR/linux-package/root
- [package.sh:STAGE] Deletes and recreates $CARGO_TARGET_DIR/linux-package, runs sed on metainfo.xml.in and nfpm.yaml, copies assets/docs/thumbnailer, rewrites nightly desktop/metainfo/CLI wrappers into `vectorcraft-nightly` when `IS_NIGHTLY=1`, and optionally runs desktop-file-validate and appstreamcli validate
- [nightly.sh:STAGE] Compiles GUI via `nightly_build_gui`, stages `vectorcraft-bin`, `nightly-tar-launch.sh`, `vectorcraft-nightly.png`, and notices, creates `$OUTPUT` via `../nightly-archive.py` and `nightly_publish_archive`
- [nightly-arch-tar.sh:tar] Copies `source_tree`, moves `vectorcraft-bin` into `bin/.vectorcraft-nightly/`, installs `nightly-launch.sh` as `bin/vectorcraft`, and writes `$destination/$basename.tar.gz`
- [package.sh:curl] Downloads appimagetool and AppImage type2-runtime over HTTPS into $CARGO_TARGET_DIR if not present locally and sets executable permissions on appimagetool
- [package.sh:DIST] Writes .tar.gz, .deb, .rpm, .AppImage, and (when zsyncmake is available) .AppImage.zsync artifacts into $DIST, executing appimagetool with APPIMAGE_EXTRACT_AND_RUN=1 and running vectorcraft-cli --version
- [flatpak-bundle.sh:WORK] Deletes and recreates $CARGO_TARGET_DIR/flatpak-bundle, extracts the tarball, adds the user Flathub remote, runs flatpak-builder --user, and writes $DIST/$BASENAME.flatpak (and $DIST/$BASENAME-oci when --oci is set)
- [flatpak-bundle.sh:TEST] When --no-test is not set, installs the bundle per-user via flatpak install --user and executes vectorcraft-cli --version and ls inside the Flatpak sandbox
- [flatpak-oci.sh:PUSH] Runs flatpak-bundle.sh --oci --no-test and, when --push is set, pushes OCI images to $REGISTRY:$TAG and $REGISTRY:stable-$ARCH using skopeo copy
- [postinst.sh:update-desktop-database] Updates system /usr/share/applications, /usr/share/mime, and /usr/share/icons/hicolor caches when the corresponding tools are installed

## Verification
- Run: `bash -n packaging/linux/flatpak-bundle.sh packaging/linux/flatpak-oci.sh packaging/linux/nightly-arch-tar.sh packaging/linux/nightly-launch.sh packaging/linux/nightly-tar-launch.sh packaging/linux/nightly.sh packaging/linux/package.sh packaging/linux/postinst.sh`
