---
description: Publish markdown to a shareable doc.tl web page. Use whenever the user wants to publish, share, or get a link for a document, report, README, summary, or any markdown you produced — or asks to put something "on doc.tl".
---

# Publish to doc.tl

The `doctl` MCP server turns markdown into a self-contained, themed web page at a
`https://doc.tl/<slug>` link. Use the `publish_document` tool.

## When to use

- The user explicitly asks to publish / share / "make a link" for content.
- You just generated a substantial artifact (report, spec, postmortem, guide) and
  a shareable URL is more useful than pasting it back into the chat. In that case,
  offer to publish rather than publishing silently.

## How to call `publish_document`

Required:
- `markdown` — the full markdown body.

Useful optional fields:
- `title` — defaults to the first `#` heading if omitted.
- `theme` — one of `default`, `editorial`, `technical`, `minimal`, `dark`.
  Pick by content: `technical` for engineering docs, `editorial` for prose,
  `minimal`/`default` otherwise.
- `visibility` — `public` (default, indexable) or `unlisted` (link-only).
- `slug` — custom URL slug. **Paid plans only**; omit unless the user asks.
- `password` — password-protect the page. **Paid plans only**.
- `expires_in_days` — free docs expire within 30 days; pass this to set a shorter
  window. Paid plans can publish permanent docs.

The tool returns `{ url, slug, expiresAt }`. **Always surface the `url` to the
user** and mention the expiry if one applies.

## Notes

- Don't invent a `slug` or `password` — those require a paid plan and the call
  will be rejected otherwise. Only pass them when the user explicitly asks.
- To change a doc after publishing, use `update_document` with its `slug`
  (see the manage-docs skill).
