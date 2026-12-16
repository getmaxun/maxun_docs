---
id: sdk-batch-scrape
title: "Node.js Batch Scraping: Scrape Up to 1000 URLs"
description: "Scrape a list of up to 1000 URLs in one job from Node.js with the Maxun SDK. Start, poll, read errors, cancel and get every page by webhook."
sidebar_label: "Batch Scrape"
sidebar_position: 4.5
---

# Batch Scrape

:::info Maxun Cloud only
Batch Scrape is available on Maxun Cloud only. Against a self-hosted server, every batch scrape method throws `CloudOnlyError` before sending anything.
:::

A batch scrape takes a list of URLs you already have and scrapes every one of them in a single job, several pages at a time. Each page comes back in the formats you ask for, like a [scrape robot](./sdk-scrape). See [Batch Scrape](/robot/batch-scrape) for billing and limits.

```javascript
import { Maxun } from 'maxun-sdk';

const maxun = new Maxun();

const job = await maxun.batchScrape(
  ['https://example.com/products/1', 'https://example.com/products/2'],
  { formats: ['markdown'] },
);

for (const page of job.data) {
  console.log(page.metadata.url, page.markdown?.slice(0, 200));
}
```

`batchScrape()` starts the job, waits until it is `completed`, `failed` or `cancelled`, and returns every scraped page with the job's `status`, `total`, `completed`, `creditsUsed` and `invalidURLs`. A third argument sets how it waits: `pollInterval` (milliseconds between checks, default `2000`) and `timeout` (stop waiting after this many milliseconds; the job keeps running). To do something while the job runs, start it with `startBatchScrape()` and read it yourself (see below).

```javascript
const job = await maxun.batchScrape(urls, { formats: ['markdown'] }, { pollInterval: 5000, timeout: 10 * 60 * 1000 });
```

## Options

| Option | Default | Description |
|---|---|---|
| `formats` | `['markdown']` | What to capture from each page: `markdown`, `html`, `rawHtml`, `text`, `links`, `summary`, `json`, `screenshot-visible`, `screenshot-fullpage` |
| `jsonOptions` | none | With `'json'` (and only then): `{ prompt?, schema? }` saying what to extract from every page; `schema` may be a JSON Schema object or a Zod schema. See [JSON Format](/robot/json-extraction) |
| `scrapeOptions` | none | How each page is loaded and cleaned. Same keys as [scrape page options](./sdk-scrape#page-options), including `mobile`, plus `parsePdf` (default `true`) and `maxPdfPages` (1-500, default `50`) for [PDFs](/robot/batch-scrape#pdfs) |
| `concurrency` | `3` | Pages scraped at the same time, 1 to 10. Capped by your [plan](/robot/batch-scrape#concurrency). `maxConcurrency` is an alias |
| `respectRobots` | `false` | Skip URLs disallowed by each site's `robots.txt` |
| `ignoreInvalidURLs` | `true` | Drop invalid URLs and start with the rest. With `false`, any invalid URL rejects the job |
| `name` | from the first URL | A name for the job, up to 200 characters |
| `webhook` | none | A URL, or `{ url, headers, metadata, events, secret }`. See [Batch scrape webhooks](/api/webhooks#batch-scrape-webhooks) |

A batch holds at most 1000 URLs, after duplicates are removed, and must be able to finish within 6 hours at your plan's concurrency. A batch that can't is rejected; the error says how many URLs fit. The SDK checks the options before sending, so a mistake such as an unknown key or a too-short webhook secret throws without calling Maxun.

### JSON and PDFs

```javascript
const job = await maxun.batchScrape(
  ['https://example.com/p/1', 'https://example.com/catalog.pdf'],
  {
    formats: ['json'],
    jsonOptions: { prompt: 'Product name and price' },
    scrapeOptions: { maxPdfPages: 20 }, // PDFs are parsed by default; parsePdf: false skips them
  },
);
for (const page of job.data) {
  console.log(page.metadata.url, page.json, page.metadata.numPages, page.metadata.creditsUsed);
}
```

`'json'` and `jsonOptions` must come together; the SDK throws before sending otherwise. PDFs that can't be read are [errors](#errors) with a PDF `errorCode` such as `PDF_ENCRYPTED` or `PDF_TOO_LARGE`.

## Start and poll

`startBatchScrape()` answers at once with the job's `id`, its status `url`, `robotId` and `invalidURLs`. `getBatchScrapeStatus()` returns its progress and a page of results.

```javascript
const { id, invalidURLs } = await maxun.startBatchScrape(urls, {
  formats: ['markdown', 'links'],
  scrapeOptions: { onlyMainContent: true, blockAds: true },
  concurrency: 5,
});

let status;
do {
  await new Promise((resolve) => setTimeout(resolve, 5000));
  status = await maxun.getBatchScrapeStatus(id);
  console.log(`${status.completed}/${status.total} done, ${status.creditsUsed} credits`);
} while (status.status === 'scraping');
```

`status.status` is `scraping`, `completed`, `failed` or `cancelled`. Each call returns up to 100 results in the order pages finished. Pass `{ skip, limit }` (limit 1 to 1000) to read further:

```javascript
const page = await maxun.getBatchScrapeStatus(id, { skip: 100, limit: 500 });
```

To get every page without paging yourself, use `getAllBatchScrapeData(id)`, which follows `next` for you and returns the documents so far, or `waitForBatchScrape(id)`, which waits for the job to end first (it takes the same `pollInterval` and `timeout` as `batchScrape()`):

```javascript
const { id } = await maxun.startBatchScrape(urls, { formats: ['markdown'] });
// ... do other work ...
const job = await maxun.waitForBatchScrape(id);
console.log(job.status, job.data.length, 'pages');
```

Each result has the formats you asked for and a `metadata` object with these fields: every `<meta>` tag of the page (`og:title`, `twitter:card`, …) and the `ogTitle`/`ogImage`/… aliases, `title`, `description`, `language`, `favicon`, `url` (final URL), `sourceURL` (the URL from your list), `finalUrl`, `scrapeId`, `statusCode`, `contentType`, `proxyUsed`, `cacheState`, `creditsUsed` (for that page), `index` (the URL's position in your list), `scrapedAt` and `blocked` when a bot wall was shown. Parsed PDFs add `numPages`, `totalPages` (only when cut off), `pdfOcr` and `author`. With `'json'`, each result has `json` (`null` when extraction failed), and `warning` is set when something was degraded. `creditsUsed` is 1 per web page or 1 per parsed PDF page, plus 4 with a `json` result. A finished job also has `completedAt` and `duration` (seconds). See [Get a batch scrape](/api/cloud-api#get-a-batch-scrape) for every field.

## Errors

URLs that could not be scraped are not in `data`. Read them with `getBatchScrapeErrors()`:

```javascript
const { errors, robotsBlocked } = await maxun.getBatchScrapeErrors(id);

for (const error of errors) {
  console.log(error.url, error.errorCode, error.error);
}
console.log('Blocked by robots.txt:', robotsBlocked);
```

`errorCode` is a browser network code such as `ERR_NAME_NOT_RESOLVED`, or `PAGE_TIMEOUT`, `INVALID_URL` or `NOT_A_PAGE`. Failed, skipped and robots-blocked URLs are not charged.

## Cancel

```javascript
await maxun.cancelBatchScrape(id);
```

Pages already scraped stay available and stay charged. Cancelling a job that has already finished throws a `ConflictError`.

## Webhooks

Pass `webhook` to get each page as soon as it is scraped, instead of polling:

```javascript
await maxun.startBatchScrape(urls, {
  webhook: {
    url: 'https://example.com/hooks/maxun',
    events: ['page', 'completed', 'failed'],
    metadata: { batch: 'products' },
    secret: process.env.MAXUN_WEBHOOK_SECRET,
  },
});
```

Deliveries are signed with `secret` (or your API key if you leave it out). Check a delivery with `verifyWebhookSignature(rawBody, signatureHeader, secret)`. Pass the raw request body as a string or `Buffer`, not the parsed JSON:

```javascript
import express from 'express';
import { verifyWebhookSignature } from 'maxun-sdk';

const app = express();

app.post('/hooks/maxun', express.raw({ type: 'application/json' }), (req, res) => {
  if (!verifyWebhookSignature(req.body, req.get('X-Maxun-Signature'), process.env.MAXUN_WEBHOOK_SECRET)) {
    return res.status(401).send('Invalid signature');
  }
  const event = JSON.parse(req.body.toString('utf8'));
  if (event.type === 'batch_scrape.page' && event.success) {
    console.log(event.data[0].metadata.url);
  }
  res.sendStatus(200);
});
```

See [Batch scrape webhooks](/api/webhooks#batch-scrape-webhooks) for the events and the payload.

## Batch scrape robots

A batch scrape robot created in the dashboard runs like any other robot. Its run result has `batchScrapeData` with `data`, `errors` and `robotsBlocked`:

```javascript
const robot = await maxun.robots.find('Product pages');
const result = await robot.run();

for (const page of result.batchScrapeData?.data ?? []) {
  console.log(page.metadata.url);
}
```

## Examples

### Turn a list of articles into Markdown

```javascript
const urls = [
  'https://example.com/blog/launch',
  'https://example.com/blog/pricing-update',
  'https://example.com/blog/roadmap',
];

const job = await maxun.batchScrape(urls, {
  formats: ['markdown'],
  scrapeOptions: { onlyMainContent: true, excludeTags: ['nav', 'footer'] },
});

const articles = Object.fromEntries(job.data.map((page) => [page.metadata.url, page.markdown]));
```

### Summaries of competitor pages

```javascript
const job = await maxun.batchScrape(competitorUrls, { formats: ['summary'], respectRobots: true });

for (const page of job.data) {
  console.log(page.metadata.title, '→', page.summary);
}
```
