---
name: org-format
description:
  Write, edit, or check Org mode syntax in Org documents. Use for headings,
  tags, properties, lists, links, timestamps, tables, markup, and blocks.
---

# Org format

Use Org syntax when writing or editing Org files. Consult the linked Org manual
pages for details and syntax not covered here.

## Headlines and tags

Start a headline at the left margin with one or more `*` characters and a space.
The number of stars sets the outline level.
[Headlines](https://orgmode.org/manual/Headlines.html)

Place tags at the end of a headline, enclosed and separated by colons, as in
`:work:urgent:`. Tags contain letters, numbers, `_`, `@`, `#`, or `%`.
[Tags](https://orgmode.org/manual/Tags.html)

## Properties

Place an entry's `:PROPERTIES:` drawer immediately after the headline and any
planning line. Write each property as `:KEY: value` and close the drawer with
`:END:`. Property keys are case-insensitive.
[Property syntax](https://orgmode.org/manual/Property-Syntax.html)

## Lists

Use `-`, `+`, or `*` for unordered items, `1.` or `1)` for ordered items, and
`- term :: description` for description lists. Indent nested items and
continuation lines to keep them within their parent item.

Do not place a `*` list bullet at the left margin, where it denotes a headline.
[Plain lists](https://orgmode.org/manual/Plain-Lists.html)

## Links

Use `[[LINK][description]]` or `[[LINK]]`. Org also recognizes plain URIs with
supported schemes. Escape brackets and applicable backslashes in the link target
when writing bracket links directly.
[Link format](https://orgmode.org/manual/Link-Format.html)

## Timestamps

Use `<2026-12-15 Tue 13:00>` for an active timestamp and
`[2026-12-15 Tue 13:00]` for an inactive timestamp. Active timestamps can place
entries on the agenda; inactive timestamps do not.

Use `<2026-12-15 Tue 13:00-14:00>` for a time range, or join two timestamps with
`--` for a date or time range.
[Timestamps](https://orgmode.org/manual/Timestamps.html)

## Tables

Start each table line with `|` after any indentation. Separate cells with `|`
and begin a horizontal rule with `|-`.
[Tables](https://orgmode.org/manual/Built_002din-Table-Editor.html)

## Inline markup and blocks

Use `*bold*`, `/italic/`, `_underline_`, `=verbatim=`, `~code~`, and
`+strike-through+`. Org does not process syntax inside code or verbatim markup.
[Emphasis and monospace](https://orgmode.org/manual/Emphasis-and-Monospace.html)

Use matching `#+BEGIN_...` and `#+END_...` delimiters for a block type, such as
a source or example block.
[Literal examples](https://orgmode.org/manual/Literal-Examples.html)
