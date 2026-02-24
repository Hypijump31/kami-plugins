# KAMI Seed Plugins

Official collection of seed plugins for the [KAMI](https://github.com/Hypijump31/KAMI) WASM/MCP orchestrator.

## Plugins

| Plugin | Description | Size |
|--------|-------------|------|
| `hash-compute` | SHA-256 / SHA-512 hash computation | 76 KB |
| `base64-codec` | Base64 encode/decode (standard + URL-safe) | 74 KB |
| `regex-extract` | Regex capture group extraction | 430 KB |
| `json-query` | JSON pick, merge, sort, flatten, keys/values | 90 KB |
| `text-transform` | Case conversion, slugify, truncate, word count | 97 KB |
| `csv-query` | CSV parse, filter, select, count | 92 KB |
| `jwt-decode` | JWT header/payload decode (read-only) | 81 KB |
| `url-parse` | URL component parsing and validation | 168 KB |
| `text-diff` | Text diff (line/word/char level, LCS-based) | 73 KB |
| `markdown-to-html` | Markdown to HTML with GFM extensions | 164 KB |

## Installation

```bash
# Install from the registry
kami install Hypijump31/kami-plugins@v0.1.0 --tool hash-compute

# Or install all plugins
kami search "dev.kami"
```

Each plugin is distributed as a `.zip` archive containing:
- `tool.toml` — plugin manifest (MCP metadata, security config)
- `<name>.wasm` — compiled WASM component (wasm32-wasip2)

## Security

All plugins are:
- **Signed** with Ed25519 (signatures in [kami-registry](https://github.com/Hypijump31/kami-registry))
- **Hashed** with SHA-256 (verified at install time)
- **Sandboxed** — no filesystem, no network, no env access by default

## Building from source

Plugins are built from the `PLUGINS/` directory of the main [KAMI repo](https://github.com/Hypijump31/KAMI):

```bash
cd KAMI/PLUGINS/hash-compute
cargo build --target wasm32-wasip2 --release
```

## License

MIT
