---
id: runs
title: "Robot Runs: Manual, Scheduled & API"
description: "A run is one execution of a Maxun robot. Trigger runs manually, on a schedule or via API, SDK, CLI and MCP, then view and export the results."
sidebar_label: "Runs"
sidebar_position: 4
---

# Runs

Runs are the core functionality of Maxun robots. Each run represents a complete cycle where the robot performs its tasks based on the configuration and training provided by the user at the time of robot creation. A successful run contains all the extracted data, fulfilling the primary objective of the robot.

## Execution Options

Robot runs can be initiated in three different ways:

**1. Manual Runs**: Users can run a robot directly from Maxun dashboard.

**2. Scheduled Runs**: Automate runs by scheduling them to execute at specific times or intervals. 

**3. API Runs**: Trigger runs programmatically via API calls, enabling integration with external systems.

## Ways to Run a Robot

| Where | How |
|---|---|
| Dashboard | Click **Run** on any robot |
| Schedule | Set an interval in the robot's [schedule settings](/robot-schedule) |
| REST API | `POST /api/v1/robots/{id}/runs` ([Cloud API](/api/cloud-api#runs)) |
| Node.js SDK | `const result = await robot.run();` ([Robot Management](/sdk/node-sdk/sdk-robot)) |
| Python SDK | `result = await robot.run()` ([Robot Management](/sdk/python-sdk/sdk-robot)) |
| CLI | `maxun run <robot-id>` ([Running Robots](/cli/cli-run)) |
| MCP | Ask your AI client to run a robot with the `maxun_run_robot` tool ([MCP Tools](/mcp/tools)) |

## Viewing and Exporting Results

Every run is saved with its extracted data. From the dashboard you can view a run's output and export it as CSV or JSON. You can also send results automatically to [webhooks](/api/webhooks), [Google Sheets](/integrations/gsheet), [Airtable](/integrations/airtable) or [n8n](/integrations/n8n).

To get alerts when the data changes between runs, turn on [Monitoring](/monitoring).

## Run-time Formats

:::info Maxun Cloud only
Adding formats when starting a run is available on Maxun Cloud only.
:::

Formats you pass when starting a run (`formats` in the API, SDK and MCP) are **added** to the formats the robot is saved with, so one run can ask for more than the robot stores. This applies to scrape robots and to the `outputFormats` of crawl and search robots.

With `json` you can also pass `jsonOptions` (`json_options` in Python and MCP). It **replaces** the robot's own [JSON options](/robot/json-extraction) for that run only.

## Notices and Truncation

:::info Maxun Cloud only
Extraction notices and the truncation warning are available on Maxun Cloud only.
:::

Every run reports why each list, crawl, search or scrape step stopped, in `notices`, and sets `isTruncated` to `true` when one of them stopped before the source was exhausted for a reason other than your own limit. In the dashboard, a truncated run shows a warning banner above its results.

```json
{
  "isTruncated": true,
  "notices": [
    { "action": "crawl", "stopReason": "time_limit", "truncated": true, "itemsCollected": 212 }
  ]
}
```

Each notice has `action` (`scrapeList`, `crawl`, `search` or `scrape`), `stopReason`, `truncated`, `itemsCollected`, and optionally `listKey`, `detail` and `errorCode`.

| `stopReason` | Meaning |
|---|---|
| `limit_reached` | Your item or page limit was reached |
| `no_more_pages` | The source had nothing more |
| `max_iterations` | The pagination step limit was reached |
| `time_limit` | The extraction ran out of time |
| `no_progress` | Pagination stopped finding new items |
| `error` | An error stopped the step, or items did not match your [JSON Schema](/robot/agent#json-schema) |
| `page_limit_default_applied` | A crawl had no valid page limit, so the default of 50 pages was used |
| `http_error` | A page answered with an HTTP status of 400 or above (`detail` names the status and URL); its content is still returned |
| `context_truncated` | A document or page was too long for the AI and was shortened |
| `json_extraction_failed` | The [`json` format](/robot/json-extraction) returned no result for some pages (`json` is `null`, no JSON credits charged) |
| `pdf_truncated` | A [PDF](/robot/pdf-parsing) was longer than `maxPdfPages` or the OCR limit, so only its first pages were parsed |

## Run Errors and Retries

:::info Maxun Cloud only
Error codes and automatic retries are available on Maxun Cloud only.
:::

A failed run has an `error` message and an `errorCode` that says why it failed (the SDK routes return `error` as `{ code, message }`):

| `errorCode` | Meaning |
|---|---|
| `blocked` | The site blocked the run (bot protection, access denied, rate limiting) |
| `captcha` | A CAPTCHA could not be solved |
| `timeout` | The page or run timed out |
| `dns` | The site's address could not be resolved |
| `navigation` | The page could not be opened |
| `http_error` | The page answered with an HTTP error status |
| `credits` | The account ran out of credits |
| `aborted` | The run was cancelled |
| `internal` | A problem on Maxun's side |

Runs that fail with `timeout`, `navigation` or `dns` are retried **once** automatically. A retry happens only when the failed attempt extracted nothing and used no credits, so you are never charged twice, and cancelled runs are never retried. Webhooks and alerts fire once, for the final result.

Pages that answer `429` or `5xx` are also retried up to two times during the run, honouring `Retry-After`. Scrape, crawl and search pages report their `statusCode`, `finalUrl`, `title`, `description` and `language` in `metadata`.