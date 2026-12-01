---
title: "Management API overview"
description: "Using the Trigger.dev management API"
url: "https://trigger.dev/docs/management/overview"
last_updated: 2026-11-24
section: "API reference"
group: "API reference"
related:
  - title: "Authentication"
    url: "https://trigger.dev/docs/management/authentication"
    rel: next
  - title: "Multiple SDK clients"
    url: "https://trigger.dev/docs/management/multiple-clients"
    rel: sibling
  - title: "Errors and retries"
    url: "https://trigger.dev/docs/management/errors-and-retries"
    rel: sibling
  - title: "Auto-pagination"
    url: "https://trigger.dev/docs/management/auto-pagination"
    rel: sibling
  - title: "Advanced usage"
    url: "https://trigger.dev/docs/management/advanced-usage"
    rel: sibling
---

# Management API overview

> Using the Trigger.dev management API

## Installation

The management API is available through the same `@trigger.dev/sdk` package used in defining and triggering tasks. If you have already installed the package in your project, you can skip this step.

**npm**

```bash npm
npm i @trigger.dev/sdk@latest
```

**pnpm**

```bash pnpm
pnpm add @trigger.dev/sdk@latest
```

**yarn**

```bash yarn
yarn add @trigger.dev/sdk@latest
```

## Usage

All functionality is provided through the `@trigger.dev/sdk` module. You can import the entire module or individual resources as needed.

```ts
import { configure, runs } from "@trigger.dev/sdk";

configure({
  // this is the default and if the `TRIGGER_SECRET_KEY` environment variable is set, can omit calling configure
  accessToken: process.env["TRIGGER_SECRET_KEY"],
});

async function main() {
  const completedRuns = await runs.list({
    limit: 10,
    status: ["COMPLETED"],
  });
}

main().catch(console.error);
```

### Multiple clients in one process

If a single process needs to talk to more than one Trigger.dev project, environment, or preview branch, use `new TriggerClient({...})` for each target instead of `configure()`. Each instance owns its own auth and config, with no shared global state. See [Multiple SDK clients](https://trigger.dev/docs/management/multiple-clients.md) for the full pattern.

```ts
import { TriggerClient } from "@trigger.dev/sdk";

const prod = new TriggerClient({ accessToken: process.env.TRIGGER_PROD_KEY });
const preview = new TriggerClient({
  accessToken: process.env.TRIGGER_PREVIEW_KEY,
  previewBranch: "signup-flow",
});

const payload = { to: "user@example.com" };
await prod.tasks.trigger("send-email", payload);
await preview.runs.list({ status: ["COMPLETED"] });
```
