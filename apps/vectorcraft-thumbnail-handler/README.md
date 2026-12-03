# apps/vectorcraft-thumbnail-handler

## Overview
`apps/vectorcraft-thumbnail-handler` defines the `vectorcraft-thumbnail-handler` `cdylib` crate (`publish = false`) that builds the Windows Explorer COM thumbnail provider DLL (`IThumbnailProvider` and `IInitializeWithStream`) for `.vectorcraft`, `.drawcraft`, and `.vctemplate` files. It depends on `png` across all platforms (allowing the portable stream/PNG/process logic in `src/lib.rs` to build and run tests everywhere) and on `windows` and `windows-core` on Windows for COM, GDI `HBITMAP` DIB sections, and HKCU registry integration in `src/com.rs`.

## Subdirectories & Boundaries
- [src](./src/README.md) - Implements the portable thumbnail handler core (`lib.rs`) and Windows COM server exports (`com.rs`) for `.vectorcraft`, `.drawcraft`, and `.vctemplate` Explorer thumbnails.
