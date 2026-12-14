---
id: sdk-batch-scrape
title: "Python Batch Scraping: Scrape Up to 1000 URLs"
description: "Scrape a list of up to 1000 URLs in one job from Python with the Maxun SDK. Start, poll, read errors, cancel and get every page by webhook."
sidebar_label: "Batch Scrape"
sidebar_position: 4.5
---

# Batch Scrape

:::info Maxun Cloud only
Batch Scrape is available on Maxun Cloud only.
:::

A batch scrape takes a list of URLs you already have and scrapes every one of them in a single job, several pages at a time. Each page comes back in the formats you ask for, like a [scrape robot](./sdk-scrape). See [Batch Scrape](/robot/batch-scrape) for billing and limits.

```python
from maxun import Maxun

async with Maxun() as maxun:
    job = await maxun.batch_scrape(
        ["https://example.com/products/1", "https://example.com/products/2"],
        formats=["markdown"],
    )
    for page in job["data"]:
        print(page["metadata"]["url"], page.get("markdown", "")[:200])
```

`batch_scrape()` starts the job, waits for it to finish and returns every scraped page. To do something while the job runs, start it with `start_batch_scrape()` and poll it yourself (see below).

## Options

| Option | Default | Description |
|---|---|---|
| `formats` | `["markdown"]` | What to capture from each page: `markdown`, `html`, `rawHtml`, `text`, `links`, `summary`, `screenshot-visible`, `screenshot-fullpage` |
| `scrape_options` | none | How each page is loaded and cleaned. Same keys as [scrape page options](./sdk-scrape#page-options), including `mobile`. Sent as `scrapeOptions` |
| `concurrency` | `3` | Pages scraped at the same time, 1 to 10. Capped by your [plan](/robot/batch-scrape#concurrency) |
| `respect_robots` | `False` | Skip URLs disallowed by each site's `robots.txt` |
| `ignore_invalid_urls` | `True` | Drop invalid URLs and start with the rest. With `False`, any invalid URL rejects the job |
| `name` | from the first URL | A name for the job, up to 200 characters |
| `webhook` | none | A URL, or `{"url", "headers", "metadata", "events", "secret"}`. See [Batch scrape webhooks](/api/webhooks#batch-scrape-webhooks) |

A batch holds at most 1000 URLs, after duplicates are removed, and must be able to finish within 6 hours at your plan's concurrency. A batch that can't is rejected; the error says how many URLs fit.

## Start and poll

`start_batch_scrape()` answers at once with the job ID. `get_batch_scrape_status()` returns its progress and a page of results.

```python
import asyncio

job = await maxun.start_batch_scrape(
    urls,
    formats=["markdown", "links"],
    scrape_options={"onlyMainContent": True, "blockAds": True},
    concurrency=5,
)
job_id = job["id"]

while True:
    await asyncio.sleep(5)
    status = await maxun.get_batch_scrape_status(job_id)
    print(f"{status['completed']}/{status['total']} done, {status['creditsUsed']} credits")
    if status["status"] != "scraping":
        break
```

`status["status"]` is `scraping`, `completed`, `failed` or `cancelled`. Each call returns up to 100 results in the order pages finished. Pass `skip` and `limit` (1 to 1000) to read further:

```python
pages = []
skip = 0
while True:
    page = await maxun.get_batch_scrape_status(job_id, skip=skip, limit=500)
    pages.extend(page["data"])
    if not page.get("next"):
        break
    skip += len(page["data"])
```

Each result has the formats you asked for and a `metadata` dict with `url`, `finalUrl`, `title`, `description`, `language`, `statusCode`, `index` (the URL's position in your list), `scrapedAt` and `blocked` when a bot wall was shown. See [Get a batch scrape](/api/cloud-api#get-a-batch-scrape) for every field.

## Errors

URLs that could not be scraped are not in `data`. Read them with `get_batch_scrape_errors()`:

```python
result = await maxun.get_batch_scrape_errors(job_id)

for error in result["errors"]:
    print(error["url"], error["errorCode"], error["error"])
print("Blocked by robots.txt:", result["robotsBlocked"])
```

`errorCode` is a browser network code such as `ERR_NAME_NOT_RESOLVED`, or `PAGE_TIMEOUT`, `INVALID_URL` or `NOT_A_PAGE`. Failed, skipped and robots-blocked URLs are not charged.

## Cancel

```python
await maxun.cancel_batch_scrape(job_id)
```

Pages already scraped stay available and stay charged. Cancelling a job that has already finished raises an error.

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

Deliveries are signed with `secret` (or your API key if you leave it out). See [Batch scrape webhooks](/api/webhooks#batch-scrape-webhooks) for the events, the payload and how to verify the signature.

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
    scrape_options={"onlyMainContent": True, "excludeTags": ["nav", "footer"]},
)

articles = {page["metadata"]["url"]: page["markdown"] for page in job["data"]}
```

### Summaries of competitor pages

```python
job = await maxun.batch_scrape(competitor_urls, formats=["summary"], respect_robots=True)

for page in job["data"]:
    print(page["metadata"]["title"], "→", page["summary"])
```
