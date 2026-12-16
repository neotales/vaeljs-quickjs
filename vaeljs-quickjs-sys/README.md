# vaeljs-quickjs-sys

Raw Rust FFI bindings for NeoTales' patched [QuickJS-NG] 0.18.0. This crate
vendors the engine and pregenerated bindings from [`rquickjs-sys` 0.15.0][upstream].
The Rust bindings and public C API are unchanged.

Use the safe core crate as VaelJS Lite does, unless you need raw FFI:

```toml
[dependencies]
rquickjs = { package = "vaeljs-rquickjs-core", version = "=0.0.0-alpha.0", default-features = false, features = ["loader", "std"] }
```

The fork and stock `rquickjs-sys` both emit `libquickjs.a` with the same
native symbols. Do not link both into one binary.

## Engine patches

1. [0001][0001]: Clear async evaluation when a module settles successfully,
   including synchronous parents of top-level `await` dependencies.
2. [0002][0002]: Reject a module's capability before propagating rejection
   to its async parents.
3. [0003][0003]: Apply RegExp `/v` class restrictions only inside classes,
   not to ordinary pattern atoms.

## WASI and WebAssembly

For WASI targets, `WASI_SDK` selects a local WASI SDK; if unset, the build
script downloads one. Set `RQUICKJS_SYS_NO_WASI_SDK=1` to provide your own
toolchain via `CC`, `AR`, and `CFLAGS`. For `wasm32-unknown-unknown`, the
build uses bundled wasi-libc and the Wasm shim.

## License and credits

The bindings are MIT licensed; see [LICENSE](LICENSE). Credit to Mees Delzenne,
K. (kayo), and the [DelSkayn/rquickjs contributors][upstream] for the upstream
bindings, and to the [QuickJS-NG] contributors and original
[QuickJS](https://bellard.org/quickjs/) by Fabrice Bellard and Charlie Gordon.
See the [engine license](quickjs/LICENSE) and [wasi-libc notices](vendor/wasi-libc/NOTICE.md)
for the bundled sources.

[upstream]: https://github.com/DelSkayn/rquickjs/tree/65683b3eb73a1818287357ddf2c3fddd23d281d4
[QuickJS-NG]: https://quickjs-ng.github.io/quickjs/
[0001]: https://github.com/vaelworks/vaeljs-quickjs/blob/main/patches/0001-tla-clear-async-evaluation.patch
[0002]: https://github.com/vaelworks/vaeljs-quickjs/blob/main/patches/0002-tla-rejection-order.patch
[0003]: https://github.com/vaelworks/vaeljs-quickjs/blob/main/patches/0003-libregexp-v-inclass.patch
