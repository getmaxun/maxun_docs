---
id: recipes
title: "Recipes: Ready-Made Website Monitors"
description: "Watch vendor terms and subprocessors, competitor pricing pages, or careers pages with a ready-made recipe. Get verified changes over the API, SDK or MCP."
sidebar_label: "Recipes"
sidebar_position: 7
---

# Recipes

:::info Maxun Cloud only
Recipes are available on Maxun Cloud only, on paid plans.
:::

A recipe is a ready-made monitor for one use case. You give it pages to watch. It reads them on a schedule, checks what it read against the page, and tells you what changed.

| Recipe | ID | What it reports |
|---|---|---|
| Vendor Terms Watch | `vendor-terms-watch` | New and removed subprocessors, changed purposes and regions, and changed wording in terms, DPAs and privacy policies |
| SaaS Pricing Watch | `saas-pricing-watch` | New and removed plans, and changed prices, units and limits |
| Hiring Signals | `hiring-signals` | Jobs opened and closed on a company's careers page |

Recipes don't use selectors, so a redesigned page usually keeps working.

## Start a recipe

In the dashboard, open **Recipes**, pick one and add your pages. The job's page shows its changes, the state of each page and the current data.

Or use the API:

```bash
curl -X POST https://app.maxun.dev/api/v1/recipes/saas-pricing-watch/jobs \
  -H "x-api-key: YOUR_API_KEY" -H "Content-Type: application/json" \
  -d '{
    "targets": [{ "name": "Linear", "url": "https://linear.app/pricing" }],
    "alertsEnabled": true
  }'
```

```javascript
const job = await maxun.recipes.create('saas-pricing-watch', {
  targets: [{ name: 'Linear', url: 'https://linear.app/pricing' }],
  alertsEnabled: true,
});
await maxun.recipes.run(job.id); // or wait for the schedule
```

```python
job = await maxun.recipes.create(
    "saas-pricing-watch",
    targets=[{"name": "Linear", "url": "https://linear.app/pricing"}],
    alerts_enabled=True,
)
await maxun.recipes.run(job["id"])  # or wait for the schedule
```

You can also ask an AI client to do it through [MCP](/mcp/tools#recipe-tools).

| Field | Description |
|---|---|
| `targets` | Up to 100 pages, each with a `url` and optionally a `name` and a `kind` |
| `useSeedTargets` | Also watch the recipe's own starter list |
| `schedule` | Daily by default. Send your own, or `null` for none |
| `alertsEnabled`, `alertEmail` | Email you when something changed, or when a page can no longer be checked |
| `objectionDays` | Vendor Terms Watch only. Days your contracts give you to object. Adds `objectionDue` to each change |

In Vendor Terms Watch, `kind` is `subprocessors` (default), `dpa`, `terms` or `privacy`.

A recipe job is a batch scrape job. It shows up with your other robots, counts toward your robot limit, and costs the same credits as scraping its pages. Change its schedule, add webhooks or delete it like any other robot.

## Change a recipe

```bash
curl -X PATCH https://app.maxun.dev/api/v1/recipe-jobs/JOB_ID \
  -H "x-api-key: YOUR_API_KEY" -H "Content-Type: application/json" \
  -d '{ "targets": [{ "url": "https://linear.app/pricing" }, { "url": "https://www.notion.com/pricing" }] }'
```

You can send `name`, `targets`, `alertsEnabled`, `alertEmail` and `objectionDays`. Fields you leave out keep their value. `targets` replaces the whole list. Pages that stay keep their history, but a page whose `kind` changes starts again from a new baseline.

## Read the changes

The first good read of a page is its baseline. Later runs are compared with it.

`GET /api/v1/recipe-jobs/{id}/changes` returns the changes, newest first. Add `format=markdown` or `format=csv` for a file you can share, `since` for a date, and `verified=true` for verified changes only.

```json
{
  "target": "Linear",
  "sourceUrl": "https://linear.app/pricing",
  "observedAt": "2026-01-14T06:12:09.000Z",
  "status": "modified",
  "changedFields": ["price"],
  "previous": { "plan": "Pro", "price": 49, "currency": "USD", "interval": "month" },
  "current": { "plan": "Pro", "price": 59, "currency": "USD", "interval": "month" },
  "isVerified": true,
  "evidence": "Pro $59 per month"
}
```

* `isVerified` is `true` when the page's own text proves the change. Only verified changes are emailed.
* Something that disappears is reported after two good reads in a row without it, so one bad read is not a false alarm.
* If a page shows only the first part of a list, items missing from it are not reported as removed.

`objectionDue` counts from the day we first saw the change, not from the vendor's notice. Check it against your contract.

`GET /api/v1/recipe-jobs/{id}/records` returns the current records of every page.

## Know what was not checked

`GET /api/v1/recipe-jobs/{id}` shows the state of each page:

| Status | Meaning |
|---|---|
| `pending` | Not checked yet |
| `healthy` | Read and passed every check |
| `repaired` | The first read failed the checks and a second one passed |
| `degraded` | Read, but the data did not pass the checks |
| `blocked` | The site refused the visit |

`isStale` is `true` when a page had no good check within its schedule. A blocked, degraded or stale page is not "unchanged": we don't know. Its last good records stay available with their `lastValidatedAt` time.
