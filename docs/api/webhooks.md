---
id: webhooks
title: "Webhooks: Get Robot Run Results in Real Time"
description: "Receive Maxun robot results the moment a run finishes. Webhook events (run completed, run failed, batch scrape), payload schema, signature verification and example JSON."
sidebar_label: "Webhooks"
sidebar_position: 4
---
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Webhooks

Webhooks send a robot's results to your server the moment a run finishes, so you don't need to poll the API. Maxun sends a `POST` request with a JSON payload to the URL you configure, for successful runs and for failed runs.

You can find the webhook integration option in the integration settings for each robot.

![Maxun Webhook Integration](webhook_integrate.png)

![Maxun Webhook Configuration](webhook_config.png)

### 1. Event: Run finished
- Trigger: When a robot run finishes successfully. 

#### Payload Schema

| Field             | Type   | Description                                        |
|------------------|--------|----------------------------------------------------|
| event_type     | string | Type of event            |
| timestamp      | string | ISO timestamp when the webhook was triggered       |
| webhook_id     | string | Unique ID for this webhook                         |
| robot_id  | string | Unique identifier for the robot                    |
| run_id    | string | Unique identifier for the run                      |
| robot_name| string | Name of the robot                                  |
| status    | string | "success" or "failed"                          |
| started_at| string | ISO timestamp when the run started                 |
| finished_at| string| ISO timestamp when the run ended                   |
| extracted_data | object | Present only when run is successful         |
| error     | object | Present only when run fails                        |
| metadata  | object | Metadata like browser ID and user ID               |

---

#### Example: Successful Run

```
{
  "event_type": "run_completed",
  "timestamp": "2025-05-29T15:53:15.595Z",
  "webhook_id": "1b480cbd-c43b-4541-a69e-92d82000d992",
  "data": {
    "robot_id": "d453def3-800a-4b6c-ba31-854cf8dd8d26",
    "run_id": "110c4dae-c39b-4b30-a932-eff1022e4bb0",
    "robot_name": "Test Robot",
    "status": "test",
    "started_at": "2025-05-29T15:52:30.595Z",
    "finished_at": "2025-05-29T15:53:15.595Z",
    "extracted_data": {
      "captured_texts": [
        {
          "Product Name": "MacBook Pro 16-inch M3 Max",
          "Price": "$3,999.00",
          "Rating": "4.8/5 stars",
        }
      ],
      "captured_lists": {
        "list_1": [
          {
            "Rank": "1",
            "Product": "MacBook Air M2",
            "Category": "Laptops",
            "Units Sold": "2,847",
            "Revenue": "$2,847,000"
          }
        ],
        "list_0": [
          {
            "Customer": "Sarah M.",
            "Rating": "5 stars",
            "Review": "Absolutely love my new MacBook! The battery life is incredible and the performance is outstanding.",
            "Date": "2024-12-15",
            "Verified Purchase": "Yes"
          }
        ]
      },
      "total_rows": 5,
      "captured_texts_count": 3,
      "captured_lists_count": 2,
      "screenshots_count": 5
    },
    "metadata": {
      "browser_id": "d27ace57-75cb-441c-8589-8ba34e52f7d1",
      "user_id": 108
    }
  }
}
```

#### Scrape, crawl and search content

:::info Maxun Cloud only
The `json` field and the PDF fields are available on Maxun Cloud only.
:::

What scrape, crawl and search robots send in `data`:

| Robot | Fields |
|---|---|
| Scrape | `json`: the [`json` format](/robot/json-extraction)'s result (or `null`), only when the run asked for `json`. `page_metadata`: the page's `statusCode`, `title`, `creditsUsed`, `warning` and, for a [PDF](/robot/pdf-parsing), `contentType`, `numPages`, `totalPages` and `pdfOcr`. `warning`: set when something was only partly done. The page content itself (`markdown`, `html`, `links`, `summary`) is not in the webhook: fetch it with [`GET /runs/{runId}`](/api/cloud-api#get-a-run) |
| Crawl | `extracted_data.crawl_data`, one entry per page, with its content |
| Search | `extracted_data.search_data`, with one entry per result and its content |

Crawl pages and scraped search results have the same fields as in the [API](/api/cloud-api#get-a-run): the formats you asked for, `json` when you asked for it, a `warning` when something was only partly done, an `error` and `errorCode` for pages that failed, and `metadata` with `creditsUsed` and, for PDFs, `contentType` and `numPages`.

```json
{
  "metadata": {
    "url": "https://example.com/reports/q3.pdf",
    "statusCode": 200,
    "contentType": "application/pdf",
    "title": "Q3 results",
    "numPages": 12,
    "creditsUsed": 16
  },
  "markdown": "# Q3 results\n…",
  "json": { "revenue": 1250000, "quarter": "Q3 2026" }
}
```

### 2. Event: Run failed
- Trigger: When a robot run fails. 

#### Payload Schema

| Field        | Type     | Description                                            |
| ------------ | -------- | ------------------------------------------------------ |
| event_type     | string | Type of event            |
| timestamp      | string | ISO timestamp when the webhook was triggered       |
| webhook_id     | string | Unique ID for this webhook                         |
| robotId    | string        | Unique identifier for the robot                        |
| runId      | string        | Unique identifier for the run                          |
| robotName  | string        | Name of the robot                                      |
| status     | string        | Status of the run                  |
| message | string        | Description of the error                               |
| type    | string        | Type/category of error                                 |
| stack   | string      | Stack trace of the error                               |
| metadata   | object      | Optional metadata like browserId, userId, etc.     |


#### Example: Failed Run

```
{
  "event_type": "run_failed",
  "timestamp": "2025-05-29T15:53:15.595Z",
  "webhook_id": "1b480cbd-c43b-4541-a69e-92d82000d992",
  "data": {
    "robotId": "d453def3-800a-4b6c-ba31-854cf8dd8d26",
    "runId": "110c4dae-c39b-4b30-a932-eff1022e4bb0",
    "robotName": "Test Robot",
    "status": "failed",
    "error": {
      "message": "Timeout exceeded while waiting for element",
      "type": "TimeoutError",
      "stack": "TimeoutError: ...\n    at async Page.waitForSelector..."
    },
    "metadata": {
      "browserId": "d27ace57-75cb-441c-8589-8ba34e52f7d1",
      "userId": 108
    }
  }
}
```



## Batch scrape webhooks

:::info Maxun Cloud only
Batch scrape webhooks are available on Maxun Cloud only.
:::

A [batch scrape](/robot/batch-scrape) job started with [`POST /api/v1/batch/scrape`](/api/cloud-api#start-a-batch-scrape) can send its own webhook, set in the request's `webhook` field. It doesn't use the robot webhooks above: it is configured per job and can send every page as soon as it is scraped.

```json
{
  "urls": ["https://example.com/a", "https://example.com/b"],
  "webhook": {
    "url": "https://example.com/hooks/maxun",
    "events": ["page", "completed", "failed"],
    "headers": { "X-Source": "maxun" },
    "metadata": { "batch": "nightly" },
    "secret": "a-long-random-webhook-secret"
  }
}
```

`webhook` can also be just the URL as a string, which sends all four events signed with your API key. See [Start a batch scrape](/api/cloud-api#start-a-batch-scrape) for every field.

### Events

| Event | When | `data` |
|---|---|---|
| `batch_scrape.started` | The job starts running | `[]` |
| `batch_scrape.page` | A URL finishes | The scraped page as a one-item array (with `json`, `warning` and PDF metadata when present, as in [Get a batch scrape](/api/cloud-api#get-a-batch-scrape)), or `[]` with `error` set when the URL failed or was skipped |
| `batch_scrape.completed` | The job finishes | `[]` |
| `batch_scrape.failed` | The job fails (for example credits ran out, or no URL could be scraped) or is cancelled | `[]`, with `error` set (`"Batch scrape was cancelled"` for a cancelled job) |

`started` is sent once per job, and exactly one of `completed` or `failed` is sent at the end. Fetch the full results from [`GET /batch/scrape/{id}`](/api/cloud-api#get-a-batch-scrape).

### Payload

| Field | Type | Description |
|---|---|---|
| `success` | boolean | `false` for `failed` events and for page events with an `error` |
| `type` | string | The event, such as `batch_scrape.page` |
| `id` | string | The batch scrape job ID |
| `webhookId` | string | A unique ID for this delivery (also sent as `X-Maxun-Delivery`) |
| `data` | array | The page for `page` events, otherwise empty |
| `error` | string or null | Why the page or the job failed |
| `metadata` | object | The `webhook.metadata` you sent, or `{}` |

```json
{
  "success": true,
  "type": "batch_scrape.page",
  "id": "7c1f2a9e-…",
  "webhookId": "0b6f6c1e-…",
  "data": [
    {
      "markdown": "# Product 1\n…",
      "metadata": {
        "title": "Product 1",
        "og:title": "Product 1",
        "ogTitle": "Product 1",
        "scrapeId": "5d0b6f4e-2b8a-4c1e-9f3e-1a2b3c4d5e6f",
        "sourceURL": "https://example.com/a",
        "url": "https://example.com/a",
        "finalUrl": "https://example.com/a",
        "statusCode": 200,
        "contentType": "text/html; charset=utf-8",
        "proxyUsed": "basic",
        "cacheState": "miss",
        "creditsUsed": 1,
        "index": 0,
        "scrapedAt": "2026-12-14T12:00:09.412Z"
      }
    }
  ],
  "error": null,
  "metadata": { "batch": "nightly" }
}
```

A page whose payload would be larger than **5MB** is sent with only its `metadata` (and any screenshot URLs) and `contentOmitted: true`. Read its content from [`GET /batch/scrape/{id}`](/api/cloud-api#get-a-batch-scrape):

```json
{
  "success": true,
  "type": "batch_scrape.page",
  "id": "7c1f2a9e-…",
  "webhookId": "5d2a7e90-…",
  "data": [{ "metadata": { "url": "https://example.com/huge", "statusCode": 200, "index": 3 }, "contentOmitted": true }],
  "error": null,
  "metadata": {}
}
```

### Headers

| Header | Value |
|---|---|
| `Content-Type` | `application/json` |
| `User-Agent` | `Maxun-Webhook/1.0` |
| `X-Maxun-Event` | The event, such as `batch_scrape.page` |
| `X-Maxun-Delivery` | The delivery's `webhookId` |
| `X-Maxun-Signature` | `sha256=<hex>`, an HMAC-SHA256 of the raw request body |

Your own `webhook.headers` are sent too. They can't replace the headers above.

### Delivery

- Your server has 15 seconds to answer with a `2xx` status.
- Network errors, `429` and `5xx` answers are retried once, after 3 seconds. Redirects are not followed.
- Webhook failures never affect the job. If you miss an event, read the job with the API.
- The URL must be public: hosts that resolve to private or internal addresses are refused.

### Verifying the signature

`X-Maxun-Signature` is `sha256=` followed by the hex HMAC-SHA256 of the raw request body. The key is the job's `webhook.secret` if you set one, otherwise your account's API key. Compute it over the body exactly as received, before parsing the JSON, and compare in constant time.

<Tabs groupId="lang">
  <TabItem value="node" label="Node.js">

```javascript
import crypto from 'node:crypto';
import express from 'express';

const app = express();
const secret = process.env.MAXUN_WEBHOOK_SECRET; // or your API key if you set no secret

app.post('/hooks/maxun', express.raw({ type: 'application/json' }), (req, res) => {
  const expected = 'sha256=' + crypto.createHmac('sha256', secret).update(req.body).digest('hex');
  const received = req.get('X-Maxun-Signature') || '';

  const valid = received.length === expected.length
    && crypto.timingSafeEqual(Buffer.from(received), Buffer.from(expected));
  if (!valid) return res.status(401).send('Invalid signature');

  const event = JSON.parse(req.body.toString('utf8'));
  if (event.type === 'batch_scrape.page' && event.success) {
    const [page] = event.data;
    console.log(page.metadata.url, page.contentOmitted ? '(content omitted)' : page.markdown?.length);
  }
  res.sendStatus(200);
});

app.listen(3000);
```

  </TabItem>
  <TabItem value="python" label="Python">

```python
import hashlib, hmac, json, os
from flask import Flask, request, abort

app = Flask(__name__)
SECRET = os.environ["MAXUN_WEBHOOK_SECRET"].encode()  # or your API key if you set no secret

@app.post("/hooks/maxun")
def maxun_webhook():
    body = request.get_data()  # raw bytes, before parsing
    expected = "sha256=" + hmac.new(SECRET, body, hashlib.sha256).hexdigest()
    received = request.headers.get("X-Maxun-Signature", "")
    if not hmac.compare_digest(received, expected):
        abort(401)

    event = json.loads(body)
    if event["type"] == "batch_scrape.page" and event["success"]:
        page = event["data"][0]
        print(page["metadata"]["url"], "(content omitted)" if page.get("contentOmitted") else len(page.get("markdown", "")))
    return "", 200
```

  </TabItem>
</Tabs>

Use `X-Maxun-Delivery` to ignore a delivery you have already handled, since a retried delivery has the same ID.
