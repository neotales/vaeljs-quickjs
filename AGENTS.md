# Maintaining the QuickJS patch queue

Keep the vendored sources and bindings aligned with the packaged upstream
revision in [README.md](README.md). Record every C change as a numbered patch
and run the corresponding VaelJS Lite regression against stock and patched
builds. Do not change the public ABI or regenerate bindings for private C fixes.

Run `cargo check --locked --offline --workspace` and
`cargo package --locked --offline --workspace --no-verify` using an external
`CARGO_TARGET_DIR`. Do not publish from this prototype.
