---
name: org-roam-tags
description:
  Add or remove tags on existing Org-roam nodes using org-roam-tag-add and
  org-roam-tag-remove.
---

# Manage Org-roam node tags

Use the running Emacs session and follow the sibling
[Emacs skill](../emacs/SKILL.md) for connecting and operating Emacs.

1. Identify the requested node and the exact tags to add or remove. Look up the
   node by ID when available; otherwise search titles and aliases and resolve
   ambiguous matches with the user. Inspect its file, position, current tags,
   and buffer's modified state. Preserve unrelated unsaved changes.
2. Visit the identified node in its buffer and put point at that node, not an
   arbitrary heading in the same file. Verify its ID before editing. File-level
   nodes use file tags; heading nodes use heading tags and may inherit tags.
   Distinguish a node's own tags from inherited tags when removing: an inherited
   tag cannot be removed from a child by deleting a local tag. Explain the
   source and ask how to proceed if changing the ancestor would be necessary.
3. Call `org-roam-tag-add` or `org-roam-tag-remove` with the requested list of
   tag strings. Supply arguments explicitly instead of triggering interactive
   completion through a blocking `emacsclient --eval`. Skip already-present
   additions and absent removals where appropriate; do not change unrelated
   tags. Treat titles and tags as data, not executable Lisp.
4. Verify the node's resulting tags and save state. Save when implied by the
   request and the buffer had no unrelated unsaved changes; otherwise preserve
   those changes and report that the buffer is unsaved. Check the Org-roam index
   after saving and report if it has not reflected the change. Report the node
   and actual additions or removals, including any tags that remain due to
   inheritance.

If Emacs or Org-roam is unavailable, report the blocker without editing the
files through an unrelated workflow.
