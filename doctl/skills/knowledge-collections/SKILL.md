---
description: Create and use doc.tl knowledge collections — searchable knowledge bases built from published docs. Use when the user wants a persistent knowledge base, to file docs into a collection, or to search/retrieve knowledge from one (RAG).
---

# doc.tl knowledge collections

A **collection** is a persistent, searchable knowledge base. Documents filed into
it become retrievable via hybrid search (vector + full-text), and each collection
gets its own MCP endpoint at `https://doc.tl/c/<collection-slug>/mcp`. Collections
are a **Team-plan** feature.

There are two sides: managing collections (tools on the main `doctl` server) and
querying one (tools on that collection's own endpoint).

## Managing collections (main `doctl` server)

- `create_collection` — `{ name, visibility?, slug? }` where `visibility` is
  `private` | `unlisted` | `public`. Returns `{ slug, name, visibility, mcpUrl }`.
  **Give the user the `mcpUrl`** — that's how an agent connects to the collection.
- `add_to_collection` — `{ slug, collection }` files an already-published document
  (by its `slug`) into a collection. Returns `{ ok }`.
- `list_collections` — no args; returns the collections the caller can access with
  their `mcpUrl` and `docCount`.

Typical flow: `publish_document` → `add_to_collection`, or create the collection
first and tell the user its `mcpUrl`.

## Querying a collection (its own endpoint)

To search a collection, connect to its `mcpUrl`. The quickest way is to point the
plugin at it by setting `DOCTL_MCP_URL` to the collection endpoint, or add it as a
separate MCP server. Its tools:

- `search_knowledge` — `{ query, k? }` (k = 1–20, default 6). Returns ranked
  `hits` with `snippet`, `heading`, source `url`, and `score`. This is the RAG
  retrieval tool — use it to ground answers in the collection.
- `get_document` — `{ slug }` returns the full markdown of one document.
- `list_documents` — `{ limit? }` table of contents for the collection.
- `publish_document` — if the caller has write access, publishes markdown and
  files it into the collection in one step.

## Tip

When answering a question that should be grounded in a known collection, prefer
`search_knowledge` first, then cite the returned `url`s.
