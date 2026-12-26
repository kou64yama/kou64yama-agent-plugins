---
name: org-ql-search
description:
  Search Org entries with org-ql-select by TODO state, heading, tags,
  properties, dates, or other criteria.
---

# Search Org entries with org-ql-select

Use the running Emacs session and follow the sibling
[Emacs skill](../emacs/SKILL.md) for connecting and operating Emacs. This skill
searches; it does not alter entries or use a mutating `:action` for a
search-only request.

1. Determine the search scope and criteria. Use explicitly requested files or
   buffers; for an Agenda search, inspect `org-agenda-files` and use its
   resolved files. Do not assume that Agenda files contain all Org entries.
   Search live buffers so unsaved changes are reflected, and disclose relevant
   scope or buffer limitations.
2. Require `org-ql` in the existing session and use `org-ql-select` with a
   quoted query. Choose predicates matching the request, such as `todo`, `tags`,
   `heading`, `property`, `scheduled`, or `deadline`. `heading` matching is
   case-insensitive and can match part of a heading; verify the plain heading
   explicitly when an exact title is required. Treat literal text as data and
   escape regex metacharacters if using a predicate that interprets regexes. For
   a `CUSTOM_ID` lookup use `property` and specify `:inherit nil` when the ID
   must belong to the entry itself. Interpret dates in the user's context.
3. Return only the details needed to answer the request. A read-only `:action`
   runs at each matching heading and can collect its file, heading, TODO state,
   priority, dates, and local `CUSTOM_ID` or `ID`. Distinguish duplicate titles
   by file, outline path, or identifier; do not assume an ID is unique without
   checking. State the search scope and meaningful filters, and report no
   matches or ambiguity accurately. Apply sorting or limits only when useful,
   and disclose truncation.

Avoid Lisp or shell injection when passing user values, and avoid interactive
prompts in a blocking `emacsclient --eval`. If the server or `org-ql` is
unavailable, report the blocker rather than silently using another search tool.
