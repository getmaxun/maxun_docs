---
id: sdk-crawl
title: "Node.js Web Crawler: Crawl Entire Websites"
description: "Crawl entire websites in Node.js with the Maxun SDK. Domain, subdomain and path modes, page limits, depth, path filters and sitemap discovery."
sidebar_label: "Crawl"
sidebar_position: 4
---

# Crawl

A crawl robot starts on one page, follows the links it finds and collects the content of every page it visits. Use it to grab a whole documentation site, a blog or a product catalogue.

```javascript
const robot = await maxun.crawl('Example docs', 'https://docs.example.com', { limit: 20 });

const result = await robot.run();

for (const page of result.crawlData) {
  console.log(page.metadata.url);
  console.log(page.markdown?.slice(0, 200));
}
```

## Options

Every option has a sensible default, so a name and a URL are enough to start.

| Option | Default | Description |
|---|---|---|
| `mode` | `'domain'` | Which links to follow: `'domain'`, `'subdomain'` or `'path'` (see below) |
| `limit` | `50` | Maximum number of pages to crawl |
| `maxDepth` | `3` | How many links away from the start page to go |
| `includePaths` | none | Only crawl URLs matching these patterns, e.g. `['/blog/*']` |
| `excludePaths` | none | Skip URLs matching these patterns, e.g. `['/admin/*']` |
| `useSitemap` | `true` | Also find pages through the site's `sitemap.xml` |
| `followLinks` | `true` | Follow links found on each page |
| `respectRobots` | `true` | Obey the site's `robots.txt` |
| `formats` | `['markdown']` | What to capture from each page: `markdown`, `html`, `rawHtml`, `text`, `links`, `summary`, `json` (Cloud only), `screenshot-visible`, `screenshot-fullpage` |
| `jsonOptions` | none | (Cloud only) `{ prompt, schema }` for the `json` format, sent as `crawlConfig.jsonOptions`. See [JSON and PDFs](#json-and-pdfs) |
| `monitor` | `false` | Compare every run with the previous one. See [Monitoring](./sdk-monitoring) |

### Page options

`pageOptions` sets how every crawled page is loaded and cleaned. It takes the same keys as [scrape page options](./sdk-scrape#page-options), except `mobile`, and is sent as `crawlConfig.scrapeOptions`. The `rawHtml` format returns each page's full HTML without cleaning.

```javascript
const robot = await maxun.crawl('Docs', 'https://docs.example.com', {
  limit: 100,
  formats: ['markdown', 'rawHtml'],
  pageOptions: { onlyMainContent: true, excludeTags: ['nav'], blockAds: true },
});
```

Maxun lowers `limit` to at most 1000 and `maxDepth` to at most 10.

```javascript
const robot = await maxun.crawl('Docs guides', 'https://docs.example.com', {
  limit: 100,
  maxDepth: 4,
  includePaths: ['/guides/*'],
  excludePaths: ['/guides/archive/*'],
  formats: ['markdown', 'links'],
});
```

## JSON and PDFs

:::info Maxun Cloud only
The `json` format and PDF parsing are available on Maxun Cloud only. Against self-hosted Maxun, the SDK throws `CloudOnlyError` before sending anything.
:::

With `'json'` in `formats`, every page gets a `json` object shaped by `jsonOptions`, the same as for [scrape](./sdk-scrape#json-format). With only a `prompt`, the shape is worked out once per run, so every page has the same keys.

Crawls skip PDF links unless you set `pageOptions.parsePdf` to `true`. Each PDF found is then parsed like a page, at 1 credit per parsed PDF page (at most `maxPdfPages`, default 50).

```javascript
const robot = await maxun.crawl('Investor documents', 'https://example.com/investors', {
  limit: 30,
  formats: ['markdown', 'json'],
  jsonOptions: { prompt: 'Document title, date and the headline revenue figure' },
  pageOptions: { parsePdf: true, maxPdfPages: 10 },
});

const result = await robot.run();

for (const page of result.crawlData) {
  if (page.error) continue;
  const isPdf = page.metadata.contentType === 'application/pdf';
  console.log(page.metadata.url, isPdf ? `PDF, ${page.metadata.numPages} pages` : 'page', page.json);
  console.log('credits:', page.metadata.creditsUsed);
}
```

A page whose extraction failed has `json: null` and a `warning`. A PDF that can't be read has an `error` and an `errorCode` such as `PDF_DOWNLOAD_FAILED` or `PDF_TOO_LARGE`. Each page with a `json` result costs 4 extra credits. `jsonOptions` is set when the crawl robot is created; the SDK can only change it later on scrape robots (or for a single run with `run()`). See [JSON Format](/robot/json-extraction) and [PDF Parsing](/robot/pdf-parsing).

## Crawl modes

`mode` decides how far the crawl may wander from the start URL.

| Mode | Starting at `https://example.com/blog` it crawls |
|---|---|
| `domain` | Any page on `example.com` |
| `subdomain` | Pages on `example.com` and its subdomains, such as `docs.example.com` |
| `path` | Only pages under `example.com/blog` |

```javascript
const robot = await maxun.crawl('Blog', 'https://example.com/blog', { mode: 'path' });
```

## Reading the results

`result.crawlData` is an array with one entry per page:

```javascript
const result = await robot.run();

for (const page of result.crawlData) {
  console.log(page.metadata.url);
  console.log(page.metadata.title);
  console.log(page.markdown);
}
```

Each page contains the formats you asked for (`markdown`, `html`, `text`, `links`, `json`, ...) plus `metadata` with the page's `url`, `title` and other meta tags, and on Maxun Cloud `creditsUsed`. A page that could not be loaded has an `error` (and on Maxun Cloud an `errorCode`) instead.

:::tip
Large crawls can take a while. `run()` waits until the crawl finishes. Pass `{ timeout: 600000 }` (milliseconds) to stop waiting sooner; the crawl keeps going on Maxun and you can read it later with `await robot.getLatestRun()`.
:::

## Examples

### A whole documentation site

```javascript
const robot = await maxun.crawl('Product docs', 'https://docs.example.com', {
  limit: 200,
  maxDepth: 5,
});

const result = await robot.run();

const docs = Object.fromEntries(
  result.crawlData
    .filter((page) => page.markdown)
    .map((page) => [page.metadata.url, page.markdown]),
);
```

### Only blog posts

```javascript
const robot = await maxun.crawl('Blog posts', 'https://example.com', {
  includePaths: ['/blog/*'],
  excludePaths: ['/blog/tag/*', '/blog/page/*'],
  limit: 50,
});
```

### Keep a knowledge base up to date

Crawl once a week and see which pages were added, removed or changed:

```javascript
const robot = await maxun.crawl('Help center', 'https://help.example.com', { limit: 100, monitor: true });
await robot.schedule({ runEvery: 1, runEveryUnit: 'WEEKS', startFrom: 'MONDAY', atTimeStart: '06:00' });
```

See [Monitoring](./sdk-monitoring) for how to read the changes.

### Summarize every page

```javascript
const robot = await maxun.crawl('Docs summaries', 'https://docs.example.com', {
  formats: ['summary'],
  limit: 20,
});

const result = await robot.run();
for (const page of result.crawlData) {
  console.log(page.metadata.url, '→', page.summary);
}
```

`summary` uses an LLM. On self-hosted Maxun, also pass `llmProvider`, `llmApiKey` and optionally `llmModel` and `llmBaseUrl`. On Maxun Cloud, leave them out.

## Managing crawl robots

```javascript
const robots = await maxun.crawl.list();             // all crawl robots
const robot = await maxun.robots.find('Blog posts');
await robot.setListLimit(500);                       // crawl more pages from now on
await robot.delete();
```

See [Robot Management](./sdk-robot) to run, schedule and manage robots.
