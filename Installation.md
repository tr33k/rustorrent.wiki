# Installation

## Requirements

- A current stable [Rust toolchain](https://rustup.rs)
- Linux, macOS or Windows
- On Linux, the OpenSSL development package (for `https://` trackers), for example `libssl-dev` and `pkg-config`

## Install

```sh
cargo install --locked --git https://github.com/tr33k/rustorrent
```

This places the `rustorrent` program in Cargo's binary folder (`~/.cargo/bin`), which rustup adds to your `PATH`.

## Build from a clone

```sh
git clone https://github.com/tr33k/rustorrent
cd rustorrent
cargo build --release
```

The program is `target/release/rustorrent` (`rustorrent.exe` on Windows).

To build without HTTPS tracker support, and so without a TLS library, add `--no-default-features`.

## Check the installation

```sh
rustorrent --version
rustorrent --help
```

## Update

```sh
cargo install --locked --force --git https://github.com/tr33k/rustorrent
```

## Remove

```sh
cargo uninstall rustorrent
```

The list of torrents and your configuration stay in `~/.rustorrent`. Delete that folder to remove them too.
