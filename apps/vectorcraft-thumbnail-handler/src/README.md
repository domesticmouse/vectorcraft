# apps/vectorcraft-thumbnail-handler/src

## Overview
`apps/vectorcraft-thumbnail-handler/src` implements the Windows Explorer COM thumbnail provider DLL (`vectorcraft_thumbnail_handler.dll`) for `.vectorcraft`, `.drawcraft`, and `.vctemplate` files. `lib.rs` provides the portable core—registry specification builders, bounded stream reading (`Document`), PNG decoding/premultiplication (`picture`), and `vectorcraft-cli.exe thumbnail` subprocess orchestration (`render`)—so logic builds and tests on all platforms. `com.rs` (compiled only under `#[cfg(windows)]`) implements the COM `IInitializeWithStream` + `IThumbnailProvider` server (`Provider`), `IClassFactory` (`Factory`), 32-bit top-down `CreateDIBSection` conversion, per-user HKCU registration, and exported DLL entrypoints (`DllMain`, `DllGetClassObject`, `DllCanUnloadNow`, `DllRegisterServer`, `DllUnregisterServer`).

## Interface
- [lib.rs:CLSID] / [lib.rs:CLSID_VALUE] / [lib.rs:THUMBNAIL_SHELL_EX] / [lib.rs:EXTENSIONS] / [lib.rs:DESCRIPTION] Handler CLSID (`{1971F5DA-D761-4655-AB25-6B3825BD1748}`), `IThumbnailProvider` ShellEx GUID (`{e357fccd-a995-4576-b01f-234630154e96}`), supported extensions (`[".vectorcraft", ".drawcraft", ".vctemplate"]`), and class description
- [lib.rs:MAX_FILE] / [lib.rs:MAX_SIDE] / [lib.rs:MAX_PNG] / [lib.rs:DEADLINE] / [lib.rs:CLI] Size, timeout, and executable constants (`256 MiB` input cap, `1024` px max side, `8 MiB` PNG cap, `25s` deadline, `"vectorcraft-cli.exe"`)
- [lib.rs:Picture] / [lib.rs:RegistryValue] Public structs holding premultiplied top-down BGRA pixel data (`width`, `height`, `bgra`) and HKCU `Software\Classes` registry entries (`key`, `name`, `data`)
- [lib.rs:class_key] / [lib.rs:shell_ex_key] / [lib.rs:registry_values] / [lib.rs:names_this_handler] Registry key path builders, registration value generator (`Apartment` threading model), and case-insensitive CLSID matcher
- [lib.rs:read_bounded] / [lib.rs:Document] Stream reader (`Document::new`, `Document::bytes`) reading and caching at most `max` bytes on first access
- [lib.rs:request_size] / [lib.rs:arguments] / [lib.rs:render] / [lib.rs:picture] Sizing (`1..=MAX_SIDE`), CLI argument builder (`thumbnail --size ...`), bounded-deadline subprocess runner (`render`), and 8-bit RGBA PNG decoder/alpha-premultiplier (`picture`)
- [com.rs:DllMain] / [com.rs:DllGetClassObject] / [com.rs:DllCanUnloadNow] / [com.rs:DllRegisterServer] / [com.rs:DllUnregisterServer] `#[unsafe(no_mangle)]` Windows COM server DLL exports (`#[cfg(windows)]`)

## Invariants
- [lib.rs:read_bounded] Rejects streams exceeding `max` bytes with `ErrorKind::InvalidData` (`MAX_FILE` = 256 MiB for documents, `MAX_PNG` = 8 MiB for rendered PNGs); [lib.rs:Document::bytes] consumes the underlying stream once and returns an error on all subsequent calls if the initial read failed
- [lib.rs:request_size] Returns `None` for `cx == 0` and clamps sizes to `MAX_SIDE` (`1024`); [lib.rs:picture] requires non-empty dimensions `<= max_side` and strictly 8-bit RGBA (`ColorType::Rgba`, `BitDepth::Eight`)
- [lib.rs:render] Uses `create_new(true)` staging filenames (`vectorcraft-thumbnail-<pid>-<n>.vectorcraft`), removes both input and `.png` output files via `TempFile::drop`, kills and waits on `vectorcraft-cli` if `deadline` (`DEADLINE` = 25s) expires, and errors on non-zero exit
- [com.rs:#![allow(unsafe_code)]] Scopes `unsafe_code` to COM/GDI/Registry FFI in `com.rs` (`#![deny(unsafe_code)]` inherited everywhere else via workspace lints)
- [com.rs:Provider] Rejects re-initialization (`ERROR_ALREADY_INITIALIZED`), null output pointers (`E_POINTER`), uninitialized `GetThumbnail`, and catches Rust panics with `catch_unwind(AssertUnwindSafe(...))` so panics never unwind across COM into Explorer
- [com.rs:Factory::CreateInstance] Rejects null `iid` or `object` pointers (`E_POINTER`) and non-null `outer` aggregation (`CLASS_E_NOAGGREGATION`); [com.rs:DllGetClassObject] rejects null pointers (`E_POINTER`) and non-matching `CLASS_ID` (`CLASS_E_CLASSNOTAVAILABLE`); [com.rs:DllCanUnloadNow] returns `S_OK` only when atomic `LIVE` count (live `Provider`/`Factory` instances + `LockServer` locks) is `0`
- [com.rs:unregister] Deletes an extension's `ShellEx` key only when its default value matches `names_this_handler`, and treats `ERROR_FILE_NOT_FOUND` on `RegDeleteTreeW` as `Ok(())`

## Side Effects
- [lib.rs:render] Creates and removes temporary `.vectorcraft` and `.png` files in `dir`, spawns `vectorcraft-cli.exe thumbnail` (with `CREATE_NO_WINDOW` on Windows and null stdio), and polls/sleeps (`10` ms) until exit or kill
- [com.rs:staging_folder] Queries `SHGetKnownFolderPath(&FOLDERID_LocalAppDataLow)` (freeing via `CoTaskMemFree`) and creates `%USERPROFILE%\AppData\LocalLow\VectorCraft\Thumbnails` (falling back to `std::env::temp_dir()`)
- [com.rs:dib_section] Allocates a GDI top-down 32-bit `HBITMAP` via `CreateDIBSection` and copies premultiplied BGRA bytes into it (calling `DeleteObject` if `bits` is null)
- [com.rs:DllRegisterServer] / [com.rs:DllUnregisterServer] Read DLL path via `GetModuleFileNameW`, write or delete `HKEY_CURRENT_USER\Software\Classes` registry keys (`RegSetKeyValueW`, `RegGetValueW`, `RegDeleteTreeW`), and broadcast `SHChangeNotify(SHCNE_ASSOCCHANGED, ...)` to Explorer
- [com.rs:DllMain] / [com.rs:Provider] / [com.rs:Factory] Mutate global `MODULE` handle and `LIVE` reference counter atomics

## Verification
- Run: `cargo test -p vectorcraft-thumbnail-handler`
