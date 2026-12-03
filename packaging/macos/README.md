# packaging/macos

## Overview
The `packaging/macos` directory implements the macOS release packaging, signing, notarization, and Apple-silicon nightly pipelines for VectorCraft and `vectorcraft-cli`. `import-cert.sh` handles CI certificate ingestion by decoding a base64 `.p12` Developer ID certificate into an ephemeral, non-interactive keychain and exporting `MACOS_SIGN_IDENTITY` and `MACOS_KEYCHAIN` (falling back gracefully when no certificate secret is present). `package.sh` builds or consumes universal/single-arch release binaries (`aarch64-apple-darwin` and `x86_64-apple-darwin` lipo-combined when `--arch universal`), assembles `VectorCraft.app` using `Info.plist.in` and `entitlements.plist`, signs inside-out with hardened runtime, builds a drag-to-Applications HFS+ UDZO DMG using pre-generated layout assets from `dmg/`, verifies the mounted app signature, packages `vectorcraft-cli` into a zip archive, and optionally runs Apple notarization, stapling, and Gatekeeper assessment.

For Apple-silicon nightly builds (`nightly-v1`), `nightly.sh` compiles the secret-free unsigned `VectorCraft Nightly.app` zip using `nightly_plist.py` (which strips document/URL associations from `Info.plist.in`), `nightly-sign.sh` signs, notarizes, staples, and verifies the bundle in a separate trusted job via `import-cert.sh`, `nightly-verify.sh` validates signed or unsigned archives and queries `--version` and `--launch-profile nightly-v1` under an isolated environment, and `nightly-lib.sh` provides shared bundle/signature/ZIP validation helpers.

`Info.plist.in` and `entitlements.plist` define the bundle metadata and security posture for `VectorCraft.app`. `Info.plist.in` declares bundle identifiers, build-time version/commit placeholders, 25 AppKit system-dialog localizations, `LSMinimumSystemVersion` 11.0, document-type associations (owning VectorCraft's native `.vectorcraft`/`.drawcraft` UTI and `.vctemplate` while claiming `Alternate` rank for interchange and image formats), and the exported UTI `ai.storyteller.vectorcraft.document`. `entitlements.plist` provides a deliberately empty entitlements dictionary for hardened runtime without sandbox or JIT/code-loading exceptions.

## Interface
- [import-cert.sh:APPLE_CERTIFICATE] Input env var containing base64-encoded .p12 Developer ID certificate; when unset or empty, the script warns and exits 0.
- [import-cert.sh:APPLE_CERTIFICATE_PASSWORD] Optional input env var for unlocking the .p12 certificate during security import.
- [import-cert.sh:KEYCHAIN_PASSWORD] Optional input env var for the temporary keychain password (defaults to a random 24-byte hex string from openssl).
- [import-cert.sh:RUNNER_TEMP] Optional input env var selecting the parent directory for the temporary keychain and certificate dir (falls back to TMPDIR or /tmp).
- [import-cert.sh:MACOS_SIGN_IDENTITY] Output variable containing the SHA-1 of the imported Developer ID Application codesigning identity (appended to GITHUB_ENV or printed).
- [import-cert.sh:MACOS_KEYCHAIN] Output variable containing the path to the created temporary keychain database (appended to GITHUB_ENV or printed).
- [package.sh:--arch] CLI flag selecting target architecture: universal (default), aarch64, or x86_64.
- [package.sh:--skip-build] CLI flag skipping cargo build and packaging pre-built release binaries.
- [package.sh:-h] CLI flag (also --help) printing script header usage lines 2-16 and exiting 0.
- [package.sh:MACOS_SIGN_IDENTITY] Optional input env var specifying the codesign identity name or SHA-1 (defaults to "-" for ad-hoc signing).
- [package.sh:MACOS_KEYCHAIN] Optional input env var specifying the keychain passed to codesign via --keychain.
- [package.sh:APPLE_ID] Optional input env var for Apple notarization account ID.
- [package.sh:APPLE_PASSWORD] Optional input env var for Apple app-specific notarization password.
- [package.sh:APPLE_TEAM_ID] Optional input env var for Apple Developer Team ID used by notarytool.
- [package.sh:VECTORCRAFT_BUILD_SHA] Optional input env var substituted into @BUILD_SHA@ in Info.plist.in (defaults to "unknown").
- [package.sh:MACOSX_DEPLOYMENT_TARGET] Exported env var set to "11.0".
- [package.sh:sign] Helper function invoking codesign --force --sign with conditional --timestamp and --keychain options.
- [package.sh:notarize] Helper function submitting a zip or DMG to xcrun notarytool submit --wait --timeout 1h and verifying status == "Accepted".
- [package.sh:stapler_retry] Helper function running xcrun stapler staple/validate with up to 4 attempts.
- [package.sh:hdiutil_retry] Helper function running hdiutil subcommands with up to 5 attempts.
- [nightly.sh:--arch] Secret-free Apple-silicon nightly compiler (`--arch aarch64`) writing unsigned `$DIST/vectorcraft-$VERSION-macos-aarch64-nightly.zip`.
- [nightly-sign.sh:--arch] / [nightly-sign.sh:--input] / [nightly-sign.sh:--output] Trusted nightly signer/notarizer/stapler producing a Gatekeeper-verified `VectorCraft Nightly.app` zip.
- [nightly-verify.sh:--input] / [nightly-verify.sh:--expect] / [nightly-verify.sh:--team] Archive/signature/staple verifier (`signed` or `unsigned`) that runs `--version` and `--launch-profile nightly-v1 --profile-root ... --version` under a clean `env -i`.
- [nightly-lib.sh:MAC_NIGHTLY_APP] / [nightly-lib.sh:MAC_NIGHTLY_ID] / [nightly-lib.sh:mac_nightly_check_zip_entries] / [nightly-lib.sh:mac_nightly_check_bundle] / [nightly-lib.sh:mac_nightly_check_signature] / [nightly-lib.sh:mac_nightly_check_assessment] Shared nightly validation constants and functions.
- [nightly_plist.py:render] / [nightly_plist.py:write_plist] / [nightly_plist.py:main] Renders Nightly `Info.plist` from `Info.plist.in` (`--template`, `--output`, `--version`, `--source-commit`) using `OwnedBuildRoot`.
- [Info.plist.in:CFBundleIdentifier] Bundle identifier "ai.storyteller.vectorcraft" with executable/name "VectorCraft" and package type "APPL".
- [Info.plist.in:@VERSION@] Template placeholder substituted into VectorCraftVersion.
- [Info.plist.in:@SHORT_VERSION@] Template placeholder substituted into CFBundleShortVersionString and CFBundleVersion.
- [Info.plist.in:@BUILD_SHA@] Template placeholder substituted into VectorCraftBuildCommit.
- [Info.plist.in:CFBundleLocalizations] Array of 25 declared AppKit localization codes (en, bg, cs, da, de, el, es, fi, fr, hu, id, it, ja, ka, ko, nl, pl, pt-BR, ru, sv, tr, uk, vi, zh-Hans, zh-Hant).
- [Info.plist.in:CFBundleDocumentTypes] Document type associations declaring Owner rank for VectorCraft Document and VectorCraft Template, and Alternate rank for svg/svgz, pdf, ai/ait, eps, af/afdesign/afpub (Viewer), dxf, emf/wmf, and raster images (png, jpg, jpeg, gif, webp, tif, tiff, bmp).
- [Info.plist.in:UTExportedTypeDeclarations] Exported UTI "ai.storyteller.vectorcraft.document" (conforming to public.data and public.image) for .vectorcraft/.drawcraft extensions and application/x-vectorcraft MIME type.
- [entitlements.plist:entitlements.plist] Hardened-runtime entitlements plist template containing an empty dict element.

### Subdirectories
- [dmg](./dmg/README.md) — Deterministic macOS DMG background artwork, Finder layout assets, and Python generator script (`generate.py`) for packaging VectorCraft.

## Invariants
- [import-cert.sh:umask] Runs with set -euo pipefail and umask 077 so temporary certificate and keychain files restrict access to owner only.
- [import-cert.sh:APPLE_CERTIFICATE] When APPLE_CERTIFICATE is unset or empty, logs a warning and exits 0 without creating a keychain so package.sh falls back to ad-hoc signing.
- [import-cert.sh:CERT_DIR] Allocates a private directory with mktemp -d, removes the decoded .p12 file immediately after security import, and registers an EXIT trap to remove CERT_DIR.
- [import-cert.sh:IDENTITY] Requires at least one "Developer ID Application" identity in the imported keychain; prints identities to stderr and exits 1 if missing.
- [import-cert.sh:KEYCHAIN] Locks keychain timeout to 21600s, authorizes apple-tool:, apple:, and codesign: partitions without UI prompts, and prepends the new keychain to the user search list while retaining existing user keychains.
- [package.sh:package.sh] Runs with set -euo pipefail; unknown CLI flags or unknown --arch values exit 2.
- [package.sh:NOTARIZE] Enables notarization (NOTARIZE=1) only when IDENTITY is not "-" and all three of APPLE_ID, APPLE_PASSWORD, and APPLE_TEAM_ID are non-empty.
- [package.sh:sign] Uses --timestamp=none for ad-hoc "-" signing and --timestamp for real identities; signs VectorCraft.app inside-out (Contents/MacOS/VectorCraft then the bundle without --deep) with --options runtime and entitlements.plist, followed by codesign --verify --strict --deep.
- [package.sh:Info.plist] Substitutes @VERSION@, @SHORT_VERSION@ (${VERSION%%-*}), and @BUILD_SHA@ into Info.plist.in and enforces validity via plutil -lint.
- [package.sh:notarize] Treats any notarytool status other than "Accepted" as failure, attempts to print the notary log if an id is present, and exits 1.
- [package.sh:stapler_retry] Retries xcrun stapler up to 4 times with (try * 20)s backoff and exits 1 if all 4 attempts fail.
- [package.sh:hdiutil_retry] Retries hdiutil commands up to 5 times with (attempt * 10)s backoff and returns 1 if all 5 attempts fail.
- [package.sh:DMG] Uses hdiutil create -srcfolder (-volname "VectorCraft" -fs HFS+ -format UDZO -imagekey zlib-level=9 -ov) instead of makehybrid -hfs to avoid FinderInfo detritus, then mounts the DMG read-only and verifies VectorCraft.app inside with codesign --verify --strict --deep (detaching even on failure).
- [package.sh:CLI_ZIP] Signs vectorcraft-cli with --options runtime (without entitlements.plist) and verifies with codesign --verify --strict; skips stapler because bare Mach-O binaries cannot carry stapled tickets.
- [Info.plist.in:LSMinimumSystemVersion] Fixed at 11.0 to match MACOSX_DEPLOYMENT_TARGET in package.sh.
- [entitlements.plist:entitlements.plist] Empty dict granting no hardened-runtime exceptions (no JIT, unsigned code loading, or sandbox).
- [nightly-lib.sh:mac_nightly_require_secrets] Requires all 6 `MAC_NIGHTLY_SECRETS`, 10-char `APPLE_TEAM_ID`, and optional `NIGHTLY_APPLE_TEAM_ID == APPLE_TEAM_ID` (no ad-hoc fallback).
- [nightly-lib.sh:mac_nightly_check_zip_entries] / [nightly-lib.sh:mac_nightly_check_bundle] Rejects entries outside `VectorCraft Nightly.app`, `..`/symlinks/special files, CLI binaries, non-`arm64` Mach-O slices, mismatched `CFBundleIdentifier`/`VectorCraftVersion`, or any `CFBundleDocumentTypes`/`CFBundleURLTypes`/`UT*Declarations` keys.
- [nightly.sh:nightly_refuse_signing_env] / [nightly-verify.sh:MAC_NIGHTLY_SECRETS] Refuse to compile or execute payload when any signing secret/keychain env var is present; [nightly-sign.sh:cleanup] deletes the temporary keychain and work dir on every exit without executing the payload.
- [nightly_plist.py:render] Requires exact prepared nightly version matching 40-char commit (`match[3] == commit[:12]`), valid `YYYYMMDD` date, `CFBundlePackageType == "APPL"`, and strips all `ASSOCIATIONS` keys while pinning `MAX_TEMPLATE_BYTES` (`256 KiB`).

## Side Effects
- [import-cert.sh:import-cert.sh] Sources ../env.sh relative to the script directory.
- [import-cert.sh:CERT_DIR] Creates a temporary directory via mktemp -d, writes decoded .p12 bytes to vectorcraft-signing.p12, and removes both the file and directory.
- [import-cert.sh:KEYCHAIN] Invokes openssl (when KEYCHAIN_PASSWORD is unset) and security subprocesses to create, configure, unlock, import into, and modify the user keychain search list for $TMP/vectorcraft-signing.keychain-db.
- [import-cert.sh:GITHUB_ENV] Appends MACOS_SIGN_IDENTITY and MACOS_KEYCHAIN lines to the file at $GITHUB_ENV when set, or writes them to stdout.
- [package.sh:package.sh] Sources ../env.sh, exports MACOSX_DEPLOYMENT_TARGET=11.0, and unless --skip-build is passed, invokes cargo build --release --locked -p vectorcraft -p vectorcraft-cli.
- [package.sh:WORK] Removes and recreates $CARGO_TARGET_DIR/macos-package, invokes lipo, copies binaries, icons, license docs (copy_docs), dmg/background.tiff, and dmg/DS_Store, writes Info.plist and PkgInfo, and creates a symlink to /Applications.
- [package.sh:DMG] Runs codesign, hdiutil create/attach/detach (mounting at $WORK/dmg-check), ditto, and when NOTARIZE=1, makes network calls via xcrun notarytool, xcrun stapler, and spctl; writes $DIST/vectorcraft-$VERSION-macos-$ARCH.dmg.
- [package.sh:CLI_ZIP] Runs codesign, ditto, and optionally xcrun notarytool to produce $DIST/vectorcraft-cli-$VERSION-macos-$ARCH.zip, then executes "$WORK/bin/vectorcraft-cli" --version.
- [nightly.sh:ditto] / [nightly-sign.sh:ditto] / [nightly-verify.sh:query] Compile arm64 GUI via `../nightly-common.sh`, generate Info.plist via `nightly_plist.py`, sign/notarize/staple/verify via `codesign`/`notarytool`/`stapler`/`spctl`, write/unpack zips via `ditto --norsrc --noextattr`, and run `perl` 15s-alarm version queries in `nightly-verify.sh`.

## Verification
- Run: `bash -n packaging/macos/import-cert.sh packaging/macos/nightly-lib.sh packaging/macos/nightly-sign.sh packaging/macos/nightly-verify.sh packaging/macos/nightly.sh packaging/macos/package.sh`
