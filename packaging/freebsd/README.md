# packaging/freebsd

## Overview
The `packaging/freebsd` directory contains a single packaging script, `package.sh`, responsible for building and assembling distributable FreeBSD binary archives for VectorCraft. It reuses shared packaging environment helpers from `../env.sh` and freedesktop metadata assets from `packaging/linux` (`desktop`, `mime.xml`, and `metainfo.xml.in`), pairing them with the compiled `vectorcraft` and `vectorcraft-cli` binaries and documentation files.

Its architectural goal is to produce a self-contained `/usr/local`-style directory tree packaged as `$DIST/vectorcraft-<version>-freebsd-<arch>.tar.gz` for `x86_64` and `aarch64` targets, supporting both native builds and cross-compilation via `CARGO_BUILD_TARGET` while respecting FreeBSD toolchain differences such as `install(1)` lacking `-D` and `amd64`/`arm64` `uname -m` naming.

## Interface
- [package.sh:package.sh] Entry-point bash script that builds and stages a FreeBSD /usr/local-style tarball at $DIST/vectorcraft-<version>-freebsd-<arch>.tar.gz
- [package.sh:--skip-build] CLI flag that skips running cargo build and packages pre-built release binaries
- [package.sh:-h] / [package.sh:--help] CLI flags that print lines 2-13 of the script header and exit with status 0
- [package.sh:APP_ID] Constant application ID (ai.storyteller.vectorcraft) used for desktop, MIME, and metainfo files
- [package.sh:CARGO_BUILD_TARGET] Optional environment variable selecting the cross-compilation target triple (maps aarch64-unknown-freebsd to ARCH=aarch64, others to x86_64)

## Invariants
- [package.sh:set -euo pipefail] Enforces strict shell execution (exit on command error, unset variables, and pipeline failures)
- [package.sh:uname -m] Only amd64/x86_64 (mapped to x86_64) and arm64/aarch64 (mapped to aarch64) host architectures are accepted; unsupported values exit with code 2
- [package.sh:unknown argument] Unrecognized CLI flags exit with status 2 after printing an error to stderr
- [package.sh:mkdir -p] Staging subdirectories are explicitly created before install(1) calls because FreeBSD install(1) lacks -D
- [package.sh:ARCH] The staged vectorcraft-cli --version smoke check only runs when ARCH equals HOST_ARCH so cross-compiled binaries are not executed on the host

## Side Effects
- [package.sh:env.sh] Sources ../env.sh and calls copy_docs, reading/using ROOT, CARGO_TARGET_DIR, VERSION, VECTORCRAFT_BUILD_DATE, and DIST
- [package.sh:cargo build] Invokes cargo build --release --locked -p vectorcraft -p vectorcraft-cli inside $ROOT unless --skip-build is passed
- [package.sh:rm -rf] Deletes and recreates the staging workspace $CARGO_TARGET_DIR/freebsd-package
- [package.sh:install] Copies vectorcraft, vectorcraft-cli, desktop/MIME files, templated metainfo.xml (via sed), hicolor icons (via cp -R), and NOTICE/ASSETS.md docs into $STAGE
- [package.sh:strip] Runs strip on staged vectorcraft and vectorcraft-cli binaries, ignoring failures
- [package.sh:tar] Writes the compressed archive $DIST/vectorcraft-$VERSION-freebsd-$ARCH.tar.gz
- [package.sh:vectorcraft-cli] Executes $STAGE/bin/vectorcraft-cli --version when ARCH matches HOST_ARCH and lists $DIST via ls -lh

## Verification
- Run: `bash -n packaging/freebsd/package.sh`
