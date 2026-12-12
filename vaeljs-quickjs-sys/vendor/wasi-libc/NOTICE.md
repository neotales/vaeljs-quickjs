# Vendored wasi-libc

`include/` and `lib/libc.a` in this directory are vendored from the
wasi-sdk-24 release (`wasi-sysroot-24.0.tar.gz`,
sha256 `35172f7d2799485b15a46b1d87f50a585d915ec662080f005d99153a50888f08`)
by `scripts/vendor-wasm-libc.sh`. Do not hand-edit them; re-run the script.

- `lib/libc.a`: the wasm32-wasi build of wasi-libc, unmodified.
- `include/`: the subset of wasi-libc's public headers that quickjs's C
  sources need to compile against `libc.a` for `wasm32-unknown-unknown`.
  `wasi/api.h` carries one commented-out `#error` (see the patch step in
  `vendor-wasm-libc.sh`) so it can be included outside an actual wasi
  target; the rest are otherwise unmodified aside from the provenance
  comment the script prepends to each file.

The [wasi-sdk-24 release](https://github.com/WebAssembly/wasi-sdk/tree/wasi-sdk-24)
pins [wasi-libc at `b9ef79d7dbd47c6c5bafdae760823467c2f60b70`](https://github.com/WebAssembly/wasi-libc/tree/b9ef79d7dbd47c6c5bafdae760823467c2f60b70).
Its upstream [license notice](LICENSE) and all three license texts are
bundled here: [Apache 2.0 with LLVM exceptions](LICENSE-APACHE-LLVM),
[Apache 2.0](LICENSE-APACHE), and [MIT](LICENSE-MIT). The archive also contains
code from [cloudlibc](LICENSE-CLOUDLIBC) and [musl](COPYRIGHT-MUSL), whose
original license notices are bundled, and from Doug Lea's dlmalloc 2.8.6,
[dedicated to the public domain under CC0](https://creativecommons.org/publicdomain/zero/1.0/).

wasi-sdk builds and publishes the compiled artifact under
[Apache 2.0 with LLVM exceptions](https://github.com/WebAssembly/wasi-sdk/blob/wasi-sdk-24/LICENSE).
Only `libc.a`'s object code and the headers above are vendored here, not
wasi-sdk's clang/LLVM toolchain.

To update: bump `WASI_SDK_VERSION_MAJOR`/`MINOR` and `WASI_SYSROOT_SHA256`
at the top of `vendor-wasm-libc.sh` (the checksum is published on the
release page, https://github.com/WebAssembly/wasi-sdk/releases/tag/wasi-sdk-<major>),
then re-run `sh scripts/vendor-wasm-libc.sh` from the upstream rquickjs repo
root. Refresh the bundled license texts from that release's wasi-libc
revision at the same time.
