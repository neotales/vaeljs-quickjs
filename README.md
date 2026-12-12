# VaelJS QuickJS patch queue

This standalone workspace is a temporary, upstream-first engine fork for
VaelJS Lite. It mirrors the published `rquickjs-sys` and `rquickjs-core`
**0.15.0** sources from
[rquickjs `65683b3eb73a1818287357ddf2c3fddd23d281d4`](https://github.com/DelSkayn/rquickjs/tree/65683b3eb73a1818287357ddf2c3fddd23d281d4),
including QuickJS-NG **0.18.0**, pregenerated target bindings, WASI libc, and
the Wasm shim. The Rust sources and public C API are unchanged.

- `vaeljs-quickjs-sys` 0.0.0-alpha.0 contains QuickJS-NG and its raw Rust bindings.
- `vaeljs-rquickjs-core` 0.0.0-alpha.0 contains the safe bindings and uses the forked sys
  crate. Lite uses core directly under the dependency alias `rquickjs` with
  `loader` and `std`; it does not need the facade.

Both fork crates are MIT licensed. Bundled sources retain their original
licenses and notices. Like upstream, the sys crate does not declare Cargo
`links` metadata. Both builds emit `libquickjs.a` with the same native
symbols: do not link the fork and stock QuickJS into the same binary.

## Patches

The named Test262 fixtures below are from
[`022c08cbd30ff8936afc56e4dca5862fba8388af`](https://github.com/tc39/test262/tree/022c08cbd30ff8936afc56e4dca5862fba8388af/test/language/module-code/top-level-await).
The equivalent Lite regression tests are in `vaeljs-lite-core/tests/top_level_await.rs`
and `vaeljs-lite-core/tests/runtime.rs` in the consumer repository.

| Patch | Reproducer and cause | Remove when |
| --- | --- | --- |
| [0001: Clear async evaluation on settlement](patches/0001-tla-clear-async-evaluation.patch) | Test262 `module-graphs-does-not-hang.js`: entry waits for a synchronous parent of a TLA leaf, then imports a new grandparent. The completed parent still looks pending because only the leaf cleared its async flag. Clear the flag whenever successful evaluation is recorded, before resolving the capability. | A released binding crate bundles the upstream fix and the exact fixture plus timer/SCC regressions pass without this patch. |
| [0002: Reject a module before its parents](patches/0002-tla-rejection-order.patch) | Test262 `rejection-order.js`: A waits for B, but stock notifies A's importer before B's. Reject the current cycle-root capability before visiting its parents, while marking the failure first to guard recursion. | A released binding crate bundles the upstream fix and Test262 plus Lite's diamond and cyclic rejection regressions pass without this patch. |
| [0003: Scope `/v` class restrictions to classes](patches/0003-libregexp-v-inclass.patch) | `/-256(?:color)?$/iv.test("x-256color")` (pattern from `supports-color@11.0.0`) and `/!!/v.test("!!")` should return `true`. `get_class_atom` serves both ordinary atoms and classes, so apply the hyphen and doubled-punctuation restrictions only inside classes. | A released binding crate bundles the upstream fix and the positive and negative `/v` matrix plus `/u` controls pass without this patch. |

To replay, copy the published source trees to the paths above and apply
`patches/*.patch` in numerical order with `git apply` from the workspace root.
Compare the result to the vendored sources before refreshing the upstream pin.

## Local package checks

With the dependencies cached, set `CARGO_TARGET_DIR` outside this repository
and run:

```sh
cargo check --locked --offline --workspace
cargo package --locked --offline --workspace --list
cargo package --locked --offline --workspace --no-verify
```

Package both workspace members together while the renamed sys crate is
unpublished. Cargo stages the sys package locally for the core package; it
removes the sibling `path` from the packaged core manifest and keeps the
exact version requirement. This prototype is not a registry release.
