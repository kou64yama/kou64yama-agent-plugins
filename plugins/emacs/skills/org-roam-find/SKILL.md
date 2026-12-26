---
name: org-roam-find
description:
  Find existing Org-roam nodes by ID, title, alias, or tag using the user's
  Emacs session.
---

# Find Org-roam nodes

Use the running Emacs session and follow the sibling
[Emacs skill](../emacs/SKILL.md) for connecting and operating Emacs. Search is
read-only; do not create or edit a node unless the user separately requests it.

1. Use the supplied ID, title, alias, or tags as search criteria. Look up an ID
   with `org-roam-node-from-id`; for other criteria, inspect the nodes returned
   by `org-roam-node-list` and their title, aliases, and tags. Specify whether a
   match is exact or partial; treat search text as data, not Lisp or a regular
   expression unless the user asks for one.
2. Deduplicate results by node ID: `org-roam-node-list` can include multiple
   entries for a node with aliases. Preserve the matching aliases when reporting
   results. Distinguish nodes in the same file by ID and heading, not just path.
   If a later action requires one node and several match, ask which one to use.
3. Report relevant titles, IDs, paths, and matching aliases or tags. Read the
   node's content only if needed to answer the request, respecting the live
   buffer and any unsaved edits. If the index may be stale, say so; an index
   lookup with no matches does not prove that no unindexed node exists. Do not
   silently create a node or modify the index to resolve a missing result.

Avoid calls that wait for interactive minibuffer input through a blocking
`emacsclient --eval`. If Emacs or Org-roam is unavailable, report the blocker.
