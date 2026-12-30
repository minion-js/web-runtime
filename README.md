# Minion web runtime

Prebuilt releases of the Minion web runtime: Yoga, Impeller (`impeller-sdk-wasm32`), text layout
and the host bridge compiled to WebAssembly, with the JavaScript that loads them and the default
fonts. `minion setup web` downloads it for its minion-js version and checks it against the
SHA-256 that version pins.

```
https://github.com/minion-js/web-runtime/releases/download/v<version>/minion-web-runtime.zip
https://github.com/minion-js/web-runtime/releases/download/v<version>/SHA256SUMS
```

## Contents

| Files in `minion-web-runtime.zip`   | Purpose                                                                         |
| ----------------------------------- | ------------------------------------------------------------------------------- |
| `minion.js`                         | The page host                                                                   |
| `render-worker.js`, `app-worker.js` | The workers of the runtime                                                      |
| `engine.mjs`, `engine.wasm`         | The WebAssembly runtime and its loader                                          |
| `qr.js`, `qr.wasm`                  | The QR code reader for `CameraView`, loaded on the first scan                   |
| `icu/`                              | Word dictionaries, loaded when a language needs one                             |
| `fonts/`                            | Roboto, Noto Color Emoji and Minion UI, the default font in browsers on Windows |

The zip also holds the licences of the bundled components. Release `v0.0.4` has older file names.
minion-js 0.0.4 installs `v0.0.4-web.2`.

## Building

The [Release workflow](.github/workflows/release.yml) checks out minion-js, installs the
Emscripten release minion-js pins, downloads `impeller-sdk-wasm32` from
[minion-js/impeller-sdk](https://github.com/minion-js/impeller-sdk) by URL and SHA-256, runs
`scripts/web/runtime-build.mjs` and publishes the zip under `v<minion-js version>`.

- **Manual:** run it with a minion-js ref. The version and the Impeller SDK default to the ones
  the ref pins; `stop_after` ends a dry run after the Impeller download or the build.
- **Daily:** it builds every `v*` tag of minion-js that has no release here yet.

minion-js is read through a read-only deploy key whose private key is the `MINION_JS_DEPLOY_KEY`
secret.

## License

Apache License 2.0 ([`LICENSE`](LICENSE)). The fonts are under the SIL Open Font License 1.1; the
bundled third-party components keep their own licenses.
