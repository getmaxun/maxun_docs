---
id: sdk-crawl
title: "Python Web Crawler: Crawl Entire Websites"
description: "Crawl entire websites in Python with the Maxun SDK. Domain, subdomain and path modes, page limits, depth, path filters and sitemap discovery."
sidebar_label: "Crawl"
sidebar_position: 4
---

# Crawl

A crawl robot starts on one page, follows the links it finds and collects the content of every page it visits. Use it to grab a whole documentation site, a blog or a product catalogue.

```python
robot = await maxun.crawl("Example docs", "https://docs.example.com", limit=20)

result = await robot.run()

for page in result.crawl_data:
    print(page["metadata"]["url"])
    print(page.get("markdown", "")[:200])
```

## Options

Every option has a sensible default, so a name and a URL are enough to start.

| Option | Default | Description |
|---|---|---|
| `mode` | `"domain"` | Which links to follow: `"domain"`, `"subdomain"` or `"path"` (see below) |
| `limit` | `50` | Maximum number of pages to crawl |
| `max_depth` | `3` | How many links away from the start page to go |
| `include_paths` | none | Only crawl URLs matching these patterns, e.g. `["/blog/*"]` |
| `exclude_paths` | none | Skip URLs matching these patterns, e.g. `["/admin/*"]` |
| `use_sitemap` | `True` | Also find pages through the site's `sitemap.xml` |
| `follow_links` | `True` | Follow links found on each page |
| `respect_robots` | `True` | Obey the site's `robots.txt` |
| `formats` | `["markdown"]` | What to capture from each page: `markdown`, `html`, `rawHtml`, `text`, `links`, `summary`, `json` (Cloud only), `screenshot-visible`, `screenshot-fullpage` |
| `json_options` | none | (Cloud only) `{"prompt": ..., "schema": ...}` for the `json` format, sent as `crawlConfig.jsonOptions`. See [JSON and PDFs](#json-and-pdfs) |
| `monitor` | `False` | Compare every run with the previous one. See [Monitoring](./sdk-monitoring) |

### Page options

`page_options` sets how every crawled page is loaded and cleaned. Pass a `PageOptions` or a dict; it takes the same keys as [scrape page options](./sdk-scrape#page-options), except `mobile`, and is sent as `crawlConfig.scrapeOptions`. The `rawHtml` format returns each page's full HTML without cleaning, as `page["rawHtml"]`.

```python
from maxun import PageOptions

robot = await maxun.crawl(
    "Docs", "https://docs.example.com", limit=20,
    formats=["markdown", "rawHtml"],
    page_options=PageOptions(include_tags=["article"], timeout=20000),
)
```

Maxun lowers `limit` to at most 1000 and `max_depth` to at most 10.

```python
robot = await maxun.crawl(
    "Docs guides",
    "https://docs.example.com",
    limit=100,
    max_depth=4,
    include_paths=["/guides/*"],
    exclude_paths=["/guides/archive/*"],
    formats=["markdown", "links"],
)
```

## JSON and PDFs

:::info Maxun Cloud only
The `json` format and PDF parsing are available on Maxun Cloud only. Against self-hosted Maxun, the SDK raises `CloudOnlyError` before sending anything.
:::

With `"json"` in `formats`, every page gets a `json` dict shaped by `json_options`, the same as for [scrape](./sdk-scrape#json-format). With only a `prompt`, the shape is worked out once per run, so every page has the same keys.

Crawls skip PDF links unless you set `parse_pdf=True` in `page_options`. Each PDF found is then parsed like a page, at 1 credit per parsed PDF page (at most `max_pdf_pages`, default 50).

```python
robot = await maxun.crawl(
    "Investor documents", "https://example.com/investors",
    limit=30,
    formats=["markdown", "json"],
    json_options={"prompt": "Document title, date and the headline revenue figure"},
    page_options={"parse_pdf": True, "max_pdf_pages": 10},
)

result = await robot.run()

for page in result.crawl_data:
    if page.get("error"):
        continue
    meta = page["metadata"]
    kind = f"PDF, {meta['numPages']} pages" if meta.get("contentType") == "application/pdf" else "page"
    print(meta["url"], kind, page.get("json"))
    print("credits:", meta.get("creditsUsed"))
```

A page whose extraction failed has `json` set to `None` and a `warning`. A PDF that can't be read has an `error` and an `errorCode` such as `PDF_DOWNLOAD_FAILED` or `PDF_TOO_LARGE`. Each page with a `json` result costs 4 extra credits. `json_options` is set when the crawl robot is created; the SDK can only change it later on scrape robots (or for a single run with `run()`). See [JSON Format](/robot/json-extraction) and [PDF Parsing](/robot/pdf-parsing).

## Crawl modes

`mode` decides how far the crawl may wander from the start URL.

| Mode | Starting at `https://example.com/blog` it crawls |
|---|---|
| `domain` | Any page on `example.com` |
| `subdomain` | Pages on `example.com` and its subdomains, such as `docs.example.com` |
| `path` | Only pages under `example.com/blog` |

```python
robot = await maxun.crawl("Blog", "https://example.com/blog", mode="path")
```

## Reading the results

`result.crawl_data` is a list with one entry per page:

```python
result = await robot.run()

for page in result.crawl_data:
    print(page["metadata"]["url"])
    print(page["metadata"].get("title"))
    print(page.get("markdown"))
```

Each page contains the formats you asked for (`markdown`, `html`, `text`, `links`, `json`, ...) plus `metadata` with the page's `url`, `title` and other meta tags, and on Maxun Cloud `creditsUsed`. A page that could not be loaded has an `error` (and on Maxun Cloud an `errorCode`) instead.

:::tip
Large crawls can take a while. `run()` waits until the crawl finishes. Pass `timeout=600` (seconds) to stop waiting sooner; the crawl keeps going on Maxun and you can read it later with `await robot.get_latest_run()`.
:::

## Examples

### A whole documentation site

```python
robot = await maxun.crawl(
    "Product docs",
    "https://docs.example.com",
    limit=200,
    max_depth=5,
)

result = await robot.run()
docs = {
    page["metadata"]["url"]: page["markdown"]
    for page in result.crawl_data
    if "markdown" in page
}
```

### Only blog posts

```python
robot = await maxun.crawl(
    "Blog posts",
    "https://example.com",
    include_paths=["/blog/*"],
    exclude_paths=["/blog/tag/*", "/blog/page/*"],
    limit=50,
)
```

### Keep a knowledge base up to date

Crawl once a week and see which pages were added, removed or changed:

```python
robot = await maxun.crawl("Help center", "https://help.example.com", limit=100, monitor=True)
await robot.schedule(run_every=1, run_every_unit="WEEKS", start_from="MONDAY", at_time_start="06:00")
```

See [Monitoring](./sdk-monitoring) for how to read the changes.

### Summarize every page

```python
robot = await maxun.crawl("Docs summaries", "https://docs.example.com", formats=["summary"], limit=20)

result = await robot.run()
for page in result.crawl_data:
    print(page["metadata"]["url"], "→", page.get("summary"))
```

`summary` uses an LLM. On self-hosted Maxun, also pass `llm_provider`, `llm_api_key` and optionally `llm_model` and `llm_base_url`. On Maxun Cloud, leave them out.

## Managing crawl robots

```python
robots = await maxun.crawl.list()            # all crawl robots
robot = await maxun.robots.find("Blog posts")
await robot.set_list_limit(500)              # crawl more pages from now on
await robot.delete()
```

See [Robot Management](./sdk-robot) to run, schedule and manage robots.