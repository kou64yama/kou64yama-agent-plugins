---
name: org-roam-aliases
description: Add or remove aliases on existing Org-roam nodes.
---

# Manage Org-roam aliases

Follow the sibling [Emacs skill](../emacs/SKILL.md) and
[Org-roam find skill](../org-roam-find/SKILL.md) to connect and identify the
node. Resolve ambiguous titles or aliases by ID. Inspect the node, its aliases,
and the target buffer's modified state before editing; preserve unrelated
unsaved changes.

At the verified node's position, call `org-roam-alias-add` or
`org-roam-alias-remove` with the exact requested alias string. Check existing
aliases to avoid duplicate additions or absent removals. Surface ambiguous alias
collisions with other nodes rather than silently choosing one. Pass text as data
and supply arguments explicitly to avoid blocking interactive prompts.

Verify the resulting aliases and save status. Save if implied and no unrelated
unsaved edits existed; otherwise preserve them and report unsaved state. Check
the Org-roam index after saving and report any lag or mismatch.
