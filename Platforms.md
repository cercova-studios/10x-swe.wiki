# Platform requirements

Build the tools on macOS or Linux. On Windows, use the Linux environment in WSL.

| Dependency | Requirement |
|---|---|
| Python | 3.11+ |
| Rust | Edition 2024 support |
| Go | 1.22+ |
| Native build tools | C compiler; Linux also needs OpenSSL headers and pkg-config |
| Network | Dependency downloads during source setup |

The default profile provides local keyword search. Neural retrieval uses a
separately configured BGE model and `llama-embedding`. EPUB conversion uses Pandoc
and a supplied cover or configured cover provider. PDF reconstruction uses PDFium
and an external model provider. Dagu coordinates workflows when installed separately.

Bookmark connector credentials are supplied explicitly. macOS also provides
persistent keychain authentication.

[Installation and recovery](Getting-started) · [Tool capabilities](https://github.com/cercova-studios/10x-swe/blob/main/plugins/knowledge/README.md)
