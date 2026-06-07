# doc.tl plugin for Claude Code

Connect Claude to [doc.tl](https://doc.tl) — *the publish button for AI output*.
With this plugin, Claude can turn markdown into a beautiful, shareable web page
(`https://doc.tl/<slug>`) and build searchable knowledge collections, all via the
doc.tl MCP server.

## What it adds

- **Two MCP servers** (remote HTTP):
  - `doctl` → `https://doc.tl/api/mcp` — publishing & collection management:
    - `publish_document` — markdown → themed, self-contained web page + link
    - `update_document` — edit a published doc in place
    - `list_documents` — list your published docs
    - `create_collection`, `add_to_collection`, `list_collections` — knowledge bases (Team plan)
  - `doctl-knowledge` → a collection's per-collection endpoint, for RAG retrieval:
    - `search_knowledge`, `get_document`, `list_documents`
    - Point it at a collection by setting `DOCTL_COLLECTION_URL` to the `mcpUrl`
      returned by `create_collection` / `list_collections` (e.g.
      `https://doc.tl/c/<slug>/mcp`). Until set, it mirrors the main endpoint.
- **Skills** that teach Claude when/how to use those tools:
  - `doctl:publish-doc`, `doctl:manage-docs`, `doctl:knowledge-collections`

## Setup

1. **Get an API key.** Sign in at <https://doc.tl> and mint an API key from the
   dashboard (keys look like `dtl_live_…`). The key is shown once.

2. **Set it in your environment** so the plugin can authenticate:

   ```bash
   export DOCTL_API_KEY="dtl_live_xxxxxxxxxxxx"
   ```

   The plugin reads `${DOCTL_API_KEY}` and sends it as `Authorization: Bearer`.

   Optional — override endpoints (defaults shown):

   ```bash
   export DOCTL_MCP_URL="https://doc.tl/api/mcp"        # main server (self-host/staging)
   export DOCTL_COLLECTION_URL="https://doc.tl/c/<slug>/mcp"  # enables doctl-knowledge search
   ```

3. **Install the plugin** (see the marketplace README one level up), or run it
   directly for local testing from the marketplace root:

   ```bash
   claude --plugin-dir ./doctl
   ```

4. Verify the server connected with `/mcp`. Then just ask Claude to "publish this
   as a doc.tl page" and it'll return a link.

## Notes

- Free docs expire within 30 days. Custom slugs, passwords, permanent docs, and
  collections require a paid/Team plan.
- Auth is an opaque Bearer key (SHA-256 hashed server-side); revoke it from the
  dashboard at any time.
