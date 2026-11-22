# crates/plugins/example/src

## Overview
This directory implements `vectorcraft-plugin-desaturate`, an example object-filter plug-in targeting VectorCraft's plug-in ABI v1 with only `serde_json` as a dependency and no WASI or host imports. It exposes C-ABI `no_mangle` functions for ABI version discovery, static manifest retrieval, host-writable buffer allocation, and filter execution.

During execution, `vc_run` decodes JSON input (`{"objects": [...]}`) and parameter (`{"amount": ...}`) buffers passed from the host, validates that at least one object is present, recursively traverses the JSON tree to interpolate `"rgb"`, `"cmyk"`, and `"lab"` color objects toward grey within their own color models, and returns a packed length/pointer handle to the serialized output JSON.

## Interface
- [lib.rs:vc_abi_version] pub extern "C" fn vc_abi_version() -> u32 (no_mangle)
- [lib.rs:vc_manifest] pub extern "C" fn vc_manifest() -> u64 (no_mangle)
- [lib.rs:vc_alloc] pub extern "C" fn vc_alloc(size: u32) -> u32 (no_mangle)
- [lib.rs:vc_run] pub unsafe extern "C" fn vc_run(input: *const u8, input_len: u32, params: *const u8, params_len: u32) -> i64 (no_mangle)

## Invariants
- [lib.rs:vc_abi_version] Returns constant ABI version 1.
- [lib.rs:vc_manifest] and [lib.rs:pack] Encode returned byte slices as ((bytes.len() as u64) << 32) | bytes.as_ptr() as u64.
- [lib.rs:vc_run] Safety contract requires input and params pointers to originate from [lib.rs:vc_alloc] and remain valid for input_len and params_len bytes respectively.
- [lib.rs:vc_run] Returns -1 when input or params fails JSON deserialization via serde_json::from_slice, and [lib.rs:output] returns -2 when serde_json::to_vec serialization fails.
- [lib.rs:vc_run] Normalizes params["amount"] (default 100.0) by dividing by 100.0 and clamping to [0.0, 1.0].
- [lib.rs:vc_run] Returns serialized {"error": "Select some paths to desaturate."} if doc["objects"] is missing, not an array, or empty.
- [lib.rs:desaturate] Transforms color objects matching model "rgb" (weights 0.2126/0.7152/0.0722), "cmyk" (mean of c/m/y), or "lab" (scales a/b by 1.0 - k), leaving other objects unchanged and recursing through remaining JSON objects and arrays.

## Side Effects
- [lib.rs:vc_alloc] Allocates a Vec<u8> of capacity size and intentionally leaks it via std::mem::forget so the host can write input and parameter bytes without deallocation.
- [lib.rs:output] Serializes JSON output into a Vec<u8> and intentionally leaks it via bytes.leak() so the returned pointer stays valid for the host to read.

## Verification
- Run: `cd crates/plugins/example && ./build.sh`
