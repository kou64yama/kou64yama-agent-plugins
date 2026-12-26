---
name: org-roam-capture
description:
  Create Org-roam nodes using org-roam-capture and the user's existing Emacs
  session and capture templates.
---

# Capture an Org-roam node

Use the running Emacs session and the user's Org-roam configuration. Follow the
sibling [Emacs skill](../emacs/SKILL.md) for connecting and operating Emacs.

1. Determine the requested node title and any content, tags, or links. Inspect
   `org-roam-directory` and `org-roam-capture-templates`; choose an appropriate
   existing template without assuming its key or target. If a necessary choice
   is ambiguous or no suitable template exists, ask or explain the blocker
   rather than changing the configuration.
2. Check existing nodes for the requested title, aliases, or other identifying
   information. If an existing node may represent the same subject, clarify
   whether to use it or create a separate node. Check the resolved target and
   its buffer's modified state before writing; preserve unrelated unsaved work.
   Templates may target an existing file or node, not just a new file.
3. Invoke `org-roam-capture` with the selected template, or its programmatic
   entry point `org-roam-capture-` with an `org-roam-node` and template key.
   Populate the capture with the requested content, preserving template-defined
   structure and identifiers. Treat user content as data, not executable Lisp.
   Handle prompts interactively; do not run a call that waits for minibuffer
   input through a blocking noninteractive `emacsclient --eval`. Account for
   templates that finish immediately or have prompts before choosing a method.
4. Finalize the capture if needed. Verify the node's title, content, ID, target,
   and save state, and check that Org-roam can find it. If the database has not
   indexed it, report that state or update the index using the existing setup.
   On failure or uncertainty, inspect the target and node list before retrying
   to avoid duplicates. Report the result and any unsaved or unindexed state.

If the server, Org-roam, or a necessary interactive interface is unavailable,
report the blocker without creating a node through an unrelated workflow.
