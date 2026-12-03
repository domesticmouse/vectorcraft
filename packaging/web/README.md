# Hosting VectorCraft for the web

## Overview

`vectorcraft-web-<version>.zip` (from the GitHub release, or `packaging/web/package.sh`) holds a
static site in `vectorcraft-web-<version>/`:

| File | What it is |
|---|---|
| `index.html` | The page. It loads everything through relative URLs. |
| `vectorcraft-web-<hash>.js` | wasm-bindgen glue (generated, ES module) |
| `vectorcraft-web-<hash>_bg.wasm` | The app, about 13 MB, or 5 MB with compression |
| `vectorcraft-plugin-worker_loader.js`, `vectorcraft-plugin-worker.js`, `vectorcraft-plugin-worker_bg.wasm` | The plug-in worker, which checks plug-ins and runs filters off the page. These names carry no hash. |
| `_headers`, `.htaccess` | Sample header rules for Netlify/Cloudflare Pages and Apache |

There is no server-side code. Upload the folder's contents anywhere that serves static files.

## Any path works

All URLs in `index.html` are relative (`public_url = "./"` in `apps/vectorcraft-web/Trunk.toml`),
so the site works at a domain root (`https://example.com/`), under a prefix
(`https://example.com/tools/vectorcraft/`) and from a CDN bucket. The app's asset names carry a
content hash, so they can be cached forever. `index.html` and the three `vectorcraft-plugin-worker`
files need revalidation.

## Required server settings

- **MIME type:** serve `.wasm` as `application/wasm`. Browsers refuse to stream-compile it under
  any other type, and the app then loads slowly or not at all. Serve `.js` as `text/javascript`.
  Most hosts already do both. For nginx, check that `mime.types` has `application/wasm wasm;`.
- **Compression:** turn on gzip or Brotli for `.wasm`, `.js` and `.html`. That takes the
  download from about 13 MB to about 5 MB. You can also precompress (`brotli -k *.wasm`) and let
  the server send `Content-Encoding: br`.
- **Caching:** `Cache-Control: public, max-age=31536000, immutable` on the hashed
  `vectorcraft-web-<hash>` `.wasm` and `.js` files, and `no-cache` on `index.html` and the
  `vectorcraft-plugin-worker` files. The page refuses a cached worker whose messages differ from
  its own, and plug-ins then fail to install and run until the browser fetches the new worker.
- **Content Security Policy:** a site that sends one must allow four things
  ([CSP Level 3](https://www.w3.org/TR/CSP3/)):
  - The inline `<script type="module">` that Trunk writes into `index.html` to start the app.
    `script-src 'self'` alone blocks it, and the app does not start. A hash of that script in
    `script-src` allows it, or in `script-src-elem` when the policy sets that directive. The
    script changes with each build, so the hash must be taken from the build you deploy.
  - The page and plug-in worker policies can allow WebAssembly compilation with
    `'wasm-unsafe-eval'` in `script-src`, or in `default-src` when `script-src` is absent.
    A policy that blocks WebAssembly prevents the app from starting and plug-ins from installing
    and running.
  - The plug-in worker: `worker-src 'self'`. Without `worker-src`, the browser uses
    `child-src`, then `script-src`, then `default-src`, so a `script-src` that allows the
    site's own scripts is enough only when the policy sets neither `worker-src` nor
    `child-src`. When the policy blocks the worker, the app runs, and plug-ins fail to install
    and run.
  - The requests for the `.wasm` files, which the app and the plug-in worker load with `fetch`,
    and for the font files the app loads: `connect-src 'self'`. Without `connect-src`, the
    browser uses `default-src`. A policy whose `default-src` does not allow the site's own
    files blocks these requests, and neither the app nor the plug-in worker starts.
- **HTTPS:** WebGPU (and the clipboard) only work in a secure context, which means `https://`
  or `http://localhost`. Over plain HTTP elsewhere, the app falls back to WebGL2.
- **No special isolation headers:** VectorCraft doesn't use `SharedArrayBuffer`, so it doesn't
  need `Cross-Origin-Opener-Policy` or `Cross-Origin-Embedder-Policy`. If your site already sends
  COEP `require-corp`, also send `Cross-Origin-Resource-Policy: same-origin` (or `cross-origin`
  when the files live on a CDN) on the app's files.

nginx example:

```nginx
location /vectorcraft/ {
    types { application/wasm wasm; text/javascript js; text/html html; }
    gzip on;
    gzip_types application/wasm text/javascript text/html;
    location ~* /vectorcraft-web-[^/]*\.(wasm|js)$ { add_header Cache-Control "public, max-age=31536000, immutable"; }
    location ~* (index\.html|/vectorcraft-plugin-worker[^/]*)$ { add_header Cache-Control "no-cache"; }
}
```

Local test: `python3 -m http.server 8765` inside the folder, then open http://localhost:8765/.

## Browser requirements

The wasm is built with WebAssembly SIMD (`-C target-feature=+simd128`, `.cargo/config.toml`,
#2786), so it needs a browser that has it:

| Browser | First version |
|---|---|
| Chrome, Edge | 91 |
| Firefox | 89 |
| Safari (macOS and iOS/iPadOS) | 16.4 |

Source: caniuse `wasm-simd` and the WebAssembly feature table (webassembly.org/features). An older
browser can't compile the module. There is no fallback build and no message: the page stays on
"Loading VectorCraft..." and the console shows a WebAssembly compile error. The app also needs
WebGPU or WebGL2 (see "Renderer selection" below). If you must serve older browsers, put a
version check in front of the app on your own page.

## Fonts folder

Builds made with craft-fonts (`CRAFT_FONTS_DIR`, all releases) have a `fonts/` folder beside the
wasm: the Arabic fonts the app fetches instead of embedding (about 8 MB, each next to its OFL
licence). Serve it with the rest of the site. Noto Sans Arabic is fetched before the app starts;
the other families load in the background and appear in the font menus as they arrive.

- Serve `.ttf` as `font/ttf` (the browser checks each file's SHA-256, so a wrong type or a
  rewritten file makes the app skip that font and log `web font …` in the console).
- The folder names are the files' SHA-256 prefixes, so `fonts/*` can be cached forever
  (`Cache-Control: public, max-age=31536000, immutable`); `_headers` and `.htaccess` do this.
- Without the folder the app still runs, but Arabic text shows as boxes.

## Embedding in a page (iframe)

```html
<iframe
  src="https://example.com/vectorcraft/"
  title="VectorCraft vector illustration app"
  style="width: 100%; height: 720px; border: 0;"
  allow="fullscreen; clipboard-read; clipboard-write"
  allowfullscreen>
</iframe>
```

- The app fills the iframe and follows its size, so size the iframe and not the app.
- Keyboard shortcuts go to the iframe after the user clicks into it, as with any embedded app.
- **Cross-origin embeds** work. Preferences are kept in the iframe's `localStorage`. Browsers
  that partition or block third-party storage may forget them between visits, and the app
  then starts with defaults.
- **Sandboxed iframes** need at least
  `sandbox="allow-scripts allow-same-origin allow-downloads allow-popups"`. Without
  `allow-same-origin` there's no storage. Without `allow-downloads`, Save and Export (browser
  downloads) are blocked.
- Don't send `X-Frame-Options: DENY` or a `frame-ancestors` CSP that excludes the embedding page.

## Renderer selection and fallback flags

VectorCraft renders with wgpu. It uses **WebGPU** when the browser has it and falls back to
**WebGL2** on its own. URL query flags override this, and they work on the iframe `src` too:

| Flag | Effect |
|---|---|
| *(none)* | WebGPU if available, otherwise WebGL2 |
| `?webgl` | Force the WebGL2 backend (useful when a WebGPU driver misbehaves) |
| `?cpu` | Force the CPU canvas path (slowest, most compatible) |

For example: `<iframe src="https://example.com/vectorcraft/?webgl" ...>`.

A browser with neither WebGPU nor WebGL2 gets a message in place of the app.

## Interface
- [package.sh:package.sh] Script entry point accepting optional [--skip-build] flag to build and package the web distribution zip (`vectorcraft-web-<version>.zip`).
- [package.sh:--skip-build] Skips running `trunk build --release` and packages existing files in `$ROOT/dist/web`.
- [.htaccess:AddType] Apache MIME type mappings for `.wasm` (`application/wasm`), `.ttf` (`font/ttf`), and `.js` (`text/javascript`).
- [.htaccess:mod_deflate.c] Optional Apache DEFLATE compression rules for `application/wasm`, `text/javascript`, `text/html`, and `font/ttf`.
- [.htaccess:mod_headers.c] Optional Apache `Cache-Control` header rules (`public, max-age=31536000, immutable` for `^vectorcraft-web-.*\.(wasm|js)$|\.ttf$`; `no-cache` for `^(index\.html|vectorcraft-plugin-worker.*)$`).
- [_headers:/*] Global header rule setting `X-Content-Type-Options: nosniff`.
- [_headers:/*.wasm] Header rule setting `Content-Type: application/wasm`.
- [_headers:/vectorcraft-web-*] Header rule setting `Cache-Control: public, max-age=31536000, immutable`.
- [_headers:/index.html] Header rule setting `Cache-Control: no-cache`.
- [_headers:/vectorcraft-plugin-worker*] Header rule setting `Cache-Control: no-cache`.
- [_headers:/fonts/*] Header rule setting `Content-Type: font/ttf` and `Cache-Control: public, max-age=31536000, immutable`.
- Bundle and build configuration: `vectorcraft-web-<version>/` (`index.html`, `vectorcraft-web-<hash>.js`, `vectorcraft-web-<hash>_bg.wasm`, `_headers`, `.htaccess`, optional `fonts/`), `apps/vectorcraft-web/Trunk.toml` (`public_url = "./"`), `.cargo/config.toml` (`-C target-feature=+simd128`), and `CRAFT_FONTS_DIR` (build-time env/option enabling `fonts/`).
- URL query parameters: `?webgl` (force WebGL2 backend), `?cpu` (force CPU canvas path).
- HTTP MIME types (`application/wasm`, `text/javascript`, `text/html`, `font/ttf`) and headers (`Cache-Control` `public, max-age=31536000, immutable` / `no-cache`, `Content-Encoding: br`, `Cross-Origin-Opener-Policy`, `Cross-Origin-Embedder-Policy: require-corp`, `Cross-Origin-Resource-Policy` `same-origin` / `cross-origin`, `X-Frame-Options`, `Content-Security-Policy` `frame-ancestors`).
- HTML iframe attributes: `allow="fullscreen; clipboard-read; clipboard-write"`, `allowfullscreen`, `sandbox="allow-scripts allow-same-origin allow-downloads allow-popups"`.
- Web platform & storage interfaces: `wgpu` (WebGPU, WebGL2, CPU canvas), WebAssembly SIMD (`wasm-simd`), `localStorage`, Clipboard API, Noto Sans Arabic (`fonts/` asset).

## Invariants
- [package.sh:set] Uses `set -euo pipefail` so command errors, unset variables, or failed pipelines abort packaging.
- [package.sh:trunk] Requires the `trunk` executable to be available on `PATH` when `--skip-build` is not supplied, exiting with status 1 otherwise.
- [package.sh:SITE] Requires `$ROOT/dist/web/index.html` to exist before packaging, exiting with status 1 if missing.
- [package.sh:grep] Rejects `$ROOT/dist/web/index.html` if it matches `(src|href)="/[^/]` (root-absolute URLs), exiting with status 1 to preserve sub-path relocatability.
- Purely static web distribution with no server-side code; all URLs in `index.html` are relative (`public_url = "./"`), allowing deployment at a domain root, under a path prefix, or from a CDN bucket.
- Hashed JS/WASM assets and SHA-256-prefixed `fonts/*` paths are immutable and cacheable indefinitely (`Cache-Control: public, max-age=31536000, immutable`), while `index.html` must revalidate (`Cache-Control: no-cache`).
- `.wasm` files must be served with MIME type `application/wasm` (required for browser stream compilation), `.js` as `text/javascript`, and `.ttf` fonts as `font/ttf`; each fetched `.ttf` in `fonts/` is validated against its SHA-256 hash and skipped if altered or served with a wrong MIME type.
- WebGPU and clipboard access require a secure context (`https://` or `http://localhost`); over plain HTTP elsewhere, rendering falls back to WebGL2.
- `SharedArrayBuffer` is unused, so `Cross-Origin-Opener-Policy` and `Cross-Origin-Embedder-Policy` are not required; if `COEP require-corp` is already active, `Cross-Origin-Resource-Policy` (`same-origin` or `cross-origin`) must be served on app assets.
- The WebAssembly binary requires WebAssembly SIMD (`+simd128`) with no fallback build (minimum Chrome/Edge 91, Firefox 89, Safari 16.4) and requires WebGPU or WebGL2 unless `?cpu` is specified; renderer precedence selects WebGPU by default if available and otherwise WebGL2, `?webgl` forces WebGL2, and `?cpu` forces the CPU canvas path.
- Without the `fonts/` directory the app still runs, though Arabic text renders as boxes.
- When embedded in an iframe, the app fills and tracks the iframe dimensions; embedding requires omitting `X-Frame-Options: DENY` and non-matching `frame-ancestors` CSP, and sandboxed iframes require at least `allow-scripts allow-same-origin allow-downloads allow-popups`.

## Side Effects
- [package.sh:env.sh] Sources `../env.sh` to load build environment variables (`ROOT`, `VERSION`, `CARGO_TARGET_DIR`, `DIST`) and `copy_docs`.
- [package.sh:trunk] Spawns `trunk build --release` in `$ROOT/apps/vectorcraft-web` unless `--skip-build` is passed.
- [package.sh:WORK] Removes and recreates `$CARGO_TARGET_DIR/web-package/vectorcraft-web-$VERSION`, copying `$ROOT/dist/web/.`, `_headers`, `.htaccess`, `README.md` (as `HOSTING.md`), and documentation via `copy_docs`.
- [package.sh:zip] Deletes any prior `$DIST/vectorcraft-web-$VERSION.zip`, writes the new zip archive via `zip -qr9`, and prints status and `ls -lh` output to stdout.
- Fetches Noto Sans Arabic from `fonts/` before app startup and loads remaining font families asynchronously in the background, populating font menus as they arrive; logs `"web font …"` to the browser console and skips loading a font if its MIME type is wrong or its SHA-256 check fails.
- Fails to compile on browsers lacking WebAssembly SIMD, leaving the page stuck on `"Loading VectorCraft..."` and logging a WebAssembly compile error to the console; displays a replacement error message in place of the app if the browser supports neither WebGPU nor WebGL2 (and `?cpu` is not set).
- Persists user preferences in the iframe's `localStorage`; if third-party storage is partitioned/blocked or sandbox lacks `allow-same-origin`, preferences are lost between visits and defaults are used.
- Save and Export operations trigger browser file downloads (blocked if a sandboxed iframe lacks `allow-downloads`).
- Keyboard shortcuts only route to an embedded iframe after the user clicks into it to give it focus.

## Verification
- Run: `bash -n packaging/web/package.sh`
