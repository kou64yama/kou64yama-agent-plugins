---
name: org-roam-links
description: Add or inspect links and backlinks between existing Org-roam nodes.
---

# Manage Org-roam links

Follow the sibling [Emacs skill](../emacs/SKILL.md) for operating the running
session and [Org-roam find skill](../org-roam-find/SKILL.md) to identify nodes.

- Resolve source and destination by ID where possible; clarify ambiguous nodes
  and link direction. Inspect the source node, intended insertion context, and
  existing links; preserve unrelated unsaved changes.
- For a requested link, insert an Org `id:` link to the existing destination at
  the appropriate place in the source node. Use `org-roam-node-insert` when its
  interactive selection is available; it can replace an active region or start
  capture for a new node, so confirm the target and region. For noninteractive
  work, construct the link using Org's link facilities and the verified ID. Do
  not create a node or add a reciprocal link unless requested. Avoid duplicate
  links when the requested relationship already exists.
- For inspection, use `org-roam-backlinks-get` for incoming ID links and the
  indexed links for outgoing links. Preserve direction and distinguish repeated
  links, external links, and unresolved destinations. Consult link context
  before describing a relationship's meaning.
- Verify the source content and save status. Save if implied and the buffer had
  no unrelated unsaved edits; otherwise preserve them and report unsaved state.
  Check index reflection after saving and report any lag. Treat supplied text as
  data and avoid blocking interactive prompts in `emacsclient --eval`.
