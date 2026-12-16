---
id: batch-scrape
title: "Batch Scrape: Scrape Up to 1000 URLs in One Run"
description: "Scrape a list of up to 1000 URLs in one run on Maxun Cloud and get every page as Markdown, HTML, text, links, summaries, AI-extracted JSON or screenshots, PDFs included. Pay only for pages that load."
sidebar_label: Batch Scrape
sidebar_position: 1.5
---
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Batch Scrape

:::info Maxun Cloud only
Batch Scrape is available on [Maxun Cloud](https://app.maxun.dev) only.
:::

Batch Scrape takes a list of URLs you already have and scrapes every one of them in a single run. Each page comes back in the formats you pick (Markdown, HTML, text, links, an AI summary, [structured JSON](#json-format) or screenshots), just like a [Scrape](/robot/scrape) robot, but for up to 1000 pages at once and several pages in parallel.

Use it when you know exactly which pages you want, for example a list of product pages, articles or profiles. If you want Maxun to discover the pages for you, use [Crawl](/robot/crawl) instead.

## How It Works

1. **Paste your URLs**: up to 1000, one per line.
2. **Pick output formats**: what to capture from every page.
3. **Set the concurrency**: how many pages are scraped at the same time.
4. **Run the robot**: pages are scraped in parallel, and results appear as each page finishes.

Duplicate URLs are removed, and every URL is checked before the run starts. Entries that are not absolute `http` or `https` URLs, or that point to private or internal addresses, are not scraped.

## Creating a Batch Robot

1. In the dashboard, click **Create Robot** and open the **Batch** tab (next to **Scrape**).
2. Paste your URLs into the box, one per line, up to 1000. Commas and spaces also separate URLs. The box shows how many URLs it found, how many duplicates it skipped, and flags any entry that isn't a valid URL.
3. Choose the **output formats**. If you pick **JSON (AI extraction)**, describe what to extract with a prompt, a JSON Schema or both.
4. Optionally give the robot a name. If you leave it blank, it is named after the first page's address.
5. Under **Options**, set the **Concurrency** (pages scraped at the same time) and turn on **Respect robots.txt** if you want it.
6. Under **Page Configuration**, set any [page options](#page-options).
7. Click **Create robot**, then run the robot from the **Robots** page.

To change a batch robot later, open its **Edit** page. You can change its URLs, output formats and JSON options, concurrency, **Respect robots.txt** and page options (PDF parsing included) there.

### Output Formats

The formats are the same as for [Scrape](/robot/scrape#output-formats):

| Format | What you get for each page |
|---|---|
| `markdown` | The page as clean Markdown, ready for an LLM (default) |
| `html` | The page's HTML, cleaned |
| `rawHtml` | The page's full HTML without any cleaning |
| `text` | The page's visible text |
| `links` | Every link on the page |
| `summary` | An AI-written summary of the page |
| `json` | Structured data extracted by AI, shaped by `jsonOptions` (see [JSON format](#json-format)) |
| `screenshot-visible` | A screenshot of the visible part of the page |
| `screenshot-fullpage` | A screenshot of the whole page |

### Page Options

Page options control how every page in the batch is loaded and cleaned. They are the same as for [Scrape](/robot/scrape#page-options), including `mobile`: `onlyMainContent`, `waitFor`, `waitForSelector`, `timeout`, `includeTags`, `excludeTags`, `headers`, `cookies`, `mobile` and `blockAds`, plus the [PDF options](#pdfs) `parsePdf` and `maxPdfPages`.

In the dashboard, set them in the **Page Configuration** section when you create or edit a batch robot. In the [API](/api/cloud-api#batch-scrape) and the Node SDK they are sent as `scrapeOptions` (`scrape_options` in the Python SDK).

### JSON Format

Add `json` to the formats and every page in the batch gets its own `json` object, extracted by an AI model from the page's Markdown. Say what you want in `jsonOptions` with a `prompt`, a JSON Schema `schema`, or both, exactly as for a [Scrape](/robot/json-extraction#jsonoptions) robot. `{ "type": "json", "prompt": …, "schema": … }` in `formats` is accepted instead of `"json"` plus `jsonOptions`.

```json
{
  "urls": ["https://example.com/p/1", "https://example.com/p/2"],
  "formats": ["markdown", "json"],
  "jsonOptions": {
    "prompt": "Product name and price",
    "schema": { "type": "object", "properties": { "name": { "type": "string" }, "price": { "type": "number" } } }
  }
}
```

If you ask for `json` without `markdown`, the Markdown is read but not returned. When the model can't return valid JSON for a page, that page still has its other formats, its `json` is `null`, it gets a `warning`, the run gets a `json_extraction_failed` [notice](/runs#notices-and-truncation), and the extra JSON credits are not charged. See [JSON Format](/robot/json-extraction) for the prompt and schema rules.

### PDFs

PDF links in the list are downloaded and parsed into the formats you asked for, as for a [Scrape](/robot/pdf-parsing) robot. Parsing is **on by default** for batch scrapes. A URL is treated as a PDF when it ends in `.pdf`, when the server answers with `Content-Type: application/pdf`, or when opening it starts a PDF download.

| Option | Default | Description |
|---|---|---|
| `parsePdf` | `true` | `false` skips PDF URLs as before (`NOT_A_PAGE`, not charged) |
| `maxPdfPages` | `50` | Pages parsed per PDF, 1 to 500. Longer PDFs are cut off with a `warning` and a `pdf_truncated` notice |

Set them in **Page Configuration** in the dashboard, or in `scrapeOptions` in the API (`parse_pdf` / `max_pdf_pages` in the Python SDK). A parsed PDF's `metadata` has `contentType: "application/pdf"`, `numPages` (pages parsed and billed), `totalPages` (only when it was cut off), `pdfOcr` (read with OCR because it had no text layer) and `author`. `rawHtml` and screenshots aren't available for PDFs, and the page gets a `warning` saying so. In the run's **Batch Summary**, PDF rows show a **PDF** badge with the page count.

### Concurrency

Concurrency is the number of pages scraped at the same time, from 1 to 10. The default is 3. A higher value finishes the batch sooner.

Concurrency is capped by your plan. The dashboard's **Concurrency** field only offers values up to your plan's limit, and if the API asks for more, the run uses your plan's limit:

| Plan | Max concurrency |
|---|---|
| None | 1 |
| Trial | 2 |
| Pay as you go | 3 |
| Starter | 3 |
| Growth | 5 |
| Pro | 8 |
| Elite | 10 |

### Respect robots.txt

With `respectRobots: true`, Maxun reads each site's `robots.txt` before scraping and skips the URLs it disallows, including pages that redirect to a disallowed URL. Skipped pages are listed as robots-blocked in the run's errors and are not charged.

It is off by default for batch scrapes, because you chose the URLs yourself. Turn on **Respect robots.txt** under **Options** in the dashboard, or send `respectRobots: true` in the [API](/api/cloud-api#batch-scrape) (`respect_robots=True` in the Python SDK).

## Run Results

In the dashboard, a batch run's page has a **Batch Summary** table with one row per URL from your list: its outcome, HTTP status code, error code and the credits it used, with counts of each outcome above the table. Click a scraped row to open that page's content (every format, including raw HTML and screenshots) in the page viewer below.

| Outcome | Meaning | Charged |
|---|---|---|
| **Scraped** | The page loaded | Yes |
| **HTTP error** | The page loaded but answered with status `400` or above | No |
| **Blocked by site** | The page showed a bot wall or CAPTCHA instead of its content | No |
| **Failed** | The page could not be loaded | No |
| **Timed out** | The page ran out of time | No |
| **Skipped** | Not a valid web page URL, or a link to a file (PDFs too when `parsePdf` is `false`) | No |
| **Disallowed by robots.txt** | Skipped because of [Respect robots.txt](#respect-robotstxt) | No |

Through the API and SDKs, the scraped pages are returned in the order they finished.

Each page has the formats you asked for plus a `metadata` object:

| Field | Description |
|---|---|
| `url` | The final URL, after redirects |
| `sourceURL` | The URL from your list |
| `finalUrl` | Same as `url` |
| `scrapeId` | A unique id for this page's scrape |
| `title`, `description`, `language`, `favicon` | Read from the page |
| Every `<meta>` tag | Keyed by its `name` or `property` exactly as on the page, for example `og:title`, `og:image`, `twitter:card`, `viewport`, `generator` |
| `ogTitle`, `ogDescription`, `ogUrl`, `ogImage`, `ogSiteName`, `ogLocale`, … | The page's Open Graph tags under camelCase names, when the page has them |
| `statusCode` | The HTTP status of the page, or `null` if unknown |
| `contentType` | The `Content-Type` of the page's response, or `null` if unknown (`application/pdf` for a parsed PDF) |
| `numPages`, `totalPages`, `pdfOcr`, `author` | PDFs only: pages parsed, pages in the document (only when cut off by `maxPdfPages`), read with OCR, and the document's author |
| `proxyUsed` | `basic`, or `stealth` when the page was loaded with the stealth browser |
| `cacheState` | Always `miss`: every page is fetched live, so there is no `cachedAt` |
| `creditsUsed` | Credits charged for this page: 1, 1 per parsed PDF page, plus 4 with a `json` result (`0` for pages that aren't charged) |
| `blocked` | `true` when the page showed a bot wall or CAPTCHA instead of its content |
| `index` | The URL's position in your list, starting at 0 |
| `scrapedAt` | When the page was scraped |
| `wordCount` | Number of words in the page's text |

Next to the formats, a page can have `json` (with the [JSON format](#json-format); `null` when extraction failed) and a `warning` when something was degraded (JSON extraction failed, a PDF was cut off, or formats a PDF can't have).

A page that answers with an HTTP error (status `400` or above) still keeps its content and is reported with an `http_error` [notice](/runs#notices-and-truncation).

On the run page, **Download This Page** saves the open page as one JSON file, and **Download All Pages** saves every scraped page as one JSON array. Each page is a single object with its content and its `metadata` together, the same shape the API returns.

URLs that could not be scraped are listed separately as **errors**, each with its `url`, an `error` message and an `errorCode`:

| `errorCode` | Meaning |
|---|---|
| `ERR_NAME_NOT_RESOLVED`, `ERR_CONNECTION_REFUSED`, `ERR_NAVIGATION_TIMEOUT`, ... | The browser could not load the page |
| `PAGE_TIMEOUT` | The page ran out of time (`timedOut: true`) |
| `ROBOTS_DISALLOWED` | Disallowed by `robots.txt` (`robotsBlocked: true`) |
| `INVALID_URL` | Not an absolute `http` or `https` URL (`skipped: true`) |
| `NOT_A_PAGE` | Links to a file rather than a web page (`skipped: true`), or a PDF with `parsePdf: false` |
| `PDF_TOO_LARGE` | The PDF is larger than the download limit |
| `PDF_DOWNLOAD_FAILED` | The PDF could not be downloaded (`statusCode` has the HTTP status when there was one) |
| `URL_NOT_ALLOWED` | The PDF's URL, or a redirect, points to a private or internal address |
| `NOT_A_PDF` | The URL looked like a PDF but the file isn't one |
| `PDF_ENCRYPTED` | The PDF is password protected |
| `PDF_PARSE_FAILED` | The PDF could not be read |

Through the API, read pages with [`GET /batch/scrape/{id}`](/api/cloud-api#get-a-batch-scrape) and errors with [`GET /batch/scrape/{id}/errors`](/api/cloud-api#get-batch-scrape-errors). A batch robot's runs read with [`GET /runs/{runId}`](/api/cloud-api#get-a-run) also include `batchScrapeData` with `data`, `errors` and `robotsBlocked`.

Results are kept for your plan's data retention period. The API reports the date as `expiresAt`.

## Billing

You are charged for **each page that loaded successfully**:

| Page | Credits |
|---|---|
| Web page | 1 |
| PDF | 1 per parsed page (`numPages`) |
| With a `json` result | 4 more (per page or PDF, not per PDF page) |

For example, a batch with one web page and a 10-page PDF costs 11 credits, or 19 with `json` on both. Stealth mode multiplies these as usual. Each page's `metadata.creditsUsed` says what it cost, and the job's `creditsUsed` is the total. These pages are free:

- URLs that failed to load or timed out, and PDFs that could not be downloaded or read
- URLs that were skipped: invalid URLs, file links and pages blocked by `robots.txt`
- Pages that answered with an HTTP error (status `400` or above, so `4xx` and `5xx`)
- Pages that showed a bot wall or CAPTCHA instead of their content (`metadata.blocked`)

A `json` result of `null` adds nothing. Pages are charged one at a time as they finish, never in part. If your credits run out during a run, the run stops before the next page and keeps the pages it already scraped. Cancelling a run also keeps the pages already scraped, and those pages stay charged.

## Limits

- Up to **1000 URLs** per batch, after duplicates are removed.
- A batch run can take at most **6 hours**. Before the run starts, Maxun checks that the batch can finish within 6 hours at the concurrency your plan allows, assuming every page uses its full time budget. A longer batch is rejected with a message that gives the most URLs that fit (`maxUrls` in the API). Send fewer URLs, shorten `timeout` or `waitFor`, or split the list into several batches.
- Each page has a time budget of about one minute, more when you raise `timeout` or `waitFor` or ask for `json`; `.pdf` URLs are budgeted extra time for downloading and parsing. A page that runs out of time is reported with `PAGE_TIMEOUT` and is not charged.

## When to Use Batch Scrape

- You already have the list of pages you want
- The pages are on different websites, or don't link to each other
- You want the same formats from every page

If you want Maxun to find the pages by following links or a sitemap, use [Crawl](/robot/crawl). For a single page, use [Scrape](/robot/scrape). For logins, clicks or structured fields, use [Extract](/category/extract).

## Using with the API

`POST /api/v1/batch/scrape` starts a batch and answers at once with a job ID. Poll the job for results, or pass a `webhook` to get each page as it finishes. See [Batch Scrape](/api/cloud-api#batch-scrape) in the Cloud API reference and [Batch scrape webhooks](/api/webhooks#batch-scrape-webhooks).

Each API call creates one batch scrape robot holding all of its URLs, and the job is its first run. Like any other robot, it shows up in your dashboard, counts toward your robots, and can be run again or scheduled.

```bash
curl -X POST https://app.maxun.dev/api/v1/batch/scrape \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "urls": ["https://example.com/a", "https://example.com/b"], "formats": ["markdown"] }'
```

## Using with SDK

Batch Scrape is available through the <a href="/sdks">Maxun SDK</a>. See [Node.js](/sdk/node-sdk/sdk-batch-scrape) and [Python](/sdk/python-sdk/sdk-batch-scrape).

<Tabs>
  <TabItem value="node" label="Node.js">

```javascript
import { Maxun } from 'maxun-sdk';

const maxun = new Maxun();

const job = await maxun.batchScrape(
  ['https://example.com/a', 'https://example.com/b'],
  { formats: ['markdown'] },
);

for (const page of job.data) {
  console.log(page.metadata.url, page.markdown?.slice(0, 200));
}
```

  </TabItem>
  <TabItem value="python" label="Python">

```python
from maxun import Maxun

async with Maxun() as maxun:
    job = await maxun.batch_scrape(
        ["https://example.com/a", "https://example.com/b"],
        formats=["markdown"],
    )
    for page in job["data"]:
        print(page["metadata"]["url"], page.get("markdown", "")[:200])
```

  </TabItem>
</Tabs>
