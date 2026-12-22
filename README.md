<div align="center">

<img src="https://raw.githubusercontent.com/Gandalfoy63/patina/main/brand/intro/full.gif" alt="Patina Companion" width="360">

### Install games on your PCs from your phone.

[![CI](https://img.shields.io/github/actions/workflow/status/Gandalfoy63/patina-companion/ci.yml?branch=main&label=checks&style=flat-square&labelColor=16202c)](https://github.com/Gandalfoy63/patina-companion/actions) [![Licence: GPL-3.0](https://img.shields.io/badge/licence-GPL--3.0-63bdf5?style=flat-square&labelColor=16202c)](LICENSE)

[Patina home](https://github.com/Gandalfoy63/patina) &nbsp;|&nbsp; [Launcher](https://github.com/Gandalfoy63/patina-launcher) &nbsp;|&nbsp; [Depot](https://github.com/Gandalfoy63/patina-depot) &nbsp;|&nbsp; [Companion](https://github.com/Gandalfoy63/patina-companion)

</div>

# Patina Companion

The phone app of [Patina](https://github.com/Gandalfoy63/patina), Android first: browse your Depot and install its games on your own PCs. It needs a linked [Patina Depot](https://github.com/Gandalfoy63/patina-depot).

## Build and run

Clone it with its shared code, the [patina](https://github.com/Gandalfoy63/patina) repository, which sits in `shared/`:

```sh
git clone --recurse-submodules https://github.com/Gandalfoy63/patina-companion.git
cd patina-companion
pnpm install
git config core.hooksPath .githooks   # gitleaks pre-commit hook
```

```sh
pnpm mobile                 # in a desktop window, for development
pnpm mobile:android         # on a connected phone or emulator
pnpm mobile:android:build   # an APK, unsigned until you add a signing key
```

Requirements: Rust (the version in `rust-toolchain.toml` installs itself through rustup), Node.js 26, pnpm, the Tauri system libraries on Linux, and for Android its SDK and NDK.

## Changing shared code

Edit and commit inside `shared/` (a normal checkout of `patina`), push it, then commit the new `shared` revision here. `git submodule update --init` brings a checkout back to the revision this repository expects.

## Checks

```sh
cargo fmt --all --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
cargo deny check
pnpm lint
```

## Licence

GPL-3.0-only, see [LICENSE](LICENSE).
