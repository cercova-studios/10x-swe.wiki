# Platform requirements

Build the tools on macOS or Linux. On Windows, use the Linux environment in WSL.
`./knowledge` is a POSIX shell script. `plan` and `doctor` do not run Python. Setup creates the source-insights runtime with `python3 -m venv` at that step, which needs Python 3.11+.

| Dependency | Requirement | Install |
|---|---|---|
| Python | 3.11+ | OS packages |
| Rust | 1.88+ (current locked dependency minimum) | [rustup](https://rustup.rs), then `rustup update stable`. Distro Rust is often older than 1.88 |
| Go | 1.22+ | [go.dev/dl](https://go.dev/dl/) or the OS package (`golang` on Debian/Ubuntu) |
| Native build tools | C compiler; Linux also needs OpenSSL headers and pkg-config | Debian/Ubuntu: `sudo apt-get install -y build-essential pkgconf libssl-dev`. Fedora: `sudo dnf install -y gcc pkgconf-pkg-config openssl-devel`. macOS: `xcode-select --install` and `brew install pkg-config openssl` |
| Disk | 3 GiB free on the install prefix | `./knowledge setup` checks this and keeps compiler temp files on that prefix |
| Network | Dependency downloads during source setup | Required while `./knowledge setup` runs |

The default profile provides local keyword search. Neural retrieval uses a
separately configured BGE model and `llama-embedding`. EPUB conversion uses Pandoc
and a supplied cover or configured cover provider. PDF reconstruction uses PDFium
and an external model provider. Dagu coordinates workflows when installed separately.

Bookmark connector credentials are supplied explicitly. macOS also provides
persistent keychain authentication.

[Installation and recovery](Getting-started) · [Tool capabilities](https://github.com/cercova-studios/10x-swe/blob/main/plugins/knowledge/README.md)
