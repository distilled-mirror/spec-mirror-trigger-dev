---
title: "Auto-pagination"
description: "Using auto-pagination with the Trigger.dev management API"
url: "https://trigger.dev/docs/management/auto-pagination"
last_updated: 2026-10-08
section: "API reference"
group: "API reference"
related:
  - title: "Errors and retries"
    url: "https://trigger.dev/docs/management/errors-and-retries"
    rel: previous
  - title: "Advanced usage"
    url: "https://trigger.dev/docs/management/advanced-usage"
    rel: next
  - title: "Management API overview"
    url: "https://trigger.dev/docs/management/overview"
    rel: sibling
  - title: "Authentication"
    url: "https://trigger.dev/docs/management/authentication"
    rel: sibling
  - title: "Multiple SDK clients"
    url: "https://trigger.dev/docs/management/multiple-clients"
    rel: sibling
---

# Auto-pagination

> Using auto-pagination with the Trigger.dev management API

Paginated list methods in the management API (`runs`, `schedules`, `queues`, `deployments`, and others) support auto-pagination.
You can use `for await … of` syntax to iterate through items across all pages:

```ts
import { runs } from "@trigger.dev/sdk";

async function fetchAllRuns() {
  const allRuns = [];

  for await (const run of runs.list({ limit: 10 })) {
    allRuns.push(run);
  }

  return allRuns;
}
```

You can also use helpers on the return value from any `list` method to get the next/previous page of results:

```ts
import { runs } from "@trigger.dev/sdk";

async function main() {
  let page = await runs.list({ limit: 10 });

  for (const run of page.data) {
    console.log(run);
  }

  while (page.hasNextPage()) {
    page = await page.getNextPage();
    // ... do something with the next page
  }
}
```
