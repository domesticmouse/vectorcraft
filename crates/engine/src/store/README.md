# crates/engine/src/store

## Overview
`crates/engine/src/store` provides HMAC-SHA-256 signing and verification keys for persisted plug-in grants (`grant_keys.rs`). It defines the `GrantKeyStore` abstraction, an in-memory store (`MemoryGrantKeys`), an OS credential-store backend (`OsGrantKeys` via `keyring-core` on non-`wasm32` targets), process/test store selection, and per-folder monotonic grant generation tracking.

## Interface
- [grant_keys.rs:KEY_LEN] `pub const KEY_LEN: usize = 32`
- [grant_keys.rs:GrantKey] `pub struct GrantKey([u8; KEY_LEN])` (`Clone`, `PartialEq`, `Eq`, `Debug`) with [grant_keys.rs:GrantKey::from_bytes] and [grant_keys.rs:GrantKey::random]
- [grant_keys.rs:KeyStoreError] `pub struct KeyStoreError(pub String)` (`Debug`, `Clone`, `PartialEq`, `Eq`, `thiserror::Error`)
- [grant_keys.rs:GrantKeyStore] `pub trait GrantKeyStore: Send + Sync` (`key`, `set_key`, `create_key`, `generation`, `set_generation`)
- [grant_keys.rs:MemoryGrantKeys] `pub struct MemoryGrantKeys` (`Default`, `GrantKeyStore`) with [grant_keys.rs:MemoryGrantKeys::with_key]
- [grant_keys.rs:set_grant_key_store] `pub fn set_grant_key_store(store: Option<Arc<dyn GrantKeyStore>>)`
- [grant_keys.rs:keep_grant_keys_in_memory] `pub fn keep_grant_keys_in_memory()`
- [grant_keys.rs:use_os_grant_keys] `pub fn use_os_grant_keys()` (non-`wasm32`)
- [grant_keys.rs:THREAD_STORE] `pub(crate) static THREAD_STORE: RefCell<Option<Arc<dyn GrantKeyStore>>>` (`#[cfg(test)]` thread-local)
- [grant_keys.rs:current_key] `pub(crate) fn current_key() -> Result<Option<GrantKey>, KeyStoreError>`
- [grant_keys.rs:signing_key] `pub(crate) fn signing_key() -> Result<GrantKey, KeyStoreError>`
- [grant_keys.rs:current_generation] `pub(crate) fn current_generation(folder: &Path) -> Result<u64, KeyStoreError>`
- [grant_keys.rs:set_current_generation] `pub(crate) fn set_current_generation(folder: &Path, generation: u64) -> Result<(), KeyStoreError>`
- [grant_keys.rs:sign] `pub(crate) fn sign(key: &GrantKey, folder: &Path, generation: u64, grants: &[u8]) -> Option<String>`
- [grant_keys.rs:verify] `pub(crate) fn verify(key: &GrantKey, folder: &Path, generation: u64, grants: &[u8], tag: &str) -> bool`

## Invariants
- [grant_keys.rs:KEY_LEN], [grant_keys.rs:GrantKey], and [grant_keys.rs:GrantKey::fmt] `GrantKey` wraps `KEY_LEN` (32) bytes and its `Debug` impl formats `"GrantKey(..)"` without exposing key bytes.
- [grant_keys.rs:KeyStoreError] and [grant_keys.rs:store_error] Error messages never include secret bytes, and unknown `keyring_core` errors map to a generic message.
- [grant_keys.rs:GrantKeyStore::create_key] and [grant_keys.rs:OsGrantKeys::create_key] Check for an existing key before writing, return the key read back from the store (first writer wins), and return `Err` if no key was retained.
- [grant_keys.rs:set_current_generation] Enforces non-decreasing per-folder generations, returning `Err` if the store already holds a generation greater than the requested value.
- [grant_keys.rs:DOMAIN] and [grant_keys.rs:mac_of] On non-`wasm32` targets, computes HMAC-SHA-256 over `DOMAIN` (`b"VectorCraft plug-in grants v1\0"`), 64-bit big-endian folder length + folder bytes, 64-bit big-endian generation length (`8`) + big-endian `u64` generation, and `grants` bytes.
- [grant_keys.rs:sign], [grant_keys.rs:verify], and [grant_keys.rs:from_hex] `sign` emits 64 lowercase hex characters on non-`wasm32` (`None` on `wasm32`); `verify` accepts only lowercase hex tags up to `KEY_LEN * 2` characters and performs constant-time MAC verification (`false` on `wasm32`).
- [grant_keys.rs:OsGrantKeys], [grant_keys.rs:OsGrantKeys::stored], [grant_keys.rs:OsGrantKeys::generation_entry], and [grant_keys.rs:OsGrantKeys::generation] Store secrets as lowercase hex UTF-8 under service `"org.storytold.vectorcraft.plugin-grants"` (account `"hmac-sha256-v1"` for keys; `"generation-v1-" + sha256_hex(folder)` for generations); non-64-hex key secrets yield `Ok(None)`, while non-16-hex generation secrets yield `Err`.
- [grant_keys.rs:OsGrantKeys::store] and [grant_keys.rs:OsGrantKeys::failed] Drop the cached `CredentialStore` connection only on `NoStorageAccess` or `PlatformFailure`, keeping it on `NoEntry`.
- [grant_keys.rs:creation_lock] Requires an absolute lock directory resolved from `%LOCALAPPDATA%` (Windows), `temp_dir` (macOS), or `$XDG_RUNTIME_DIR` (other non-`wasm32`).
- [grant_keys.rs:current_store], [grant_keys.rs:current_key], [grant_keys.rs:signing_key], [grant_keys.rs:current_generation], and [grant_keys.rs:set_current_generation] Outside `#[cfg(test)]`, return `Err` when no store is configured; in `#[cfg(test)]`, `THREAD_STORE` overrides `PROCESS_STORE` and falls back to `SHARED_MEMORY`.

## Side Effects
- [grant_keys.rs:PROCESS_STORE], [grant_keys.rs:SHARED_MEMORY], [grant_keys.rs:set_grant_key_store], [grant_keys.rs:keep_grant_keys_in_memory], and [grant_keys.rs:use_os_grant_keys] Mutate process-global `PROCESS_STORE` `Mutex` and lazily initialize `SHARED_MEMORY`.
- [grant_keys.rs:MemoryGrantKeys::set_key] and [grant_keys.rs:MemoryGrantKeys::set_generation] Mutate `MemoryGrantKeys` internal `Mutex`es (`key` and `generations` map).
- [grant_keys.rs:GrantKey::random] Reads OS random entropy via `getrandom::fill` on non-`wasm32`.
- [grant_keys.rs:OsGrantKeys::store], [grant_keys.rs:OsGrantKeys::failed], [grant_keys.rs:OsGrantKeys::key], [grant_keys.rs:OsGrantKeys::set_key], [grant_keys.rs:OsGrantKeys::create_key], [grant_keys.rs:OsGrantKeys::generation], [grant_keys.rs:OsGrantKeys::set_generation], and [grant_keys.rs:connect] Read and write secrets in the OS credential store via `keyring_core` and update `OsGrantKeys`'s cached store `Mutex`.
- [grant_keys.rs:creation_lock] Reads `LOCALAPPDATA` / `XDG_RUNTIME_DIR`, creates/opens `vectorcraft-plugin-grant-key.lock`, and acquires an exclusive OS file lock.
- [grant_keys.rs:signing_key] and [grant_keys.rs:set_current_generation] May generate/persist a new signing key or persist an updated folder generation in the active `GrantKeyStore`.

## Verification
- Run: `cargo test -p vectorcraft-engine`
