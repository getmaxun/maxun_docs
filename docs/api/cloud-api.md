---
id: cloud-api
title: "Cloud API: Robots, Agents, Runs, Schedules, Monitoring & Webhooks"
description: "The Maxun Cloud REST API (v1): create robots and agents, run and schedule them, batch scrape URL lists, monitor changes and manage webhooks."
sidebar_label: "Cloud API"
sidebar_position: 2
toc_max_heading_level: 3
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import ApiSections from '@site/src/components/ApiSections';

# Cloud API

Create robots and agents, run and schedule them, watch for changes and manage webhooks on [Maxun Cloud](https://app.maxun.dev).

:::note
From October 2026, the original `/api/robots` API is deprecated on Maxun Cloud. Use the v1 endpoints on this page.
:::

<ApiSections items={[
  { title: 'Basics', href: '#basics', description: 'Base URL, authentication, teams, errors and limits' },
  { title: 'Account', href: '#account', description: 'Your plan, credits, usage and queue',},
  { title: 'Robot', href: '#robots', description: 'Scrape, crawl, search and document robots',  },
  { title: 'Agent', href: '#agents', description: 'Web extraction agents using prompts with AI' },
  { title: 'Run', href: '#runs', description: 'Fetch data collected by robots & agents' },
  { title: 'Batch Scrape', href: '#batch-scrape', description: 'Scrape up to 1000 URLs in one job (Cloud only)' },
  { title: 'Schedule', href: '#schedules', description: 'Extract data on a schedule', },
  { title: 'Monitor', href: '#monitoring', description: 'Detect websites changes and get alerts', },
  { title: 'Webhooks', href: '#webhooks', description: 'Get notified when runs finish', },
]} />

## Basics

### Base URL

```
https://app.maxun.dev/api/v1
```

### Authentication

Send your [API key](/api/api) as `Authorization: Bearer <api-key>` or `x-api-key: <api-key>`.

<Tabs groupId="lang" queryString>
  <TabItem value="curl" label="cURL">

```bash
curl https://app.maxun.dev/api/v1/robots \
  -H "Authorization: Bearer YOUR_API_KEY"
```

  </TabItem>
  <TabItem value="js" label="JavaScript">

```js
const res = await fetch('https://app.maxun.dev/api/v1/robots', {
  headers: { Authorization: `Bearer ${process.env.MAXUN_API_KEY}` },
});
const { data: robots } = await res.json();
```

  </TabItem>
  <TabItem value="python" label="Python">

```python
import os, requests

res = requests.get(
    "https://app.maxun.dev/api/v1/robots",
    headers={"Authorization": f"Bearer {os.environ['MAXUN_API_KEY']}"},
)
robots = res.json()["data"]
```

  </TabItem>
</Tabs>

### Teams

Requests use your personal robots. To use a team's robots, add `x-team-id: <team-id>`. The Team ID is on the **Teams** page of the dashboard and in [`GET /me`](#get-me). Your team role applies: viewers can read, members can also create, update and run, and admins can also delete.

### Responses

Every response is JSON with a `success` flag:

```json
{ "success": true, "data": { … } }
{ "success": false, "error": "Robot not found" }
```

| Status | Meaning |
|---|---|
| `200` / `201` | Success / created |
| `202` | Accepted; the work continues in the background |
| `400` | Invalid request; `error` says what to fix |
| `401` | API key missing |
| `402` | Not enough credits |
| `403` | Invalid API key, plan limit reached, or your team role doesn't allow it |
| `404` | Not found |
| `409` | Conflict, such as a duplicate robot name or a run that has already finished |
| `429` | Rate limited; wait for the `Retry-After` seconds |

### Pagination

Lists take `limit` (default `25`, max `100`) and `offset`, newest first. A page shorter than `limit` is the last one.

### Rate limits

Limits are per minute and scale with your plan. Responses carry `X-RateLimit-Limit` and `X-RateLimit-Remaining`.

## Account

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/me` | Your account, plan and teams |
| `GET` | `/usage` | Plan, credits and robot, agent and run counts |
| `GET` | `/usage/rate-limits` | Your current rate limits |
| `GET` | `/queue` | Runs running and waiting |

### Get me

`GET /me`

```json
{
  "success": true,
  "data": {
    "email": "you@example.com",
    "plan": "GROWTH",
    "credits": 3120.5,
    "expiresAt": "2026-11-13T12:09:17.759Z",
    "teams": [{ "id": "864e4c60-…", "name": "Acme data", "role": "ADMIN", "isOwner": true }]
  }
}
```

### Get usage

`GET /usage`. With `x-team-id`, the plan and credits are the team owner's and the counts are the team's.

```json
{
  "success": true,
  "data": {
    "scope": { "type": "personal" },
    "plan": "GROWTH",
    "credits": 3120.5,
    "billingCycle": "MONTHLY",
    "expiresAt": "2026-11-13T12:09:17.759Z",
    "robots": 14,
    "agents": 3,
    "runs": 1287
  }
}
```

`robots` includes agents. `runs` counts runs to date.

### Rate limits and queue

- `GET /usage/rate-limits` returns each limit with `category`, `limitPerMinute` and `remaining`.
- `GET /queue` returns `running`, `queued`, `oldestQueuedAt` and `lastSuccessAt`. Runs wait in the queue when all your browser slots are busy.

## Robots

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/robots` | List robots |
| `GET` | `/robots/{id}` | Get a robot |
| `POST` | `/robots/scrape` | Create a scrape robot |
| `POST` | `/robots/crawl` | Create a crawl robot |
| `POST` | `/robots/search` | Create a search robot |
| `POST` | `/robots/document-extract` | Create a document extract robot |
| `POST` | `/robots/document-parse` | Create a document parse robot |
| `PATCH` | `/robots/{id}` | Update a robot |
| `POST` | `/robots/{id}/duplicate` | Copy a robot onto another URL |
| `DELETE` | `/robots/{id}` | Delete a robot and its runs |
| `PUT` | `/robots/{id}/document` | Replace a document robot's file |
| `PATCH` | `/robots/{id}/document-prompt` | Change a document extract robot's prompt |

Robots built in the recorder are created in the dashboard; every other endpoint works with them.

### The robot object

```json
{
  "id": "4db5f26d-6f37-4c21-9f9c-e06c3bd092d9",
  "name": "Pricing page",
  "type": "scrape",
  "status": "ready",
  "error": null,
  "url": "https://example.com/pricing",
  "description": null,
  "smartQueries": "What is the price of the Pro plan?",
  "formats": ["markdown", "links"],
  "teamId": null,
  "createdAt": "2026-10-14T12:09:22.797Z",
  "updatedAt": "2026-10-14T13:10:08.709Z",
  "schedule": null,
  "monitoring": { "compareRuns": true, "monitoringPrompt": null, "alertsEnabled": false, "alertEmail": null },
  "webhooks": []
}
```

| Field | Description |
|---|---|
| `type` | `extract` (built in the recorder), `agent`, `scrape`, `crawl`, `search`, `doc-extract` or `doc-parse` |
| `status` | `ready`. Agents can also be `creating` or `failed`, with the reason in `error` |
| `smartQueries` | Scrape robots only: questions answered from the page |
| `jsonOptions` | (Cloud only) Scrape, crawl and search robots: what the [`json` format](/robot/json-extraction) extracts, or `null` |
| `prompt`, `deepExtraction` | Agents only |
| `schedule`, `monitoring`, `webhooks` | See [Schedules](#schedules), [Monitoring](#monitoring) and [Webhooks](#webhooks) |

### List and get robots

`GET /robots` takes `type`, `q` (name search), `scheduled` (`true` or `false`), `limit` and `offset`. `GET /robots/{id}` returns one robot.

### Create a scrape robot

:::info Maxun Cloud only
The `json` format, `jsonOptions` and the PDF options `parsePdf` and `maxPdfPages` are Maxun Cloud only.
:::

`POST /robots/scrape`

| Field | Required | Description |
|---|---|---|
| `url` | Yes | Page to scrape |
| `name` | No | Defaults to `Scrape Robot - <hostname>` |
| `formats` | No | Any of `markdown`, `html`, `rawHtml`, `text`, `links`, `summary`, `screenshot-visible`, `screenshot-fullpage`, `json`. Default `["markdown"]` |
| `jsonOptions` | With `json` | `{ "prompt": "…", "schema": { … } }`: what the [`json` format](/robot/json-extraction) extracts. Needs a `prompt` (up to 5,000 characters), a `schema` (JSON Schema with `type: "object"` at the top), or both |
| `smartQueries` | No | Questions to answer from the page |
| `scrapeOptions` | No | How the page is loaded and cleaned: `onlyMainContent`, `waitFor`, `waitForSelector`, `timeout`, `includeTags`, `excludeTags`, `headers`, `cookies`, `mobile`, `blockAds`, and for [PDFs](/robot/pdf-parsing) `parsePdf` (default `true`) and `maxPdfPages` (1 to 500, default 50). See [Page Options](/robot/scrape#page-options) for limits |

Unknown keys in `scrapeOptions`, or values out of range, return `400` with `error`, `field` and, for unknown keys, `allowedKeys`. `json` without a `prompt` or `schema`, `jsonOptions` without `json` in `formats`, unknown `jsonOptions` keys and unsupported schemas also return `400`, with `field` set to `jsonOptions` or `jsonOptions.schema`.

`formats` also accepts the JSON format as an object, `{ "type": "json", "prompt": "…", "schema": { … } }`. It is saved, and returned, as `"json"` plus `jsonOptions`.

```bash
curl -X POST https://app.maxun.dev/api/v1/robots/scrape \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://example.com/pricing",
    "formats": ["markdown", "json"],
    "jsonOptions": {
      "prompt": "Every plan with its name and monthly price",
      "schema": {
        "type": "object",
        "properties": {
          "plans": { "type": "array", "items": { "type": "object",
            "properties": { "name": { "type": "string" }, "monthlyPrice": { "type": "number" } } } }
        }
      }
    }
  }'
```

<Tabs groupId="lang" queryString>
  <TabItem value="curl" label="cURL">

```bash
curl -X POST https://app.maxun.dev/api/v1/robots/scrape \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "url": "https://example.com/pricing", "formats": ["markdown", "links"] }'
```

  </TabItem>
  <TabItem value="js" label="JavaScript">

```js
const res = await fetch('https://app.maxun.dev/api/v1/robots/scrape', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MAXUN_API_KEY}`,
    'Content-Type': 'application/json',
  },
  body: JSON.stringify({ url: 'https://example.com/pricing', formats: ['markdown', 'links'] }),
});
const { data: robot } = await res.json();
```

  </TabItem>
  <TabItem value="python" label="Python">

```python
res = requests.post(
    "https://app.maxun.dev/api/v1/robots/scrape",
    headers={"Authorization": f"Bearer {os.environ['MAXUN_API_KEY']}"},
    json={"url": "https://example.com/pricing", "formats": ["markdown", "links"]},
)
robot = res.json()["data"]
```

  </TabItem>
</Tabs>

### Create a crawl robot

:::info Maxun Cloud only
The options marked (Cloud only) and the validation below are Maxun Cloud only.
:::

`POST /robots/crawl` with `url`, an optional `name` and `crawlConfig`. Send `"crawlConfig": {}` to use the defaults.

| `crawlConfig` option | Default | Description |
|---|---|---|
| `mode` | `"domain"` | Links to follow: `"domain"`, `"subdomain"` or `"path"` |
| `limit` | `50` | Maximum pages. Lowered to at most `1000` |
| `maxDepth` | `3` | How many links away from the start page to go. Lowered to at most `10` |
| `includePaths` / `excludePaths` | `[]` | URL patterns to include or skip, e.g. `["/blog/*"]` |
| `useSitemap` | `true` | Also find pages through `sitemap.xml` |
| `followLinks` | `true` | Follow links found on each page |
| `respectRobots` | `true` | Obey `robots.txt` |
| `outputFormats` | | What to capture from each page, from the scrape `formats` list, including (Cloud only) `json` |
| `jsonOptions` | | (Cloud only) What the `json` format extracts from each page, as for [scrape robots](#create-a-scrape-robot) |
| `allowExternalLinks` | `false` | (Cloud only) Also follow links to other domains |
| `ignoreQueryParameters` | `false` | (Cloud only) Treat URLs that differ only in their query string as one page |
| `concurrency` | `3` | Pages processed in parallel, 1 to 10, capped by your [plan](/robot/crawl#external-links-query-parameters-and-concurrency) when the run starts |
| `scrapeOptions` | | [Page options](/robot/scrape#page-options) for every page, without `mobile`. (Cloud only) `parsePdf` is `false` by default for crawls: set it to `true` to also [parse PDF links](/robot/pdf-parsing) |

`includePaths` and `excludePaths` must be valid regular expressions. Unknown `crawlConfig` keys return `400` with the list of `allowedKeys`.

### Create a search robot

:::info Maxun Cloud only
The options marked (Cloud only) and the validation below are Maxun Cloud only.
:::

`POST /robots/search` with an optional `name` and `searchConfig`:

| `searchConfig` option | Default | Description |
|---|---|---|
| `query` | required | What to search for |
| `mode` | `"discover"` | `"discover"` returns titles, URLs and snippets; `"scrape"` also opens each result |
| `limit` | `10` | Number of results. Lowered to at most `100` |
| `provider` | `"duckduckgo"` | Only `"duckduckgo"` is accepted |
| `filters.timeRange` | any time | `"day"`, `"week"`, `"month"` or `"year"` |
| `filters.country` | | (Cloud only) ISO 3166-1 alpha-2 country code, e.g. `"us"` |
| `filters.lang` | | (Cloud only) ISO 639-1 language code, e.g. `"en"` |
| `outputFormats` | | In scrape mode, what to capture from each result, including (Cloud only) `json` |
| `jsonOptions` | | (Cloud only) In scrape mode, what the `json` format extracts from each result, as for [scrape robots](#create-a-scrape-robot) |
| `scrapeOptions` | | In scrape mode, [page options](/robot/scrape#page-options) for every result, without `mobile`. (Cloud only) PDF results are [parsed](/robot/pdf-parsing) unless `parsePdf` is `false` |
| `concurrency` | `3` | In scrape mode, result pages scraped in parallel, 1 to 10, capped by your plan |

Unknown `searchConfig` or `filters` keys return `400` with the list of `allowedKeys`. `json` in `discover` mode returns `400`.

### Create a document robot

:::info Maxun Cloud only
`documentUrl` and `schema` are Maxun Cloud only.
:::

Send `multipart/form-data` with a `file` (PDF, DOCX, XLSX, CSV, JPG or PNG), or (Cloud only) `documentUrl`, the public `http(s)` URL of the document, as a form field or in a JSON body. Send one or the other, not both. See [Documents from a URL](/robot/document#documents-from-a-url) for the rules.

- `POST /robots/document-extract` takes `prompt` (the fields to extract), an optional `name` and (Cloud only) an optional `schema`: your own [JSON Schema](/robot/agent#json-schema) with `type: "object"` at the top, as JSON text in multipart bodies. It returns the robot with its `extractionSchema`.
- `POST /robots/document-parse` takes `name` and `outputFormats` (any of `markdown`, `html`, `links`, `summary`).

```bash
curl -X POST https://app.maxun.dev/api/v1/robots/document-extract \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -F file=@invoice.pdf \
  -F prompt="Invoice number, date, vendor and total amount"
```

`PUT /robots/{id}/document` replaces the stored file, with a new `file` or (Cloud only) a `documentUrl`. `PATCH /robots/{id}/document-prompt` with `{ "prompt": "…" }` changes a document extract robot's fields.

### Update, duplicate and delete

- **`PATCH /robots/{id}`** takes any of `name`, `url`, `formats`, `jsonOptions`, `smartQueries` and `scrapeOptions` (scrape; `null` clears them), `crawlConfig` (crawl) and `searchConfig` (search). Configs are merged into the current ones. Sending `formats` without `json` also removes a scrape robot's `jsonOptions`; `jsonOptions: null` inside `crawlConfig` or `searchConfig` clears it.
- **`POST /robots/{id}/duplicate`** with `url` (and optionally `name`) copies a robot onto a new URL. The schedule and webhooks are not copied.
- **`DELETE /robots/{id}`** deletes the robot and its runs. Cancel queued or running runs first.

## Agents

An agent is a robot built from a prompt, like AI Mode in the dashboard.

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/agents` | Create an agent |
| `GET` | `/agents` | List agents |
| `GET` `PATCH` `DELETE` | `/agents/{id}` | Get, rename or delete an agent |
| `POST` `GET` | `/agents/{id}/runs` | Run an agent or list its runs |

Agents are robots, so the [schedule](#schedules), [monitoring](#monitoring) and [webhook](#webhooks) endpoints also work under `/agents/{id}/…`.

### Create an agent

`POST /agents`

| Field | Required | Description |
|---|---|---|
| `prompt` | Yes | What to extract, in plain English |
| `url` | No | Where to start; leave it out to let the agent find the site |
| `name` | No | Defaults to `LLM Extract: <prompt>` |
| `deepExtraction` | No | Also open each item's detail page (paid plans). See [Deep Extraction](/deep-extraction) |
| `schema` | No | (Cloud only) Your own [JSON Schema](/robot/agent#json-schema) for the rows, used as-is |

<Tabs groupId="lang" queryString>
  <TabItem value="curl" label="cURL">

```bash
curl -X POST https://app.maxun.dev/api/v1/agents \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "prompt": "Job title, location and team for every open role", "url": "https://example.com/careers" }'
```

  </TabItem>
  <TabItem value="js" label="JavaScript">

```js
const res = await fetch('https://app.maxun.dev/api/v1/agents', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MAXUN_API_KEY}`,
    'Content-Type': 'application/json',
  },
  body: JSON.stringify({
    prompt: 'Job title, location and team for every open role',
    url: 'https://example.com/careers',
  }),
});
const { id } = await res.json();
```

  </TabItem>
  <TabItem value="python" label="Python">

```python
res = requests.post(
    "https://app.maxun.dev/api/v1/agents",
    headers={"Authorization": f"Bearer {os.environ['MAXUN_API_KEY']}"},
    json={
        "prompt": "Job title, location and team for every open role",
        "url": "https://example.com/careers",
    },
)
agent_id = res.json()["id"]
```

  </TabItem>
</Tabs>

### Wait until it's ready

Building takes a minute or two, so `POST /agents` returns `202` with the agent in `status: "creating"`. Poll `GET /agents/{id}` until `status` is `ready`, or `failed` with the reason in `error`. Then run, schedule and monitor it like any robot. Failed agents don't count toward your plan limits.

## Runs

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/robots/{id}/runs` | Start a run |
| `POST` | `/scrape` | Scrape a page and get the data in one call |
| `GET` | `/runs/{runId}` | Get a run and its data |
| `GET` | `/runs` | List runs |
| `GET` | `/robots/{id}/runs` | List a robot's runs |
| `GET` | `/runs/active` | List queued and running runs |
| `POST` | `/runs/{runId}/cancel` | Cancel a run |
| `DELETE` | `/runs/{runId}` | Delete a run |

### Start a run

:::info Maxun Cloud only
`documentUrl`, `jsonOptions` and adding formats at run time are Maxun Cloud only.
:::

`POST /robots/{id}/runs` takes optional `formats`, `jsonOptions`, `params` (input parameter values) and, for document robots, `documentUrl` (Cloud only: read a different document on this run). On Maxun Cloud, `formats` are added to the robot's own formats rather than replacing them (see [Run-time Formats](/runs#run-time-formats)). `jsonOptions` **replaces** the robot's own [JSON options](/robot/json-extraction) for this run only. `json` in `formats` needs `jsonOptions` in the request or on the robot, otherwise the request is a `400`. Unknown format values return `400`; an empty `formats` array means no override. It returns `202` at once. If your browser slots are busy, `status` is `queued` and the run starts when one frees up. Each run needs at least 1 credit.

<Tabs groupId="lang" queryString>
  <TabItem value="curl" label="cURL">

```bash
curl -X POST https://app.maxun.dev/api/v1/robots/ROBOT_ID/runs \
  -H "Authorization: Bearer YOUR_API_KEY"
```

  </TabItem>
  <TabItem value="js" label="JavaScript">

```js
const headers = { Authorization: `Bearer ${process.env.MAXUN_API_KEY}` };

const start = await fetch(`https://app.maxun.dev/api/v1/robots/${robotId}/runs`, { method: 'POST', headers });
const { url } = await start.json();

let run;
do {
  await new Promise((resolve) => setTimeout(resolve, 3000));
  ({ data: run } = await (await fetch(url, { headers })).json());
} while (['queued', 'running'].includes(run.status));

console.log(run.status, run.data.markdown);
```

  </TabItem>
  <TabItem value="python" label="Python">

```python
import time

headers = {"Authorization": f"Bearer {os.environ['MAXUN_API_KEY']}"}

start = requests.post(f"https://app.maxun.dev/api/v1/robots/{robot_id}/runs", headers=headers)
url = start.json()["url"]

while True:
    time.sleep(3)
    run = requests.get(url, headers=headers).json()["data"]
    if run["status"] not in ("queued", "running"):
        break

print(run["status"], run["data"]["markdown"])
```

  </TabItem>
</Tabs>

```json
{ "success": true, "id": "a30eba41-…", "status": "running", "url": "https://app.maxun.dev/api/v1/runs/a30eba41-…" }
```

### Scrape a page in one call

:::info Maxun Cloud only
The one-call scrape endpoint is available on Maxun Cloud only.
:::

`POST /scrape` scrapes a page and waits for the result, so you don't have to create a robot and poll.

| Field | Required | Description |
|---|---|---|
| `url` | Yes | Page to scrape |
| `formats` | No | As for [scrape robots](#create-a-scrape-robot). Default `["markdown"]` |
| `jsonOptions` | With `json` | As for [scrape robots](#create-a-scrape-robot) |
| `scrapeOptions` | No | [Page options](/robot/scrape#page-options), including the PDF options |
| `smartQueries` | No | Questions to answer from the page |
| `name` | No | Name for the robot. Defaults to `API Scrape: <page> [<hash>]` |
| `timeout` | No | How long to wait for the result, in milliseconds: 1000 to 120000. Default `120000` |
| `maxAge` | No | Return a cached result up to this old, in milliseconds (at most 7 days). Default `0`, always run |

- If the run finishes within `timeout`, the answer is `200` with the run and its `data`, like [Get a run](#get-a-run). A failed run is returned the same way, with its `status`, rather than as an error.
- If it is still running, the answer is `202` with `id`, `status` and a `url` to poll.
- Calls with the same `url`, `formats`, `jsonOptions`, `scrapeOptions` and `smartQueries` reuse one robot, so they build up a run history instead of new robots.
- With `maxAge`, a successful run of that robot that finished within the last `maxAge` milliseconds (and after the robot was last changed) is returned at once, without using credits. Every response has `cached`: `true` when the result came from the cache.

```bash
curl -X POST https://app.maxun.dev/api/v1/scrape \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "url": "https://example.com/pricing", "formats": ["markdown"], "maxAge": 3600000 }'
```

### Get a run

:::info Maxun Cloud only
The fields marked (Cloud only) are Maxun Cloud only.
:::

Poll `GET /runs/{runId}` until `status` is `success`, `failed` or `aborted`, or use a [webhook](#webhooks).

```json
{
  "success": true,
  "data": {
    "id": "a30eba41-…",
    "robotId": "4db5f26d-…",
    "robotName": "Pricing page",
    "status": "success",
    "source": "api",
    "startedAt": "2026-10-14T12:10:03.361Z",
    "finishedAt": "2026-10-14T12:10:21.457Z",
    "durationMs": 18096,
    "isPartial": false,
    "isTruncated": false,
    "notices": [],
    "hasChanges": true,
    "changedFormats": ["markdown"],
    "error": null,
    "errorCode": null,
    "data": {
      "textData": {},
      "listData": [],
      "crawlData": [],
      "searchData": null,
      "markdown": "# Pricing\n…",
      "html": null,
      "rawHtml": null,
      "text": null,
      "links": ["https://example.com/signup"],
      "summary": null,
      "json": null,
      "warning": null,
      "promptResult": "The Pro plan costs $49 per month.",
      "documentData": null,
      "metadata": [{ "statusCode": 200, "finalUrl": "https://example.com/pricing", "title": "Pricing", "description": "Plans and prices", "language": "en" }]
    },
    "screenshots": []
  }
}
```

| Field | Description |
|---|---|
| `source` | `api`, `sdk`, `mcp`, `cli`, `schedule` or `dashboard` |
| `isPartial` | The run stopped early but kept what it extracted |
| `data.textData`, `data.listData` | Fields and list rows captured by recorder robots and agents |
| `data.crawlData`, `data.searchData` | Crawl pages and search results |
| `data.markdown` … `data.summary` | Page content in the formats you asked for |
| `data.json` | (Cloud only) The [`json` format](/robot/json-extraction)'s result as an object, or `null` when extraction failed. Crawl pages and search results carry their own `json` |
| `data.warning` | (Cloud only) What was only partly done, such as a cut-off PDF or a failed JSON extraction, or `null` |
| `data.promptResult` | Answers to a scrape robot's `smartQueries` |
| `data.documentData` | Fields from a document extract robot |
| `data.batchScrapeData` | (Cloud only) For [batch scrape](#batch-scrape) runs, `{ data, errors, robotsBlocked }` as in the batch endpoints; `null` for other robots |
| `isTruncated`, `notices` | (Cloud only) Why each extraction stopped. See [Notices and Truncation](/runs#notices-and-truncation) |
| `error`, `errorCode` | For failed runs, the reason (last log line) and (Cloud only) a code such as `timeout` or `blocked`. See [Run Errors and Retries](/runs#run-errors-and-retries) |
| `data.rawHtml` | The page's full HTML without cleaning |
| `data.metadata` | A scrape's `statusCode`, `finalUrl`, `title`, `description` and `language`, and (Cloud only) for a PDF `contentType`, `numPages`, `totalPages` and `pdfOcr` (see [PDF Parsing](/robot/pdf-parsing#output)). Crawl pages and search results carry their own `metadata`, with `creditsUsed` |

### List, cancel and delete runs

- **`GET /runs`** and **`GET /robots/{id}/runs`** list runs without their `data`. Filter with `robotId` (on `/runs`), `status` (comma-separated), `source`, `hasChanges`, `since` and `until` (ISO 8601), plus `limit` and `offset`.
- **`GET /runs/active`** lists queued and running runs.
- **`POST /runs/{runId}/cancel`** stops a queued or running run.
- **`DELETE /runs/{runId}`** deletes a finished run.

## Batch Scrape

:::info Maxun Cloud only
Batch Scrape is available on Maxun Cloud only.
:::

Scrape a list of up to 1000 URLs in one job. The job runs in the background: poll it for pages as they finish, or get each page by [webhook](/api/webhooks#batch-scrape-webhooks). See [Batch Scrape](/robot/batch-scrape) for how batches work and how they are billed.

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/batch/scrape` | Start a batch scrape |
| `GET` | `/batch/scrape/{id}` | Get its status and a page of results |
| `GET` | `/batch/scrape/{id}/errors` | Get the URLs that could not be scraped |
| `DELETE` | `/batch/scrape/{id}` | Cancel it |

Batch responses are flat: fields such as `id`, `status` and `data` sit at the top level, not inside a `data` wrapper. Each call creates one batch scrape robot that holds all of its URLs, and the job is that robot's first run. The robot appears in your dashboard and robot list, counts toward your robots like any other robot, and can be run again or scheduled. Starting a job needs a role that can create and update robots, and counts against the Crawl, Extract and Agent [rate limit](#rate-limits).

### Start a batch scrape

`POST /batch/scrape`

| Field | Required | Description |
|---|---|---|
| `urls` | Yes | URLs to scrape, at most 1000 after duplicates are removed |
| `formats` | No | `markdown`, `html`, `rawHtml`, `text`, `links`, `summary`, `json`, `screenshot-visible`, `screenshot-fullpage`. Default `["markdown"]`. `{ "type": "json", "prompt": …, "schema": … }` may be given instead of `"json"` plus `jsonOptions` |
| `jsonOptions` | With `json` | `{ prompt?, schema? }`: what to extract from every page with the [JSON format](/robot/json-extraction#jsonoptions). Required when `formats` has `json`, and only accepted then (`400` otherwise) |
| `scrapeOptions` | No | [Page options](/robot/scrape#page-options) for every page: `onlyMainContent`, `waitFor`, `waitForSelector`, `timeout`, `includeTags`, `excludeTags`, `headers`, `cookies`, `mobile`, `blockAds`, and the [PDF options](/robot/batch-scrape#pdfs) `parsePdf` (default `true`) and `maxPdfPages` (1-500, default `50`) |
| `concurrency` | No | Pages scraped at the same time, 1 to 10. Default `3`, capped by your [plan](/robot/batch-scrape#concurrency). `maxConcurrency` is accepted as an alias; sending both with different values is a `400` |
| `respectRobots` | No | Skip URLs disallowed by each site's `robots.txt`. Default `false` |
| `ignoreInvalidURLs` | No | Drop invalid URLs and start with the rest, listing them in `invalidURLs`. Default `true`. With `false`, any invalid URL rejects the request |
| `name` | No | A name for the job, up to 200 characters. Defaults to one built from the first URL |
| `webhook` | No | A URL, or an object (below), to notify as the job runs |

`webhook` as an object:

| Field | Required | Description |
|---|---|---|
| `url` | Yes | A public `http` or `https` URL, up to 2048 characters |
| `headers` | No | Extra headers sent with every delivery, up to 50. `X-Maxun-*`, `Content-Type`, `Content-Length` and `Host` can't be set |
| `metadata` | No | An object, up to 10KB, sent back as `metadata` in every event |
| `events` | No | Which events to send: any of `started`, `page`, `completed`, `failed`. Default all four |
| `secret` | No | 16 to 256 characters, used to [sign](/api/webhooks#verifying-the-signature) deliveries. Without it, your API key is used |

Unknown keys, in the body or in `webhook`, are rejected with a `400` that lists `allowedKeys`.

<Tabs groupId="lang" queryString>
  <TabItem value="curl" label="cURL">

```bash
curl -X POST https://app.maxun.dev/api/v1/batch/scrape \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "urls": ["https://example.com/products/1", "https://example.com/products/2", "not a url"],
    "formats": ["markdown", "links"],
    "scrapeOptions": { "onlyMainContent": true, "blockAds": true },
    "concurrency": 5,
    "webhook": {
      "url": "https://example.com/hooks/maxun",
      "events": ["page", "completed", "failed"],
      "metadata": { "batch": "products" },
      "secret": "a-long-random-webhook-secret"
    }
  }'
```

  </TabItem>
  <TabItem value="js" label="JavaScript">

```js
const headers = {
  Authorization: `Bearer ${process.env.MAXUN_API_KEY}`,
  'Content-Type': 'application/json',
};

const start = await fetch('https://app.maxun.dev/api/v1/batch/scrape', {
  method: 'POST',
  headers,
  body: JSON.stringify({
    urls: ['https://example.com/products/1', 'https://example.com/products/2'],
    formats: ['markdown'],
  }),
});
const { id, url } = await start.json();

// Poll until the job finishes, then follow `next` to read every page of results.
let job;
do {
  await new Promise((resolve) => setTimeout(resolve, 5000));
  job = await (await fetch(url, { headers })).json();
} while (job.status === 'scraping');

const pages = [...job.data];
let next = job.next;
while (next) {
  const page = await (await fetch(next, { headers })).json();
  pages.push(...page.data);
  next = page.next;
}

console.log(job.status, pages.length, 'pages,', job.creditsUsed, 'credits');
```

  </TabItem>
  <TabItem value="python" label="Python">

```python
import os, time, requests

headers = {"Authorization": f"Bearer {os.environ['MAXUN_API_KEY']}"}

start = requests.post(
    "https://app.maxun.dev/api/v1/batch/scrape",
    headers=headers,
    json={
        "urls": ["https://example.com/products/1", "https://example.com/products/2"],
        "formats": ["markdown"],
    },
)
url = start.json()["url"]

# Poll until the job finishes, then follow `next` to read every page of results.
while True:
    time.sleep(5)
    job = requests.get(url, headers=headers).json()
    if job["status"] != "scraping":
        break

pages = list(job["data"])
next_url = job.get("next")
while next_url:
    page = requests.get(next_url, headers=headers).json()
    pages.extend(page["data"])
    next_url = page.get("next")

print(job["status"], len(pages), "pages,", job["creditsUsed"], "credits")
```

  </TabItem>
</Tabs>

It answers `202` at once:

```json
{
  "success": true,
  "id": "7c1f2a9e-…",
  "url": "https://app.maxun.dev/api/v1/batch/scrape/7c1f2a9e-…",
  "robotId": "b85d0e44-…",
  "invalidURLs": ["not a url"]
}
```

`invalidURLs` is present when `ignoreInvalidURLs` is on. If your browser slots are busy, the job waits in the queue and starts when one frees up.

### Get a batch scrape

`GET /batch/scrape/{id}` returns the job's progress and a page of its results, in the order pages finished.

| Query | Default | Description |
|---|---|---|
| `skip` | `0` | Results to skip |
| `limit` | `100` | Results per response, 1 to 1000 |

```json
{
  "success": true,
  "status": "completed",
  "completed": 250,
  "total": 250,
  "creditsUsed": 231,
  "expiresAt": "2027-01-13T12:00:00.000Z",
  "next": "https://app.maxun.dev/api/v1/batch/scrape/7c1f2a9e-…?skip=100",
  "data": [
    {
      "markdown": "# Product 1\n…",
      "links": ["https://example.com/cart"],
      "metadata": {
        "title": "Product 1",
        "description": "…",
        "language": "en",
        "favicon": "https://example.com/favicon.ico",
        "viewport": "width=device-width, initial-scale=1",
        "og:title": "Product 1",
        "og:image": "https://example.com/p1.png",
        "twitter:card": "summary_large_image",
        "ogTitle": "Product 1",
        "ogImage": "https://example.com/p1.png",
        "scrapeId": "5d0b6f4e-2b8a-4c1e-9f3e-1a2b3c4d5e6f",
        "sourceURL": "https://example.com/p/1",
        "url": "https://example.com/products/1",
        "finalUrl": "https://example.com/products/1",
        "statusCode": 200,
        "contentType": "text/html; charset=utf-8",
        "proxyUsed": "basic",
        "cacheState": "miss",
        "creditsUsed": 1,
        "index": 0,
        "scrapedAt": "2026-12-14T12:00:09.412Z",
        "wordCount": 412
      }
    }
  ],
  "createdAt": "2026-12-14T12:00:00.000Z",
  "completedAt": "2026-12-14T12:04:31.208Z",
  "duration": 271.208
}
```

| Field | Description |
|---|---|
| `status` | `scraping` (queued or running), `completed`, `failed` or `cancelled`. A job that stops because credits ran out is `failed` |
| `total` | Number of URLs in the batch |
| `completed` | URLs finished so far, including ones that failed or were skipped |
| `creditsUsed` | Credits charged so far for pages that loaded successfully: 1 per web page, 1 per parsed PDF page, plus 4 per page with a `json` result |
| `expiresAt` | When the results are deleted, set by your plan's data retention |
| `createdAt` | When the job started |
| `completedAt` | When the job finished; absent while `scraping` |
| `duration` | Seconds from `createdAt` to `completedAt`; absent while `scraping` |
| `next` | URL of the next page of results. Present while there are more results, and always while the job is `scraping`. Follow it until it is absent |
| `data` | Scraped pages. Each has the formats you asked for (`markdown`, `html`, `rawHtml`, `text`, `links`, `summary`, `json`), `screenshot` and `screenshotFullPage` URLs for screenshot formats, `warning` when something was degraded, and `metadata` |

`metadata` uses these field names:

- every `<meta>` tag of the page, keyed by its `name` or `property` exactly as on the page (`og:title`, `og:image:width`, `twitter:card`, `viewport`, `generator`, `agent:*`, …), plus camelCase aliases for Open Graph tags the page has (`ogTitle`, `ogDescription`, `ogUrl`, `ogImage`, `ogSiteName`, `ogLocale`, `ogLocaleAlternate`, `ogAudio`, `ogVideo`, `ogDeterminer`)
- `title`, `description`, `language`, `favicon`
- `url` (the final URL, after redirects) and `sourceURL` (the URL from your list); `finalUrl` is the same as `url`
- `scrapeId` (a unique id for the page), `statusCode` (`null` when unknown), `contentType` (the response's `Content-Type`, or `null`; `application/pdf` for a parsed PDF)
- PDFs: `numPages` (pages parsed and billed), `totalPages` (only when cut off by `maxPdfPages`), `pdfOcr` and `author`
- `proxyUsed`: `basic`, or `stealth` when the page was loaded with the stealth browser
- `cacheState`: always `miss`. Pages are always fetched live, so there is no `cachedAt`
- `creditsUsed`: the credits this page was charged (`0` when it wasn't): 1, or 1 per parsed PDF page, plus 4 with a `json` result
- `index` (position in your list), `scrapedAt`, `wordCount`, and `blocked: true` when the page showed a bot wall

`json` is the page's [JSON format](/robot/json-extraction) result, or `null` when extraction failed (the page then has a `warning`, and a `json_extraction_failed` notice is recorded). A page with a `statusCode` of `400` or above keeps its content but isn't charged.

A response holds at most `limit` results and at most 10MB, so it can have fewer results than `limit`. Always follow `next` rather than counting.

### Get batch scrape errors

`GET /batch/scrape/{id}/errors` lists the URLs that were not scraped.

```json
{
  "success": true,
  "errors": [
    {
      "index": 4,
      "url": "https://example.com/products/5",
      "error": "net::ERR_NAME_NOT_RESOLVED",
      "errorCode": "ERR_NAME_NOT_RESOLVED",
      "statusCode": null,
      "timestamp": "2026-12-14T12:00:11.020Z"
    },
    {
      "index": 9,
      "url": "https://example.com/files/manual.pdf",
      "error": "Skipped: links to a file, not a web page",
      "errorCode": "NOT_A_PAGE",
      "statusCode": null,
      "timestamp": "2026-12-14T12:00:11.300Z",
      "skipped": true
    }
  ],
  "robotsBlocked": ["https://example.com/private/page"]
}
```

`errorCode` is a browser network code such as `ERR_NAME_NOT_RESOLVED`, `ERR_CONNECTION_REFUSED` or `ERR_NAVIGATION_TIMEOUT`, or one of `PAGE_TIMEOUT` (with `timedOut: true`), `INVALID_URL` or `NOT_A_PAGE` (with `skipped: true`; PDFs too when `parsePdf` is `false`). A PDF that could not be read has `PDF_TOO_LARGE`, `PDF_DOWNLOAD_FAILED`, `URL_NOT_ALLOWED`, `NOT_A_PDF`, `PDF_ENCRYPTED` or `PDF_PARSE_FAILED`. URLs disallowed by `robots.txt` (with `respectRobots`) are listed in `robotsBlocked` rather than in `errors`. None of these URLs are charged.

### Cancel a batch scrape

`DELETE /batch/scrape/{id}` stops a queued or running job. Pages already scraped stay available, and stay charged. It needs a role that can update robots.

```bash
curl -X DELETE https://app.maxun.dev/api/v1/batch/scrape/JOB_ID \
  -H "Authorization: Bearer YOUR_API_KEY"
```

```json
{ "success": true, "status": "cancelled" }
```

A job that has already finished answers `409`:

```json
{ "success": false, "error": "Batch scrape already completed", "status": "completed" }
```

### Batch scrape errors

| Status | When | Body |
|---|---|---|
| `400` | Invalid request: missing or too many `urls`, an invalid format, page option or `webhook`, `json` without `jsonOptions` (or the reverse), an invalid prompt or schema, `concurrency` and `maxConcurrency` disagree | `{ success: false, error, field? }` |
| `400` | Unknown keys | `{ success: false, error, allowedKeys }` |
| `400` | Invalid URLs with `ignoreInvalidURLs: false` | `{ success: false, error, field, invalidURLs }` |
| `400` | The batch can't finish within 6 hours at your plan's concurrency | `{ success: false, error, field: "urls", maxUrls, concurrency }` |
| `402` | Not enough credits | `{ success: false, error }` |
| `403` | Your team role can't create or update robots | `{ success: false, error }` |
| `404` | No batch scrape job with this ID | `{ success: false, error: "Batch scrape job not found" }` |
| `409` | Cancelling a job that has already finished | `{ success: false, error, status }` |
| `429` | Rate limited; wait `retryAfter` seconds (also sent as `Retry-After`) | `{ success: false, error, category, limit, retryAfter }` |

For the 6 hour check, Maxun assumes every page uses its full time budget at the concurrency your plan allows. Send at most `maxUrls` URLs, lower `timeout` or `waitFor`, or split the list into several batches.

```json
{
  "success": false,
  "error": "This batch of 1000 URLs cannot finish within the 6 hour limit at concurrency 2 (your plan's page concurrency). Send at most 716 URLs with these options, or split the list into several batches.",
  "field": "urls",
  "maxUrls": 716,
  "concurrency": 2
}
```

## Schedules

| Method | Endpoint | Description |
|---|---|---|
| `PUT` | `/robots/{id}/schedule` | Set or replace a schedule |
| `GET` | `/robots/{id}/schedule` | Get a schedule, or `null` |
| `DELETE` | `/robots/{id}/schedule` | Remove a schedule |
| `GET` | `/schedules` | List scheduled robots, soonest first |

### Set a schedule

`PUT /robots/{id}/schedule`. It's the same schedule as in the dashboard.

| Field | Required | Description |
|---|---|---|
| `runEvery` | Yes | Units between runs. Max `59` for minutes and `23` for hours; `1` for weeks |
| `runEveryUnit` | Yes | `MINUTES`, `HOURS`, `DAYS`, `WEEKS` or `MONTHS` |
| `timezone` | Yes | IANA timezone, e.g. `Asia/Kolkata` |
| `atTimeStart` | No | Time to run, `HH:MM`. Default `00:00` |
| `startFrom` | No | Weekday for `WEEKS`. Default `SUNDAY` |
| `dayOfMonth` | No | Day for `MONTHS`. Default `1` |

```bash
curl -X PUT https://app.maxun.dev/api/v1/robots/ROBOT_ID/schedule \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "runEvery": 1, "runEveryUnit": "DAYS", "atTimeStart": "09:30", "timezone": "Asia/Kolkata" }'
```

The response includes the `cronExpression` and `nextRunAt`. Scheduled runs use the credits of the person who created the robot.

## Monitoring

With monitoring on, each successful run is compared with the previous one and flagged with `hasChanges`. See [Monitoring](/monitoring) for how it works.

| Method | Endpoint | Description |
|---|---|---|
| `GET` `PUT` | `/robots/{id}/monitoring` | Read or change monitoring settings |
| `GET` | `/runs/{runId}/diff` | Compare a run with the previous one |

### Change settings

`PUT /robots/{id}/monitoring`. Fields you leave out keep their value. You can also send these when creating a scrape robot, crawl robot or agent.

| Field | Description |
|---|---|
| `compareRuns` | Compare each run with the previous one |
| `monitoringPrompt` | What counts as a meaningful change, in plain English (AI-judged) |
| `alertsEnabled` | Email when a run has changes. Needs `compareRuns` |
| `alertEmail` | Where to send alerts. Defaults to the robot owner |

### Read a diff

`GET /runs/{runId}/diff` returns a line diff for each changed format (`text`, `markdown`, `html`, `captured-text`, `captured-list`). Add `?format=markdown` for one format. To find runs with changes, use `GET /runs?hasChanges=true`.

```json
{
  "success": true,
  "data": {
    "runId": "2222…",
    "previousRunId": "1111…",
    "hasChanges": true,
    "changedFormats": ["markdown"],
    "diffs": [
      {
        "format": "markdown",
        "changes": [
          { "value": "Pro: $39\n", "added": false, "removed": true },
          { "value": "Pro: $49\n", "added": true, "removed": false }
        ]
      }
    ]
  }
}
```

## Webhooks

Webhooks POST to your URL when a run completes or fails. See [Webhooks](/api/webhooks) for the payload. Batch scrape jobs take their own `webhook` instead; see [Batch scrape webhooks](/api/webhooks#batch-scrape-webhooks).

| Method | Endpoint | Description |
|---|---|---|
| `GET` `POST` | `/robots/{id}/webhooks` | List or add webhooks |
| `PATCH` `DELETE` | `/robots/{id}/webhooks/{webhookId}` | Update or remove a webhook |
| `POST` | `/robots/{id}/webhooks/{webhookId}/test` | Send a test event |

### Add a webhook

`POST /robots/{id}/webhooks`. A robot can have up to 10 webhooks.

| Field | Default | Description |
|---|---|---|
| `url` | required | A public `http` or `https` URL |
| `events` | both | `run_completed`, `run_failed` or both |
| `active` | `true` | `false` pauses the webhook |
| `retryAttempts` | `3` | Attempts per event (1–10) |
| `retryDelay` | `5` | Seconds before the first retry; doubles each time |
| `timeout` | `30` | Seconds to wait for your server (1–120) |

```bash
curl -X POST https://app.maxun.dev/api/v1/robots/ROBOT_ID/webhooks \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "url": "https://example.com/hooks/maxun" }'
```

`POST …/{webhookId}/test` sends a sample event and returns whether your server accepted it.
