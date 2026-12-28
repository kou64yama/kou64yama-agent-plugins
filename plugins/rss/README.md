# RSS

Discover feeds and inspect RSS, Atom, and JSON Feed entries with the `rss`
command.

## Requirements

The `rss` command must be installed and available. The skill checks its version
and command help when support is uncertain; it does not install the command.

## Skill

- [`rss`](skills/rss/SKILL.md): discover feeds advertised by a website, fetch
  and filter entries, inspect an entry, and account for cache status and feed
  errors.

## Usage

Install this plugin using the
[repository installation instructions](../../README.md#installation), then ask,
for example:

> Use the rss skill to find this site's feed and show recent entries.

An entry may contain only a summary if the feed does not provide the full
article.
