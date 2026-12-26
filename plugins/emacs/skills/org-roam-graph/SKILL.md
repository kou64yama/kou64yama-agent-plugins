---
name: org-roam-graph
description:
  Explore and explain the link graph of Org-roam nodes, including outgoing
  links, backlinks, paths, and connected groups.
---

# Explore the Org-roam graph

Use the running Emacs session and follow the sibling
[Emacs skill](../emacs/SKILL.md) for connecting to Emacs. This is read-only
analysis; do not edit nodes or links.

1. Establish the requested scope: a node and its neighborhood, a path between
   nodes, or a broader view. Resolve nodes by ID where possible; when titles or
   aliases are ambiguous, distinguish candidates by ID and file. Use the sibling
   [Org-roam find skill](../org-roam-find/SKILL.md) for node discovery.
2. Inspect indexed links through Org-roam's APIs or `org-roam-db-query`.
   `org-roam-backlinks-get` retrieves incoming ID links; outgoing ID links can
   be read from the `links` table by source. Resolve destinations against nodes,
   retain edge direction, and distinguish unresolved destinations and other link
   types from edges between indexed nodes. Deduplicate node identities by ID and
   distinguish multiple links from distinct neighbors when counting.
3. Traverse only as far as useful for the question; state the chosen scope,
   depth, and whether paths or connectivity ignore link direction. Include
   isolated nodes when describing a whole-graph view. Use larger traversals or
   graph measures only when helpful, and describe the measure rather than
   treating a high link count as proof of importance.
4. Report representative nodes and directed relationships with IDs or paths
   where needed to disambiguate. Inspect link context or node content when the
   user asks what a relationship means; a link alone does not establish its
   semantic meaning. Distinguish observed links from interpretation and disclose
   stale-index, unindexed-file, unsaved-buffer, and scope limitations when
   relevant. Do not assert that a node is isolated solely from an incomplete or
   stale index.

Treat user-provided search text as data. Avoid blocking interactive prompts in
`emacsclient --eval`. If Emacs or Org-roam is unavailable, report the blocker.
