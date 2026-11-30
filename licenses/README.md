# Extra license files

License texts for parts of the vale binary whose sources do not include them. The build copies them into the image next to the license files of the Go modules, which `scripts/go-licenses.sh` takes from the module cache. That script stops the build on a Go module without a license file, and on a package outside the standard library that compiles C sources; their texts would go in a `<module>@<version>/` directory here, as the script describes.

vale embeds `internal/lint/typst/typst.wasm`, typst2vast compiled to WebAssembly. The build stops when vale's `internal/lint/typst/module/Cargo.lock` differs from `typst/Cargo.lock`; then update the crate directories and the copy. It also stops when vale no longer links prose's English tagging model (`tag/aptagmodel`), or when prose's `tag/lang/MODELS.md` names other training data for it.

| Files | Source |
|---|---|
| `LICENSE.en_US-web` | `LICENSE` of [en_US-web](https://github.com/vale-cli/en_US-web), the American English dictionary that vale embeds from `internal/spell/data/` |
| `typst/Cargo.lock` | `internal/lint/typst/module/Cargo.lock` of vale v3.29.0; not copied into the image |
| `typst/crates/<crate>-<version>/` | the license files in the `.crate` file of each crate that `typst/Cargo.lock` builds into the module, checked against the checksum there; proc-macro crates and the crates for other targets (libc, redox_syscall, bitflags, windows-link) are left out |
| `typst/crates/typst-syntax-0.13.1/`, `typst-timing-0.13.1/`, `typst-utils-0.13.1/` | `LICENSE` and `NOTICE` of [typst](https://github.com/typst/typst) at v0.13.1, commit 8ace67d942a4b8c6b9d95b73b3a39f5d0259c7b2; the crates include neither |
| `typst/crates/typst2vast-0.2.0/NOTE` | written for this repository: typst2vast has no license file |
| `typst/rust/` | `COPYRIGHT`, `LICENSE-APACHE`, `LICENSE-MIT` and `library/compiler-builtins/LICENSE.txt` of [Rust](https://github.com/rust-lang/rust) 1.97.1, commit 8bab26f4f68e0e26f0bb7960be334d5b520ea452, whose standard library the `/rustc/` paths in `typst.wasm` name |
| `ud-english-ewt/CC-BY-SA-4.0` | the legal code of [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/legalcode.txt) |
| `ud-english-ewt/NOTICE` | written for this repository: the treebank prose's English model is trained on, with the treebank's own notice |
