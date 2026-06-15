---
title: "Quick start"
description: "Fetch your first record with hoc247."
weight: 30
---

Once `hoc247` is on your `PATH`, fetch a page. The argument is the path
of the page on hoc247.com (everything after the host), or a full URL:

```bash
hoc247 page <path>
```

By default you get an aligned table. Ask for JSON when you want to pipe it:

```bash
$ hoc247 page <path> -o json
[
  {
    "id": "<path>",
    "url": "https://hoc247.com/<path>",
    "title": "<path>",
    "body": "..."
  }
]
```

## Shape the output

The same flags work on every command:

```bash
hoc247 page <path> --fields id,url        # keep only these columns
hoc247 page <path> --template '{{.Body}}' # just the body text
hoc247 page <path> -o jsonl | jq .url     # one object per line, into jq
```

`-o` takes `table`, `json`, `jsonl`, `csv`, `tsv`, `url`, or `raw`. Left to
`auto`, it prints a table to a terminal and JSONL into a pipe, so the same
command reads well by hand and parses cleanly downstream. See
[output formats](/reference/output/) for the full contract.

## Follow the links

`links` lists the pages a page links to, and each one is a path you can fetch in
turn:

```bash
hoc247 links <path> -n 10                 # the first ten links
hoc247 links <path> -o url                # just the URLs
hoc247 links <path> -o url | head -3 | xargs -n1 hoc247 page
```

## Serve it instead

The same operations are available over HTTP and to agents over MCP:

```bash
hoc247 serve --addr :7777 &
curl -s 'localhost:7777/v1/page/<path>'          # NDJSON, one record per line
hoc247 mcp                                # MCP over stdio: page, links
```

## What to build next

This scaffold ships one example type, `page`, wired end to end so the whole
chain works today. To make it really about hoc247, model the records you
care about in `hoc247/` and declare their operations in
`hoc247/domain.go`. Each one you add shows up as a command here, a route
under `serve`, and a tool under `mcp`, with no extra wiring. The
[guides](/guides/) cover the common jobs.
