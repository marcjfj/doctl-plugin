---
description: List and update documents already published on doc.tl. Use when the user wants to see their docs, edit/revise a published page, change its theme/title/visibility, or extend its expiry.
---

# Manage published doc.tl documents

Two tools on the `doctl` MCP server cover the lifecycle after publishing.

## `list_documents`

Lists the caller's published documents, most recent first.

- `limit` (optional, 1–100, default 20)
- `cursor` (optional) — pass the `nextCursor` from a previous call to page.

Returns `{ documents: [...], nextCursor }`. Use it to find a `slug` before
updating, or to show the user what they've published.

## `update_document`

Edits an existing document in place — the URL/slug stays the same.

Required:
- `slug` — identifies the document (get it from `list_documents` or the URL).

Optional (only send what changes):
- `markdown` — replacement body.
- `title`, `theme`, `visibility` — same value sets as `publish_document`.
- `expires_in_days` — new expiry window.

Returns `{ url, slug, expiresAt }`.

## Tips

- When the user says "update my doc about X", call `list_documents` first to
  resolve the slug rather than guessing.
- Editing content is a full `markdown` replacement, not a patch — send the
  complete new body.
