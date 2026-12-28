---
id: monitoring
title: "Website Change Monitoring & Alerts"
description: "Track websites over time and get notified when they change. Monitor an entire site, a page, search results or specific data with Extract, Scrape, Crawl and Search robots."
sidebar_label: "Monitoring"
sidebar_position: 6
---

# Monitoring

Monitoring lets you track a website over time and get notified when it changes. You can monitor an entire website, or just a specific part of it. It works with **Extract**, **Scrape**, **Crawl** and **Search** robots, and with **Batch Scrape** on Maxun Cloud, and is available through the no-code dashboard, the SDK, the CLI, and the API.

Every time a monitored robot runs, its output is compared against the previous run, so you can see exactly what's different.

## What can be monitored

What you're monitoring depends on the robot type:

* **Extract** - monitor specific parts of a page: text, lists, or screenshots.
* **Scrape** - monitor the entire page, captured in whichever output formats you've configured, including screenshots.
* **Crawl** - monitor an entire website as it crawls across pages.
* **Search** - monitor the results of a web search (Cloud only, see below).
* **Batch Scrape** - monitor a fixed list of pages in one run (Cloud only, see below).

Screenshot comparison is a **Cloud-only** feature and is not available in the open-source (OSS) version. Crawl monitoring is also **Cloud-only**. All other content formats are supported on both Cloud and OSS.

### Search monitoring

:::info Maxun Cloud only
Search monitoring is available on Maxun Cloud only.
:::

A monitored search robot compares its results with the previous successful run. Results are matched by URL, so a reordering is not a change. The diff shows results that were **added**, **removed** or **changed**: a result changes when its title changes or, in scrape mode, when its page content does. Snippets and positions are ignored, because search engines reword and reshuffle them between identical queries.

### Batch Scrape monitoring

:::info Maxun Cloud only
Batch Scrape monitoring is available on Maxun Cloud only.
:::

Each page in the list is compared with the last time that same page was read successfully. The order pages finish in does not matter.

* A page that could not be read (a timeout, an HTTP error, a bot wall) is listed as **unchecked** with the reason. It is never reported as a change.
* When that page can be read again, it is compared with its last successful read from the last 10 successful runs, so a change made in between is still caught.
* A URL you add to the list is compared from its second successful read onwards.
* Screenshots are not compared.

Monitoring compares runs of the same robot, so schedule the batch or re-run it. Each page that is compared costs 1 credit, on top of the scrape. Unchecked pages and first reads have no monitoring charge.

### Record-level changes

:::info Maxun Cloud only
Record-level changes are available on Maxun Cloud only.
:::

For structured data, monitoring reports which records were **added**, **removed** or **modified**, with the previous and current value of each field that changed. This covers captured text and lists from Extract robots, and the `json` format of Scrape and Batch Scrape robots.

Records are matched by a field that is filled in and unique on every row, such as an ID, SKU, URL, email, name or title. Without one, an edited record shows up as one removed and one added. Two things are left out on purpose:

* If a list was not read to the end, records missing from it are not reported as added or removed. The list is named in `incompleteGroups`.
* `json` results come from an AI model, so they are not compared when the page's own text is unchanged. This check needs `markdown` or `text` among the output formats.

The run diff returns them as `recordDiff`:

```json
{
  "added": 0,
  "removed": 0,
  "modified": 1,
  "changes": [
    {
      "group": "plans",
      "url": "https://example.com/pricing",
      "status": "modified",
      "keyField": "name",
      "key": "Pro",
      "changedFields": ["price"],
      "previous": { "name": "Pro", "price": 49 },
      "current": { "name": "Pro", "price": 59 }
    }
  ],
  "isTruncated": false,
  "incompleteGroups": []
}
```

`changes` holds up to 500 entries. The counts cover all of them.

## Enabling monitoring

You can turn monitoring on in two places:

1. **At creation time** - when creating a robot, check the monitoring checkbox in the creation flow.
2. **From robot settings** - open an existing robot's settings and check **Enable Monitoring**. This is also where you can turn it off.

## Viewing changes

Once monitoring is enabled, changes are shown in the **Runs** tab for each individual run.

When a run contains changes compared to the previous run, a **Changed** button will appear next to that run. Click **Changed** to view exactly what changed between the two runs.

## AI Mode

Instead of just comparing raw output, you can enable AI Mode and describe what you actually care about in plain language. This is useful when you don't want to be notified about every change - only specific ones that matter to you.

For example, instead of monitoring every value on a page, you could prompt:

> "Tell me when births increase to 200 today"

This works across all monitor types (Extract, Scrape, Crawl, Search and Batch Scrape) and uses AI to evaluate each run against your prompt, rather than doing a plain diff.

## Scheduling

Monitored robots can be scheduled to run automatically at whatever interval you need, so you don't have to trigger runs manually to catch changes. See [Scheduling](./robot-schedule) for details on setting up recurring runs.

## Alerts

When monitoring detects a change, you can enable email alerts from the **Monitoring** section in your Robot settings. After enabling monitoring, turn on **Email Alerts** and optionally enter the email address you want to receive alerts at.

If the email field is left empty, alerts will be sent to the email address associated with your account.

Email alerts are a **Cloud-only** feature and are not available in OSS.

## Availability

| Interface           | Supported |
| ------------------- | --------- |
| Dashboard (No-Code) | ✅         |
| SDK                 | ✅         |
| CLI                 | ✅         |
| API                 | ✅         |
