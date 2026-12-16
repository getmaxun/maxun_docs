---
id: sdk-search
title: "Python: Web Search & Scrape Results"
description: "Run web searches from Python with the Maxun SDK. Get titles and URLs (discover mode) or full page content (scrape mode), filtered by time."
sidebar_label: "Search"
sidebar_position: 5
---

# Search

A search robot searches the web (with DuckDuckGo) and returns the results. It can also open each result and scrape its content, so you get search plus page content in one step.

```python
robot = await maxun.search("AI news", "AI model releases", time_range="week")

result = await robot.run()

for item in result.search_data["Search Results"]["results"]:
    print(item["title"], item["url"])
```

## Options

| Option | Default | Description |
|---|---|---|
| `mode` | `"discover"` | `"discover"` returns titles, URLs and snippets. `"scrape"` also opens every result and scrapes it |
| `limit` | `10` | Number of results |
| `time_range` | any time | Only results from the last `"day"`, `"week"`, `"month"` or `"year"` |
| `formats` | `["markdown"]` | In scrape mode, what to capture from each result: `markdown`, `html`, `rawHtml`, `text`, `links`, `summary`, `json` (Cloud only), `screenshot-visible`, `screenshot-fullpage` |
| `json_options` | none | (Cloud only) In scrape mode, `{"prompt": ..., "schema": ...}` for the `json` format, sent as `searchConfig.jsonOptions`. See [JSON and PDFs](#json-and-pdfs) |
| `country` | none | (Cloud only) Two-letter ISO 3166-1 alpha-2 country code, e.g. `"us"`, `"de"`, `"gb"` |
| `lang` | none | (Cloud only) Two-letter ISO 639-1 language code, e.g. `"en"`, `"de"` |
| `page_options` | none | (Cloud only) In scrape mode, [page options](./sdk-scrape#page-options) for every result, without `mobile` |

### Country, language and page options

:::info Maxun Cloud only
Country and language filters, page options and the 100-result cap are Maxun Cloud only.
:::

```python
robot = await maxun.search(
    "German AI news", "KI Nachrichten",
    country="de", lang="de", time_range="week",
)
```

`country` and `lang` are sent lowercase in `filters`. `page_options` (sent as `searchConfig.scrapeOptions`) only applies with `mode="scrape"`. Maxun lowers `limit` to at most 100.

## Search modes

### Discover

The default. Fast: returns the search results themselves, without visiting the pages.

```python
robot = await maxun.search("Scraping tools", "open source web scraping tools", limit=20)

result = await robot.run()

for item in result.search_data["Search Results"]["results"]:
    print(item["position"], item["title"])
    print(item["url"])
    print(item["description"])
```

### Scrape

Pass `mode="scrape"` to open every result and get its content in the formats you choose.

```python
robot = await maxun.search(
    "Scraping guides",
    "how to scrape a website with python",
    mode="scrape",
    limit=5,
    formats=["markdown", "links"],
)

result = await robot.run()

for page in result.search_data["Search Results"]["results"]:
    print(page["metadata"]["url"])
    print(page.get("markdown", "")[:300])
```

Each scraped result has the formats you asked for plus `metadata` (`url`, `title`, ...) and `searchResult` (the original `position` and title in the search results). A result that could not be opened has an `error` instead.

### JSON and PDFs

:::info Maxun Cloud only
The `json` format and PDF parsing are available on Maxun Cloud only. Against self-hosted Maxun, the SDK raises `CloudOnlyError` before sending anything.
:::

In scrape mode, `"json"` gives each result a `json` dict shaped by `json_options`, as for [scrape](./sdk-scrape#json-format). Results that are PDFs are parsed instead of skipped (1 credit per parsed PDF page); pass `page_options={"parse_pdf": False}` to skip them, or lower `max_pdf_pages` (default 50).

```python
robot = await maxun.search(
    "Pricing pages", "project management software pricing",
    mode="scrape",
    limit=5,
    formats=["json"],
    json_options={"prompt": "Product name and the price of each plan"},
    page_options={"max_pdf_pages": 10},
)

result = await robot.run()
for page in result.search_data["Search Results"]["results"]:
    print(page["metadata"]["url"], page.get("json"))
```

`json` is not available in discover mode, and the SDK rejects it there. `json_options` is set when the robot is created, or for a single run with `run()`. See [JSON Format](/robot/json-extraction) and [PDF Parsing](/robot/pdf-parsing).

## Time range

```python
robot = await maxun.search("Today's AI news", "artificial intelligence", time_range="day")
```

Use `"day"`, `"week"`, `"month"` or `"year"`. Leave it out to search any time.

## Examples

### Research a topic

```python
robot = await maxun.search(
    "LLM agents research",
    "LLM agent benchmarks",
    mode="scrape",
    limit=5,
    formats=["summary"],
)

result = await robot.run()
for page in result.search_data["Search Results"]["results"]:
    print(page["metadata"]["url"], "→", page.get("summary"))
```

`summary` uses an LLM. On self-hosted Maxun, also pass `llm_provider`, `llm_api_key` and optionally `llm_model` and `llm_base_url`. On Maxun Cloud, leave them out.

### Daily news digest

```python
robot = await maxun.search("Competitor news", "Acme Corp announcement", time_range="day")
await robot.schedule(run_every=1, run_every_unit="DAYS", at_time_start="08:00", timezone="Asia/Kolkata")
await robot.add_webhook("https://your-app.com/hooks/news")
```

Every morning Maxun runs the search and sends the results to your webhook.

### Several queries

```python
queries = ["AI automation tools", "workflow automation software", "RPA platforms"]

for query in queries:
    robot = await maxun.search(f"Market: {query}", query, time_range="month")
    result = await robot.run()
    save_to_database(query, result.search_data["Search Results"]["results"])
```

## Managing search robots

```python
robots = await maxun.search.list()
await robot.set_list_limit(25)     # change the number of results
await robot.delete()
```

:::note
Search robots are not deduplicated by name: every `maxun.search(...)` call creates a new robot. Reuse a robot with `await maxun.robots.find(name)` instead of creating it again.
:::

See [Robot Management](./sdk-robot) to run, schedule and manage robots.