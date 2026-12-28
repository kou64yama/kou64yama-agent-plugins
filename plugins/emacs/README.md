# Emacs

Work with an existing Emacs session, Org entries, and Org-roam notes through
`emacsclient`.

## Requirements

An installed `emacsclient` and a running Emacs server are required. Org-roam
workflows require Org-roam in that session; `org-ql-search` requires org-ql.
Capture workflows also use the user's existing capture templates and targets.
The skills do not start an Emacs daemon or configure these packages.

## Skills

| Skill                                                  | Purpose                                                           |
| ------------------------------------------------------ | ----------------------------------------------------------------- |
| [`emacs`](skills/emacs/SKILL.md)                       | Inspect and edit buffers, visit files, and evaluate Emacs Lisp.   |
| [`org-capture`](skills/org-capture/SKILL.md)           | Capture tasks or events using existing Org Agenda templates.      |
| [`org-ql-search`](skills/org-ql-search/SKILL.md)       | Search Org entries by headings, tags, dates, and other criteria.  |
| [`org-roam-find`](skills/org-roam-find/SKILL.md)       | Find nodes by ID, title, alias, or tag.                           |
| [`org-roam-capture`](skills/org-roam-capture/SKILL.md) | Create nodes using existing capture templates.                    |
| [`org-roam-update`](skills/org-roam-update/SKILL.md)   | Update existing nodes.                                            |
| [`org-roam-aliases`](skills/org-roam-aliases/SKILL.md) | Add or remove node aliases.                                       |
| [`org-roam-tags`](skills/org-roam-tags/SKILL.md)       | Add or remove node tags.                                          |
| [`org-roam-refs`](skills/org-roam-refs/SKILL.md)       | Add or remove node references.                                    |
| [`org-roam-links`](skills/org-roam-links/SKILL.md)     | Add or inspect links and backlinks.                               |
| [`org-roam-graph`](skills/org-roam-graph/SKILL.md)     | Explore node neighborhoods, paths, and connected groups.          |
| [`org-roam-review`](skills/org-roam-review/SKILL.md)   | Review possible duplicates, isolated nodes, and unresolved links. |

## Usage

Install this plugin using the
[repository installation instructions](../../README.md#installation), then ask,
for example:

> Use the org-roam-graph skill to show the links and backlinks around my node.

### Load the knowledge graph at the start of a session

To make graph exploration part of each session, add an instruction like this to
your agent's `AGENTS.md`:

```markdown
At the start of each session, use the `org-roam-graph` skill to understand the
structure of the Org-roam knowledge graph. Inspect node titles, tags, links,
backlinks, and major clusters. When you find knowledge relevant to the current
task, read the relevant nodes as needed.

If Org-roam or a required skill is unavailable, briefly report this and continue
the task where possible.
```

Graph and review results depend on the Org-roam index; unsaved or unindexed
changes may not be reflected. The skills preserve unrelated unsaved buffer
changes.
