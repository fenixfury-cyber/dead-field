# Dead Field — GitHub Pages packaging

Packaging of the Godot 4.8 web export (`../web/`, unmodified) so it can be
hosted on GitHub Pages despite GitHub's file limits: the connector push is
UTF-8 text only with a 16 MiB total snapshot limit, and GitHub's web upload
caps at 25 MB/file — the stock `index.wasm` is a 32,012,415-byte binary.

## What changed vs. the stock export

- `index.wasm` → gzip -9 → base64 (100-char lines), split into three text
  files `index.wasm.gz.b64.part1` / `.part2` / `.part3` (joined in order
  before decoding) so each push request stays small.
- `index.pck` (binary) → base64 as `index.pck.b64`.
- `index.js` and both audio worklet `.js` files: **byte-identical** to the
  export (verified with `cmp`).
- `index.html`: only file patched. Two changes:
  1. A bootstrap `<script>` inserted immediately before
     `<script src="index.js">` (see below).
  2. The three cosmetic PNGs (splash `index.png`, favicon `index.icon.png`,
     `index.apple-touch-icon.png`) are inlined as `data:` URIs, so no binary
     files are pushed and nothing 404s.
- The `.import` sidecar files in `../web/` are editor artifacts, not part of
  the runtime, and are not pushed.

## The bootstrap patch (in index.html)

Verified first in `index.js`: the Godot web runtime loads **both** the wasm
and the pck exclusively through `fetch()` (`loadFetch()` / `Preloader`), and
its `init()` re-wraps the wasm response forcing
`Content-Type: application/wasm` before calling
`WebAssembly.instantiateStreaming`. No XMLHttpRequest path is used for these
files on the main thread (XHR appears only in worker/lazy-file code this
export never triggers). The audio worklets load as real files via
`audioWorklet.addModule()` — they are pushed as-is.

The bootstrap therefore:

1. Starts decoding immediately on page load: fetches the three
   `index.wasm.gz.b64.part*` files, joins them, base64-decodes the result,
   gunzips via `DecompressionStream('gzip')`; fetches and
   base64-decodes `index.pck.b64`. Bytes are held in memory.
2. Wraps `window.fetch` before `index.js` runs: requests whose final path
   segment is `index.wasm` are answered with a `Response` carrying the
   decompressed bytes and `Content-Type: application/wasm`; `index.pck`
   likewise with the decoded bytes. All other requests pass through to the
   real fetch. Intercepted calls await the decode promises, so there is no
   race with the engine's own load timing.
3. Safety net: Godot's `instantiateWasm()` calls
   `WebAssembly.instantiateStreaming(...)` with `.then()` but **no
   `.catch()`**, so a streaming failure on a synthetic in-memory Response
   would hang the boot silently. The bootstrap wraps
   `WebAssembly.instantiateStreaming` to retry from an ArrayBuffer clone on
   failure; it is a pass-through when streaming succeeds.

Requires `DecompressionStream` (Chrome 80+, Safari 16.4+, Firefox 113+) —
fine for any current phone browser.

## Verification (run on the packaging VM, Jan 1 2027)

- **Round-trip hashes (SHA-256)** — base64-decode + gunzip of the packaged
  files reproduces the originals exactly:
  - wasm: `ff9a6dd128625680e56144c68144397c3ae8118f7b4af23ade85e5adee4446e0`
    (original and round-tripped identical)
  - pck: `d8298c2394c57f6a88fabe0fade72420053d09984474011473b2b58242f25a5a`
    (original and round-tripped identical)
- **Compile check**: `WebAssembly.compile` in Node on the round-tripped wasm
  bytes succeeded (15 exports, 346 imports).
- **Headless boot test**: Playwright Chromium (headless shell 161,
  SwiftShader WebGL2) served this directory over local HTTP. The Godot
  splash/progress overlay was removed (engine `startGame` resolved) within
  ~10 s; console showed the `Godot Engine v4.8.stable.official` banner and
  WebGL 2.0 initialisation with **zero console errors and zero failed
  requests**; the screenshot shows the live game rendering its arena with
  the ROTATE VIEW button. Screenshot:
  `../github-pages-boot.png` (kept outside the push set).

## Files to push (exact list)

| File | Bytes |
|---|---|
| index.html | 50,273 |
| index.js | 282,807 |
| index.audio.worklet.js | 7,298 |
| index.audio.position.worklet.js | 2,968 |
| index.wasm.gz.b64.part1 | 4,286,924 |
| index.wasm.gz.b64.part2 | 4,286,924 |
| index.wasm.gz.b64.part3 | 4,286,927 |
| index.pck.b64 | 90,557 |
| BUILD_NOTES.md | 4,848 |
| **Total** | **13,299,526 bytes — under the 16 MiB (16,777,216 B) limit, ~3.3 MiB headroom** |

All files are UTF-8 text. Serve from the repo root (Pages: deploy from
branch, `/` root). The page must be reached over HTTP(S) — `fetch` of the
`.b64` files does not work from `file://`.

## Known residual risks

- Not yet tested on a real phone / iOS Safari — the headless test was
  Chromium. The instantiateStreaming ArrayBuffer fallback covers the main
  known Safari divergence, and Dave's phone test remains the deciding check.
- First load downloads ~13 MB of text and decompresses 32 MB in memory;
  expect a few seconds on the progress bar. Nothing is cached between
  visits beyond normal HTTP caching of the `.b64` files.
