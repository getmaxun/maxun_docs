---
id: pdf-parsing
title: "PDF Parsing: Scrape PDFs to Markdown, Text & JSON"
description: "Scrape, crawl and search robots detect PDFs automatically and turn them into Markdown, HTML, text, links, summaries or JSON. Options, limits, credits and errors."
sidebar_label: PDF Parsing
sidebar_position: 4
---
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# PDF Parsing

:::info Maxun Cloud only
PDF parsing in scrape, crawl, search and batch scrape robots is available on Maxun Cloud only. The Node and Python SDKs throw `CloudOnlyError` before sending anything when you set `parsePdf` or `maxPdfPages` against self-hosted Maxun.
:::

When a page a robot scrapes turns out to be a PDF, Maxun downloads it and converts it into the formats you asked for, as if it were a web page. A [scrape](/robot/scrape) of a PDF link returns the document's Markdown, a [crawl](/robot/crawl) can include the reports and whitepapers it finds, a [search](/robot/search/search-configuration) in `scrape` mode no longer skips PDF results, and a [batch scrape](/robot/batch-scrape#pdfs) parses the PDF links in its list.

To parse a PDF you already have as a file, use a [document robot](/robot/document) instead.

## Automatic Detection

There's nothing to configure for a URL to be treated as a PDF. Maxun parses it when:

- the URL ends in `.pdf`, or
- the server answers with `Content-Type: application/pdf`, or
- opening the URL starts a download in the browser (links like `/download?id=123` or `arxiv.org/pdf/…`).

The file must really be a PDF: it has to start with the `%PDF-` signature. A `.pdf` link that serves an HTML page returns a `NOT_A_PDF` error. Other file types (images, ZIP files, Office documents) are still skipped.

## On by Default, Except for Crawl

| Robot | Default | With parsing off |
|---|---|---|
| Scrape | On | Scraping a PDF fails, as before |
| Search (`scrape` mode) | On | PDF results are skipped |
| Batch scrape | On | PDF URLs are skipped with `NOT_A_PAGE` |
| Crawl | **Off**. Turn on with `parsePdf: true` | PDF links are not followed |

Crawls are off by default so that existing crawl robots don't start finding, and paying for, PDF pages without you choosing to. Turn it on when a crawl should collect documents too.

## Options

PDF options are [page options](/robot/scrape#page-options): `scrapeOptions` in the API, `crawlConfig.scrapeOptions` and `searchConfig.scrapeOptions` for crawl and search, `pageOptions` / `page_options` in the SDKs. In the dashboard, they are in the robot's **Configuration** section.

| Option | Dashboard | Description | Limits |
|---|---|---|---|
| `parsePdf` | Parse PDFs | Parse PDFs found while scraping. Default `true`, `false` for crawl | |
| `maxPdfPages` | Max PDF pages | Parse at most this many pages of each PDF | 1 to 500, default 50 |

Pages after `maxPdfPages` are left out and not charged. The result has `totalPages` (the length of the document) next to `numPages` (the pages parsed) and a `warning`, and the run gets a `pdf_truncated` [notice](/runs#notices-and-truncation).

`headers` and `cookies` from the page options are sent with the PDF download. Headers are only sent to the original host, not after a redirect to another one, and cookies only to the hosts they match.

## Formats

| Format | For a PDF |
|---|---|
| `markdown` | The document as Markdown, with headings and tables |
| `html` | The document as HTML |
| `text` | The document's plain text |
| `links` | Links in the document |
| `summary` | An AI-written summary |
| `json` | Structured data, see [JSON Format](/robot/json-extraction) |
| `rawHtml`, `screenshot-visible`, `screenshot-fullpage` | Not available. Left out, with a `warning` on the page |

Page options that only make sense in a browser (`waitFor`, `waitForSelector`, `includeTags`, `excludeTags`, `blockAds`, `mobile`) don't apply to PDFs.

### Scanned PDFs

PDFs without a text layer (scans, photos of pages) are read with OCR. OCR is limited to the first **20 pages** of each PDF, even when `maxPdfPages` is higher; the result then has `totalPages`, a `warning` and a `pdf_truncated` notice. `metadata.pdfOcr` is `true` when OCR was used.

## Output

A parsed PDF looks like any other page, with extra fields in `metadata`:

```json
{
  "markdown": "# Annual Report 2025\n\n## Highlights\n…",
  "metadata": {
    "url": "https://example.com/reports/annual-2025.pdf",
    "sourceURL": "https://example.com/reports/annual-2025.pdf",
    "statusCode": 200,
    "contentType": "application/pdf",
    "title": "Annual Report 2025",
    "numPages": 50,
    "totalPages": 112,
    "creditsUsed": 50
  }
}
```

| Field | Description |
|---|---|
| `contentType` | `application/pdf` |
| `numPages` | Pages parsed, and charged |
| `totalPages` | Pages in the document. Only present when it is more than `numPages` |
| `title` | The PDF's title, or its file name |
| `pdfOcr` | `true` when the PDF had no text layer and was read with OCR |
| `creditsUsed` | Credits charged for this page or document |

For a scrape robot these fields are in the run's `data.metadata`. For crawl and search they are in each page's `metadata`. A PDF counts as one page toward a crawl's or search's `limit`. A crawl doesn't follow links found inside PDFs.

## Credits

| What | Credits |
|---|---|
| PDF | **1 per parsed PDF page** (`numPages`, at least 1), instead of the usual 1 per web page |
| `json` on a PDF | +4 per document, not per PDF page |
| PDF that failed or was skipped | 0 |

This is the same rate as [document robots](/robot/document). Lower `maxPdfPages` to cap what a long document can cost. Scanned pages read with OCR cost the same as other pages.

The page count is only known after the download, so a run checks that you have credits for 1 page before it starts. If your balance doesn't cover a parsed PDF, that PDF is left out and the run stops for lack of credits, as with any page.

## Limits

| Limit | Value |
|---|---|
| PDF size | 20 MB |
| Download timeout | Your `timeout` page option (default 30 seconds), at most 60 seconds |
| Pages per PDF | `maxPdfPages`, 1 to 500, default 50 |
| OCR pages per PDF | 20 |
| Redirects | 3 |
| Addresses | Public `http(s)` addresses only |

## Errors

In a crawl, a PDF that can't be parsed becomes a page with `error` and `errorCode`, a [notice](/runs#notices-and-truncation) is added, and the run still succeeds. In a search, it is replaced by another result when there is one to spare. In a scrape robot, there is nothing to return, so the run **fails** with the error `PDF could not be read: <detail>`, and its notices keep the `errorCode`. Nothing is charged for a PDF that couldn't be read.

| `errorCode` | Meaning |
|---|---|
| `PDF_DOWNLOAD_FAILED` | The download failed: an HTTP error, a network error or a timeout |
| `PDF_TOO_LARGE` | The file is larger than 20 MB |
| `NOT_A_PDF` | The URL looked like a PDF but served something else, such as an HTML page |
| `PDF_ENCRYPTED` | The PDF is password-protected |
| `PDF_PARSE_FAILED` | The file is damaged or couldn't be read |
| `URL_NOT_ALLOWED` | The URL, or a redirect, points to a private or local address |
| `NOT_A_PAGE` | Skipped: parsing is off, or the link is another kind of file |

### PDFs behind bot protection or a login

PDFs are downloaded directly by Maxun's servers, not through the robot's browser, so they don't get the browser's [stealth](/stealth), proxies or the cookies a site sets while you browse. A PDF behind bot protection, a CAPTCHA or a login usually fails with `PDF_DOWNLOAD_FAILED`. If the site accepts a cookie or header you already have, pass it in the `cookies` or `headers` page option.

## Examples

<Tabs groupId="lang" queryString>
  <TabItem value="curl" label="cURL">

```bash
# Scrape a PDF: parsing is on by default
curl -X POST https://app.maxun.dev/api/v1/robots/scrape \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://example.com/reports/annual-2025.pdf",
    "formats": ["markdown"],
    "scrapeOptions": { "maxPdfPages": 20 }
  }'

# Crawl that also collects PDFs
curl -X POST https://app.maxun.dev/api/v1/robots/crawl \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://example.com/investors",
    "crawlConfig": {
      "limit": 50,
      "outputFormats": ["markdown"],
      "scrapeOptions": { "parsePdf": true, "maxPdfPages": 10 }
    }
  }'
```

  </TabItem>
  <TabItem value="node" label="Node.js">

```javascript
import { Maxun } from 'maxun-sdk';

const maxun = new Maxun();

const robot = await maxun.crawl('Investor documents', 'https://example.com/investors', {
  limit: 50,
  formats: ['markdown'],
  pageOptions: { parsePdf: true, maxPdfPages: 10 },
});

const result = await robot.run();
for (const page of result.crawlData) {
  if (page.metadata?.contentType === 'application/pdf') {
    console.log(page.metadata.url, page.metadata.numPages, 'pages');
  }
}
```

  </TabItem>
  <TabItem value="python" label="Python">

```python
from maxun import Maxun

async with Maxun() as maxun:
    robot = await maxun.scrape(
        "Annual report", "https://example.com/reports/annual-2025.pdf",
        formats=["markdown", "summary"],
        page_options={"max_pdf_pages": 20},
    )
    result = await robot.run()
    print(result.summary)
```

  </TabItem>
</Tabs>
