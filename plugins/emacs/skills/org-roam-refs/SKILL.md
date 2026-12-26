---
name: org-roam-refs
description: Add or remove reference identifiers on existing Org-roam nodes.
---

# Manage Org-roam references

Follow the sibling [Emacs skill](../emacs/SKILL.md) and
[Org-roam find skill](../org-roam-find/SKILL.md) to connect and identify the
node. Resolve ambiguous matches by ID. Inspect the node's current references and
the buffer's modified state; preserve unrelated unsaved changes. `ROAM_REFS` is
node metadata, distinct from ordinary links in the body; clarify the intended
operation when that distinction matters.

At the verified node's position, use `org-roam-ref-add` or `org-roam-ref-remove`
with the exact requested reference string. Check for an existing reference or a
reference already associated with another node before adding; resolve ambiguity
without silently transferring it. Avoid duplicate additions and absent removals.
Treat references as data, and supply arguments explicitly to avoid blocking
interactive prompts.

Verify the resulting references and save status. Save if implied and no
unrelated unsaved edits existed; otherwise preserve them and report unsaved
state. Check the Org-roam index after saving and report any lag or mismatch.
