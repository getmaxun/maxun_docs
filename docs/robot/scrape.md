---
id: scrape
title: Scrape Any Website to Markdown, HTML & Screenshots
description: "Convert any webpage into clean HTML, LLM-ready Markdown, text, links, AI summaries or screenshots. Ask questions about a page with Smart Queries."
sidebar_label: Scrape
sidebar_position: 1
---
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Scrape

Convert any webpage into clean HTML, LLM-ready Markdown, text, links, AI summaries, screenshots or structured JSON. Ask questions about a page with Smart Queries. PDF links are parsed too.

## How It Works

1. Enter the URL you want to scrape.  
2. Choose your output format  
3. Optionally add a **Smart Query** prompt (see below).
4. Run the robot.  

## Output Formats

| Format |  What you get |
|---|---|
| `markdown`  | The page as clean Markdown, ready for an LLM |
| `html`  | The page's HTML, cleaned |
| `rawHtml` | The page's full HTML without any cleaning |
| `text`  | The page's visible text |
| `links`  | Every link on the page |
| `summary` | An AI-written summary of the page |
| `screenshot-visible`  | A screenshot of the visible part of the page |
| `screenshot-fullpage`| A screenshot of the whole page |
| `json` | (Cloud only) Structured data shaped by a prompt or JSON Schema. See [JSON Format](#json-format) |

### Page Metadata

:::info Maxun Cloud only
Page metadata, the navigation retry and the `http_error` notice are available on Maxun Cloud only.
:::

A scrape result also includes the page's `metadata`: `statusCode`, `finalUrl` (after redirects), `title`, `description` and `language`. If the page answers with a `429` or `5xx` status, Maxun retries the navigation up to two times before keeping what it got; a final status of `400` or above is reported as an `http_error` notice on the run (see [Runs](/runs#notices-and-truncation)).


## Page Options


Control how the page is loaded and cleaned. In the dashboard, open the **Configuration** section when you create or edit a scrape robot. In the API, SDK and MCP they are sent as `scrapeOptions` (`pageOptions` / `page_options` in the SDKs). Leave an option out to keep the default behaviour.

| Option | Dashboard | Description | Limits |
|---|---|---|---|
| `onlyMainContent` | Only main content | Keep only the page's main content. Set `false` to keep headers, navs and footers | Default `true` |
| `waitFor` | Wait for (ms) | Extra milliseconds to wait after the page is ready | 0 to 60000 |
| `waitForSelector` | Wait for selector | CSS selector that must appear before the page is captured | Up to 500 characters |
| `timeout` | Timeout (ms) | Navigation timeout in milliseconds | 1000 to 120000, default 30000 |
| `includeTags` | Include selectors | CSS selectors; only these elements are kept for `html` and `markdown` | Up to 50, 500 characters each |
| `excludeTags` | Exclude selectors | CSS selectors removed before converting | Up to 50, 500 characters each |
| `headers` | Headers | Extra HTTP headers. `Host`, `Content-Length` and `Cookie` are not allowed (use `cookies`) | Up to 50, values up to 4096 characters |
| `cookies` | Cookies | `{ name, value, domain?, path? }` set before the page loads. `domain` defaults to the page's host | Up to 100 |
| `mobile` | Mobile | Load the page with a mobile viewport (390x844) and a mobile user agent | Scrape only |
| `blockAds` | Block ads | Block requests to common ad and tracker hosts | |
| `parsePdf` | Parse PDFs | (Cloud only) Parse the URL when it is a PDF. See [PDFs](#pdfs) | Default `true` |
| `maxPdfPages` | Max PDF pages | (Cloud only) Parse at most this many pages of a PDF | 1 to 500, default 50 |

[Crawl](/robot/crawl#page-options) and [Search](/robot/search/search-configuration#page-options) robots accept the same options for every page, except `mobile`. For crawls, `parsePdf` is off by default. Unknown keys and out-of-range values are rejected with a `400` by the API.

## JSON Format

:::info Maxun Cloud only
The `json` format is available on Maxun Cloud only.
:::

Add `json` to the formats and describe the data you want with a prompt, a JSON Schema or both, in `jsonOptions`. The run's `data.json` holds the result as an object:

```json
{
  "url": "https://example.com/pricing",
  "formats": ["json"],
  "jsonOptions": { "prompt": "Every plan with its name and monthly price" }
}
```

`json` costs 4 credits on top of the page (5 for a web page), only when a result is returned. See [JSON Format](/robot/json-extraction) for schemas, limits and examples.

## PDFs

:::info Maxun Cloud only
PDF parsing in scrape robots is available on Maxun Cloud only.
:::

When the URL is a PDF (a `.pdf` link, a `Content-Type: application/pdf` response or a link that starts a download), Maxun downloads it and returns it in your formats: `markdown`, `html`, `text`, `links`, `summary` and `json`. Screenshots and `rawHtml` aren't available for PDFs. `data.metadata` then has `contentType`, `numPages` and, for a cut-off document, `totalPages`.

A PDF costs 1 credit per parsed page, up to `maxPdfPages` (default 50). If the PDF can't be downloaded or read, the run fails with `PDF could not be read: …` and nothing is charged. Set `parsePdf: false` to turn it off. See [PDF Parsing](/robot/pdf-parsing) for limits and errors.

## When to Use Scrape
- Fast content extraction  
- Clean HTML or Markdown for an LLM  

If you need logins, interactions, pagination, or element-level data capture, use <a href="/category/extract">Extract</a> instead.


## Smart Queries

Smart Queries let you attach an optional **natural language prompt** to a scrape robot. After the page is scraped, an LLM analyzes the page content and returns an answer to your prompt - without any extra setup.

### How to Add a Smart Query

When creating a scrape robot, enter your instructions in the **Smart Queries** field:

1. Example: "Click the 'Login' button and extract the user profile data."  
2. Example: "Navigate to the pricing page and list all plan names and prices."  
3. Example: "Find the company's latest blog post title and publication date."

The result is returned in the run output as `promptResult`.

### Output

When a Smart Query is configured, the run result includes an additional `promptResult` field alongside the usual `markdown`, `html`, etc.:

```json
{
  "markdown": "...",
  "html": "...",
  "promptResult": "The pricing plans are: Starter ($9/mo), Growth ($29/mo), Pro ($99/mo)."
}
```

## Using with SDK

Scrape is available through the <a href="/sdks">Maxun SDK</a> for programmatic usage and integration into your applications.

<Tabs>
  <TabItem value="node" label="Node.js">

```javascript
import { Maxun } from 'maxun-sdk';

const maxun = new Maxun();

const robot = await maxun.scrape('Example page', 'https://example.com');
const result = await robot.run();

console.log(result.markdown);
```

  </TabItem>
  <TabItem value="python" label="Python">

```python
from maxun import Maxun

async with Maxun() as maxun:
    robot = await maxun.scrape("Example page", "https://example.com")
    result = await robot.run()
    print(result.markdown)
```

  </TabItem>
</Tabs>

## One-call Scrape API

:::info Maxun Cloud only
The one-call scrape endpoint is available on Maxun Cloud only.
:::

`POST /api/v1/scrape` scrapes a page and returns the data in the same response, with an optional cache (`maxAge`). See [Scrape a page in one call](/api/cloud-api#scrape-a-page-in-one-call).

## Using with CLI

Scrape is available through the <a href="/category/cli">Maxun CLI</a> for quick data gathering from the terminal.

```bash
maxun robots scrape https://example.com -f markdown
```
