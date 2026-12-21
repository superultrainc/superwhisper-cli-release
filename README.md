# superwhisper-cli-release

Public release artifacts for the [Superwhisper CLI](https://superwhisper.com/cli) and MCP server.
The CLI source lives in a private repo; this repo holds the prebuilt universal macOS binary,
the Claude Desktop `.mcpb` extension bundle, and the install script.

Full command reference and MCP setup guide: [superwhisper.com/docs/get-started/cli](https://superwhisper.com/docs/get-started/cli).

## Install (macOS)

```bash
curl -fsSL https://superwhisper.com/install-cli.sh | bash
```

You can also run the script directly from this repo:

```bash
curl -fsSL https://raw.githubusercontent.com/superultrainc/superwhisper-cli-release/main/install.sh | bash
```

The script installs the latest release to `/usr/local/bin` (or `~/.local/bin`
if that isn't writable). Override with `SUPERWHISPER_VERSION` or
`SUPERWHISPER_BINDIR`.

> **Platform note:** This installer is for macOS only. On Linux, [Superwhisper for Linux](https://superwhisper.com/linux) ships with its own built-in `superwhisper` CLI.

## What you can do

- Search and browse local dictations and meetings (`search`, `history`, `read`, `meetings`, `stats`, `modes`, `export`)
- Manage vocabulary and snippets (`vocab`, `snippets`)
- Control the running macOS app (`record`, `start`, `stop`, `switch`, `settings`, `transcribe`)
- Connect AI assistants over MCP (`superwhisper mcp install`, `superwhisper mcp status`, `superwhisper mcp uninstall`)

See [the full CLI documentation](https://superwhisper.com/docs/get-started/cli) for flags, environment variables, and examples.

## Claude Desktop extension (`.mcpb`)

Releases from `v0.2.0` include `superwhisper-<tag>-macos.mcpb` on the [latest release page](https://github.com/superultrainc/superwhisper-cli-release/releases/latest).
Download it and double-click it, or drag it into the Claude Desktop window, for a no-terminal MCP setup.

## Releases

Binaries are published here automatically by the CLI repo's release workflow
when a `v*` tag is pushed. Releases from `v0.2.0` include the universal macOS tarball,
the Claude Desktop `.mcpb` bundle, and a `checksums.txt`.
