# doc.tl — Claude Code plugin

A Claude Code [plugin marketplace](https://code.claude.com/docs/en/plugin-marketplaces)
that connects Claude to the [doc.tl](https://doc.tl) MCP server — *the publish
button for AI output*. Claude can turn markdown into a beautiful, shareable web
page and build searchable knowledge collections.

> This repo is the public, installable mirror of the `doctl` plugin. The plugin
> is developed in the private doc.tl app repo and synced here.

## Install

Mint an API key at <https://doc.tl> (it looks like `dtl_live_…`), then:

```bash
export DOCTL_API_KEY="dtl_live_xxxxxxxxxxxx"

claude plugin marketplace add marcjfj/doctl-plugin
claude plugin install doctl@doctl
```

Restart or `/reload-plugins`, then run `/mcp` to confirm the `doctl` server is
connected. Full setup and the tool list are in [`doctl/README.md`](./doctl/README.md).

## Layout

```
.
├── .claude-plugin/marketplace.json   # marketplace catalog → ./doctl
└── doctl/                            # the plugin
    ├── .claude-plugin/plugin.json    # plugin manifest
    ├── .mcp.json                     # two remote HTTP MCP servers (doctl, doctl-knowledge)
    ├── skills/                       # publish-doc, manage-docs, knowledge-collections
    └── README.md                     # setup + full tool list
```

## Quick local test (no install)

```bash
claude --plugin-dir ./doctl
```
