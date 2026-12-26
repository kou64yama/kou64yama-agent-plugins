---
name: org-roam-review
description:
  Review an Org-roam knowledge base for isolated nodes, possible duplicates, and
  unresolved links.
---

# Review an Org-roam knowledge base

Follow the sibling [Emacs skill](../emacs/SKILL.md) to use the running session.
Use [Org-roam graph](../org-roam-graph/SKILL.md) for link structure and
[Org-roam find](../org-roam-find/SKILL.md) for identifying nodes. A review is
read-only; report findings without changing notes, links, or the index.

1. Determine the requested scope and checks. If unspecified, review indexed
   nodes for isolated nodes, potential duplicates, and unresolved node links.
   Note whether the scope is a subset or the entire index. Check for relevant
   unsaved buffers or evidence of stale or missing index entries, and disclose
   limitations; do not silently synchronize or rebuild the database.
2. For isolation, examine incoming and outgoing indexed ID links between nodes;
   count distinct neighboring IDs and include nodes with no indexed edges. State
   the link types and scope used, and label results as isolated in the examined
   index rather than necessarily disconnected from all knowledge.
3. For duplicate candidates, compare titles, aliases, references, and, when
   useful, relevant node content. Deduplicate aliases by node ID before
   comparing. Similar names or shared subjects are evidence for review, not
   proof that nodes should be merged; explain the basis and differences.
4. For unresolved ID links, distinguish destinations absent from the Org-roam
   index from confirmed broken links: the target may be outside the indexed
   scope, unsaved, or not yet indexed. Inspect source and destination context
   where available. Keep ordinary web links separate and do not claim they are
   broken without checking them.
5. Report actionable findings with node titles, IDs, files, link direction,
   evidence, and uncertainty as relevant. Summarize checks and scope, including
   any that could not be completed. Do not merge, delete, retag, or repair nodes
   during a review-only request; use the appropriate sibling editing skill when
   the user requests changes.

Treat user text as data and avoid blocking interactive prompts in
`emacsclient --eval`. If Emacs or Org-roam is unavailable, report the blocker.
