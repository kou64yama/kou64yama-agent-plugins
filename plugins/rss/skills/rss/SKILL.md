---
name: rss
description:
  Fetch and inspect RSS, Atom, or JSON Feed articles with the rss command;
  discover feeds advertised by a website.
---

# RSS feeds

Use `rss` to discover feeds, fetch and filter entries, and inspect an entry. If
availability or option support is uncertain, check `rss --version` and the
relevant `rss <command> --help`. Do not guess how to install the command if it
is unavailable.

## Workflow

- Discover feeds advertised on a site's homepage:
  `rss discover https://example.com/`. Use a discovered feed URL in `fetch`.
- Fetch one or more feeds:
  `rss fetch https://example.com/feed.xml https://example.org/feed.xml --limit 10 --since 7d --query 'release -beta' --format json`.
  `--limit` is per feed; `--since` accepts a duration or ISO-8601 date or
  datetime. Query terms are case-insensitive substring matches over title,
  summary, and content; terms are ANDed, quoted phrases are matched together,
  and a leading `-` excludes a term. Filtering precedes the limit. Quote queries
  appropriately for the shell.
- Select `--format json`, `ndjson`, or `text` as needed. JSON is the default.
  For NDJSON including feed errors and summary records, use
  `--format ndjson --ndjson-records`. Use `--content markdown`, `text`, `html`,
  or `none` to choose the body representation.
- Inspect an item from a prior fetch with its feed URL and stable ID, raw GUID,
  or item permalink:
  `rss show --id 'ITEM_ID_OR_URL' https://example.com/feed.xml`. The stable ID
  is scoped to the feed URL. `show` reads the feed's available content; some
  feeds provide only a summary, not the full article.

## Cache and errors

`fetch` normally revalidates cached feeds; `--max-age 15m` may serve a fresh
cached entry without revalidation, while `--refresh` forces revalidation.
`--no-cache` bypasses cache reads and writes. `show` reads cache first; use
`show --refresh` to revalidate, noting that an older item may have rolled out of
the live feed.

Inspect each feed's `status` and `from_cache` and the response's `errors`, even
when some feeds succeeded. Check stderr and exit status on failures; use `-v`
for diagnostics and `rss cache path` or `rss cache list` to inspect the cache.
With `--stale-if-error`, stale cached results may be returned as successful, so
identify them as stale. Clear all cache entries with `rss cache clear` only when
the user requests it.
