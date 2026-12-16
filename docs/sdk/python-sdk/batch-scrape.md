---
id: sdk-batch-scrape
title: "Python Batch Scraping: Scrape Up to 1000 URLs"
description: "Scrape a list of up to 1000 URLs in one job from Python with the Maxun SDK. Start, poll, read errors, cancel and get every page by webhook."
sidebar_label: "Batch Scrape"
sidebar_position: 4.5
---

# Batch Scrape

:::info Maxun Cloud only
Batch Scrape is available on Maxun Cloud only. Against a self-hosted server, every batch scrape method raises `CloudOnlyError` before sending anything.
:::

A batch scrape takes a list of URLs you already have and scrapes every one of them in a single job, several pages at a time. Each page comes back in the formats you ask for, like a [scrape robot](./sdk-scrape). See [Batch Scrape](/robot/batch-scrape) for billing and limits.

```python
from maxun import Maxun

async with Maxun() as maxun:
    job = await maxun.batch_scrape(
        ["https://example.com/products/1", "https://example.com/products/2"],
        formats=["markdown"],
    )
    for doc in job["data"]:
        print(doc["metadata"]["url"], (doc.get("markdown") or "")[:200])
```

`batch_scrape()` starts the job, waits until it is `completed`, `failed` or `cancelled`, and returns a dict with every scraped page in `data`, plus `status`, `total`, `completed`, `creditsUsed`, `robotId` and `invalidURLs`. `poll_interval` (default `2`) and `timeout` set how it waits, **in seconds**. When `timeout` passes first, it raises `MaxunError` and the job keeps running.

```python
job = await maxun.batch_scrape(urls, formats=["markdown"], poll_interval=5, timeout=600)
```

`MaxunSync` has the same methods without `await`:

```python
from maxun import MaxunSync

with MaxunSync() as maxun:
    job = maxun.batch_scrape(urls, formats=["markdown"])
```

The same methods are also on `maxun.batch`, and on `BatchScrape(Config(api_key=...))` if you only need batch scraping.

## Options

All options are keyword arguments after the URL list.

| Option | Default | Description |
|---|---|---|
| `formats` | `["markdown"]` | What to capture from each page: `markdown`, `html`, `rawHtml`, `text`, `links`, `summary`, `json`, `screenshot-visible`, `screenshot-fullpage` |
| `json_options` | none | With `"json"` (and only then): `{"prompt": ..., "schema": ...}` saying what to extract from every page; `schema` may be a JSON Schema dict or a pydantic model class. See [JSON Format](/robot/json-extraction) |
| `scrape_options` | none | How each page is loaded and cleaned: a `ScrapePageOptions` or a dict. Same keys as [scrape page options](./sdk-scrape#page-options), including `mobile`, plus `parse_pdf` (default `True`) and `max_pdf_pages` (1-500, default `50`) for [PDFs](/robot/batch-scrape#pdfs) |
| `concurrency` | `3` | Pages scraped at the same time, 1 to 10. Capped by your [plan](/robot/batch-scrape#concurrency). `max_concurrency` is an alias |
| `respect_robots` | `False` | Skip URLs disallowed by each site's `robots.txt`. They are listed in `robotsBlocked` |
| `ignore_invalid_urls` | `True` | Drop invalid URLs, start with the rest and list the dropped ones in `invalidURLs`. With `False`, any invalid URL rejects the job |
| `name` | from the first URL | A name for the job, up to 200 characters |
| `webhook` | none | A URL, a `BatchScrapeWebhook`, or a dict with `url`, `headers`, `metadata`, `events` and `secret`. See [Batch scrape webhooks](/api/webhooks#batch-scrape-webhooks) |

A batch holds at most 1000 URLs, after duplicates are removed, and must be able to finish within 6 hours at your plan's concurrency. A batch that can't is rejected; the error says how many URLs fit. The SDK checks the request before sending it, so a mistake such as too many URLs, a `concurrency` outside 1 to 10 or a webhook secret shorter than 16 characters raises without calling Maxun.


### JSON and PDFs

```python
job = await maxun.batch_scrape(
    ["https://example.com/p/1", "https://example.com/catalog.pdf"],
    formats=["json"],
    json_options={"prompt": "Product name and price"},
    scrape_options={"max_pdf_pages": 20},  # PDFs are parsed by default; parse_pdf=False skips them
)
for page in job["data"]:
    print(page["metadata"]["url"], page.get("json"), page["metadata"].get("numPages"), page["metadata"]["creditsUsed"])
```

`"json"` and `json_options` must come together; the SDK raises before sending otherwise. PDFs that can't be read are errors with a PDF `errorCode` such as `PDF_ENCRYPTED` or `PDF_TOO_LARGE`.

## Start and poll

`start_batch_scrape()` answers at once with a dict of `id`, `url` (the status URL), `robotId` and `invalidURLs`. `get_batch_scrape_status()` returns the job's progress and a page of results.

```python
import asyncio

started = await maxun.start_batch_scrape(
    urls,
    formats=["markdown", "links"],
    scrape_options={"only_main_content": True, "block_ads": True},
    concurrency=5,
)
job_id = started["id"]

while True:
    await asyncio.sleep(5)
    status = await maxun.get_batch_scrape_status(job_id)
    print(f"{status['completed']}/{status['total']} done, {status['creditsUsed']} credits")
    if status["status"] != "scraping":
        break
```

`status["status"]` is `scraping`, `completed`, `failed` or `cancelled`. Each call returns up to 100 results in the order pages finished, and `next` while there are more. Pass `skip` and `limit` (1 to 1000) to read further:

```python
page = await maxun.get_batch_scrape_status(job_id, skip=100, limit=500)
```

To get every page without paging yourself, use `get_all_batch_scrape_data(job_id)`, which follows `next` for you and returns the documents so far, or `wait_for_batch_scrape(job_id)`, which waits for the job to end first (it takes the same `poll_interval` and `timeout`, in seconds):

```python
started = await maxun.start_batch_scrape(urls, formats=["markdown"])
# ... do other work ...
job = await maxun.wait_for_batch_scrape(started["id"], poll_interval=5)
print(job["status"], len(job["data"]), "pages")
```

Each result has the formats you asked for (screenshots as `screenshot` and `screenshotFullPage` URLs) and a `metadata` dict with these fields: every `<meta>` tag of the page (`og:title`, `twitter:card`, …) and the `ogTitle`/`ogImage`/… aliases, `title`, `description`, `language`, `favicon`, `url` (final URL), `sourceURL` (the URL from your list), `finalUrl`, `scrapeId`, `statusCode`, `contentType`, `proxyUsed`, `cacheState`, `creditsUsed` (for that page), `index` (the URL's position in your list), `scrapedAt` and `blocked` when a bot wall was shown. Parsed PDFs add `numPages`, `totalPages` (only when cut off), `pdfOcr` and `author`. With `"json"`, each result has `json` (`None` when extraction failed), and `warning` is set when something was degraded. `creditsUsed` is 1 per web page or 1 per parsed PDF page, plus 4 with a `json` result. A finished job also has `completedAt` and `duration` (seconds). See [Get a batch scrape](/api/cloud-api#get-a-batch-scrape) for every field.

## Errors

URLs that could not be scraped are not in `data`. Read them with `get_batch_scrape_errors()`:

```python
failed = await maxun.get_batch_scrape_errors(job_id)

for error in failed["errors"]:
    print(error["url"], error["errorCode"], error["error"])
print("Blocked by robots.txt:", failed["robotsBlocked"])
```

`errorCode` is a browser network code such as `ERR_NAME_NOT_RESOLVED`, or `PAGE_TIMEOUT`, `INVALID_URL` or `NOT_A_PAGE`. Failed, skipped and robots-blocked URLs are not charged.

## Cancel

```python
await maxun.cancel_batch_scrape(job_id)
```

Pages already scraped stay available and stay charged. Cancelling a job that has already finished raises `ConflictError`.

## Webhooks

Pass `webhook` to get each page as soon as it is scraped, instead of polling:

```python
import os

await maxun.start_batch_scrape(
    urls,
    webhook={
        "url": "https://example.com/hooks/maxun",
        "events": ["page", "completed", "failed"],
        "metadata": {"batch": "products"},
        "secret": os.environ["MAXUN_WEBHOOK_SECRET"],
    },
)
```

Deliveries are signed with `secret` (or your API key if you leave it out). Check a delivery with `verify_webhook_signature(raw_body, signature_header, secret)`. Pass the raw request body as `bytes` or `str`, not the parsed JSON. It compares in constant time:

```python
import json, os
from fastapi import FastAPI, HTTPException, Request
from maxun import verify_webhook_signature

app = FastAPI()
SECRET = os.environ["MAXUN_WEBHOOK_SECRET"]

@app.post("/hooks/maxun")
async def maxun_hook(request: Request):
    body = await request.body()
    if not verify_webhook_signature(body, request.headers.get("X-Maxun-Signature"), SECRET):
        raise HTTPException(status_code=401)
    event = json.loads(body)
    if event["type"] == "batch_scrape.page" and event["success"]:
        print(event["data"][0]["metadata"]["url"])
    return {"ok": True}
```

See [Batch scrape webhooks](/api/webhooks#batch-scrape-webhooks) for the events and the payload.

## Batch scrape robots

A batch scrape robot created in the dashboard runs like any other robot. Its run result has `batch_scrape_data`, a dict with `data`, `errors` and `robotsBlocked`:

```python
robot = await maxun.robots.find("Product pages")
result = await robot.run()

for doc in (result.batch_scrape_data or {}).get("data", []):
    print(doc["metadata"]["url"])
```

## Examples

### Turn a list of articles into Markdown

```python
urls = [
    "https://example.com/blog/launch",
    "https://example.com/blog/pricing-update",
    "https://example.com/blog/roadmap",
]

job = await maxun.batch_scrape(
    urls,
    formats=["markdown"],
    scrape_options={"only_main_content": True, "exclude_tags": ["nav", "footer"]},
)

articles = {doc["metadata"]["url"]: doc.get("markdown") for doc in job["data"]}
```

### Summaries of competitor pages

```python
job = await maxun.batch_scrape(competitor_urls, formats=["summary"], respect_robots=True)

for doc in job["data"]:
    print(doc["metadata"].get("title"), "→", doc.get("summary"))
```
