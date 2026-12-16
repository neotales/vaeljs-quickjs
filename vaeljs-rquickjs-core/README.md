# vaeljs-rquickjs-core

Safe Rust bindings for NeoTales' patched [QuickJS-NG] 0.18.0. The Rust API is
unchanged from [`rquickjs-core` 0.15.0][upstream]; this crate uses
`vaeljs-quickjs-sys` `=0.0.0-alpha.0` for the engine. It is the core crate, not the
upstream `rquickjs` facade that re-exports macros.

Use the same dependency alias and features as VaelJS Lite:

```toml
[dependencies]
rquickjs = { package = "vaeljs-rquickjs-core", version = "=0.0.0-alpha.0", default-features = false, features = ["loader", "std"] }
```

Do not link this fork and the stock `rquickjs` engine into the same binary.

## Engine patches

1. [0001][0001]: Clear async evaluation when a module settles successfully,
   including synchronous parents of top-level `await` dependencies.
2. [0002][0002]: Reject a module's capability before propagating rejection
   to its async parents.
3. [0003][0003]: Apply RegExp `/v` class restrictions only inside classes,
   not to ordinary pattern atoms.

## License and credits

This crate is MIT licensed; see [LICENSE](LICENSE). Credit to Mees Delzenne,
K. (kayo), and the [DelSkayn/rquickjs contributors][upstream] for the upstream
bindings, and to the [QuickJS-NG] contributors and original
[QuickJS](https://bellard.org/quickjs/) by Fabrice Bellard and Charlie Gordon.
The bundled engine and WASI libc licenses ship with `vaeljs-quickjs-sys`.

[upstream]: https://github.com/DelSkayn/rquickjs/tree/65683b3eb73a1818287357ddf2c3fddd23d281d4
[QuickJS-NG]: https://quickjs-ng.github.io/quickjs/
[0001]: https://github.com/vaelworks/vaeljs-quickjs/blob/main/patches/0001-tla-clear-async-evaluation.patch
[0002]: https://github.com/vaelworks/vaeljs-quickjs/blob/main/patches/0002-tla-rejection-order.patch
[0003]: https://github.com/vaelworks/vaeljs-quickjs/blob/main/patches/0003-libregexp-v-inclass.patch
