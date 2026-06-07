# doc.tl — Claude Code plugin

This directory holds the **`doctl`** Claude Code plugin, which connects Claude to
the [doc.tl](https://doc.tl) MCP server. It's published through the marketplace
manifest at the repo root (`.claude-plugin/marketplace.json`).

## Layout

```
doctl-plugin/doctl/             # the plugin
├── .claude-plugin/plugin.json  # plugin manifest
├── .mcp.json                   # two remote HTTP MCP servers (doctl, doctl-knowledge)
├── skills/                     # publish-doc, manage-docs, knowledge-collections
└── README.md                   # setup + full tool list
```

## Install

Mint an API key at <https://doc.tl>, then:

```bash
export DOCTL_API_KEY="dtl_live_xxxxxxxxxxxx"

# From GitHub:
claude plugin marketplace add marcjfj/doctl
claude plugin install doctl@doctl

# …or from a local clone (run at the repo root):
claude plugin marketplace add .
claude plugin install doctl@doctl
```

Restart or `/reload-plugins`, then `/mcp` to confirm the `doctl` server is
connected. Full setup and the tool list are in [`doctl/README.md`](./doctl/README.md).

## Quick local test (no install)

```bash
claude --plugin-dir ./doctl-plugin/doctl
```
