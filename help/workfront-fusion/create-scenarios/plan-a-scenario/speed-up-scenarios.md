---
title: Speed up scenarios
description: Learn how worker pools, scenario settings, and scenario design affect how quickly scenarios run, and how to speed up, slow down, or control them.
author: Becky
feature: Workfront Fusion
exl-id: d0639d59-091d-42c1-8c9b-3bbc2ce9b7a1
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
---
# Speed up scenarios

Scenarios share a worker pool. Each setting or pattern in this article moves a scenario along one line, from fastest to most controlled. Speed comes from how many workers a scenario can use at once and how long each run holds one.

![Five ways to process 20 messages, from parallel workers to scheduled batches](assets/speed-options-overview.gif)

## Access requirements

+++ Expand to view access requirements for the functionality in this article.

<table style="table-layout:auto">
 <col/>
 <col/>
 <tbody>
  <tr>
   <td role="rowheader">Adobe Workfront package</td>
   <td>
   <p>Any Adobe Workfront Workflow package and any Adobe Workfront Automation and Integration package</p>
   <p>Workfront Ultimate</p>
   <p>Workfront Prime and Select packages, with an additional purchase of Workfront Fusion.</p>
   </td>
  </tr>
  <tr>
   <td role="rowheader">Adobe Workfront licenses</td>
   <td>
   <p>Standard</p>
   <p>Work or higher</p>
   </td>
  </tr>
  <tr>
   <td role="rowheader">Product</td>
   <td>
   <p>If your organization has a Select or Prime Workfront package that does not include Workfront Automation and Integration, your organization must purchase Adobe Workfront Fusion.</p>
   </td>
  </tr>
 </tbody>
</table>

For more detail about the information in this table, see [Access requirements in documentation](/help/workfront-fusion/references/licenses-and-roles/access-level-requirements-in-documentation.md).

+++

## How scenarios share workers

Scenarios are assigned to a worker pool, and their webhooks put messages into the pool's one queue. The pool has dozens of workers, and every free worker takes the next message right away. Messages run in parallel, which is the fastest way to drain a queue.

![Three scenarios put messages into one shared queue while free workers each take the next message](assets/speed-shared-queue-and-workers.gif)

For more information about worker pools, see [Worker pools](/help/workfront-fusion/set-up-and-manage-workfront-fusion/licensing-operations-overview/worker-pools.md).

## Ways to go faster

You can speed up a scenario in the following ways:

* **Use parallel workers:** This is the normal flow, described in [How scenarios share workers](#how-scenarios-share-workers). Every free worker takes the next message.
* **Leave sequential processing off:** A scenario can then use as many workers as are free. For more information, see [Sequential processing](#sequential-processing).
* **Take bigger batches:** Process more messages per call or per run. For more information, see [Batch on a schedule](#batch-on-a-schedule).
* **Remove or shorten sleeps:** Every sleep holds a worker doing nothing. For more information, see [Sleeps](#sleeps).

For more information on how to change scenario settings, see [Configure scenario settings](/help/workfront-fusion/create-scenarios/config-scenarios-settings/configure-scenario-settings.md).

### Batch on a schedule

When an API accepts files in bulks of 5, a scenario scheduled every minute imports 5 files per run. Throughput is the batch size per interval, however large the pile is.

![A scenario runs every minute and imports five files per run](assets/speed-scheduled-batching.gif)

For more information about scheduling, see [Schedule a scenario](/help/workfront-fusion/create-scenarios/config-scenarios-settings/schedule-a-scenario.md).

## Ways to slow down or control a scenario

### Sequential processing

Normally, free workers take messages in parallel. A webhook-based scenario can instead run sequentially. With [!UICONTROL Sequential processing] turned on, the scenario reserves at most one worker, so it works on one message at a time, in order, even when many workers are free. With 1,000 messages queued, the last one waits for the 999 ahead of it.

![A grid of 1,000 dots fills in one by one to show sequential processing](assets/speed-sequential-processing.gif)

For information about the setting, see [Sequential processing](/help/workfront-fusion/create-scenarios/config-scenarios-settings/configure-scenario-settings.md#sequential-processing) in the article Configure scenario settings.

### Sequential batching

A parallel webhook scenario can be too fast for the target system, and a sequential one too slow. Keep [!UICONTROL Sequential processing] turned on, but let each run take a batch from the queue by setting [!UICONTROL Maximum number of cycles]. The scenario still reserves one worker and makes one call at a time, and the batch size sets the speed. The target system never sees more than one call at once.

In the following example, 20 messages take 10 seconds when processed in parallel with 4 calls at once, 16 seconds with sequential batching of 5, and 40 seconds when processed sequentially.

![20 messages processed in parallel, one at a time, and in sequential batches of five](assets/speed-sequential-batching.gif)

For information about the setting, see [Maximum number of cycles](/help/workfront-fusion/create-scenarios/config-scenarios-settings/configure-scenario-settings.md#maximum-number-of-cycles) in the article Configure scenario settings.

### Scheduled runs

Scheduled runs never overlap. If a run is still going when the next tick arrives, that tick is skipped. No new execution starts until the current one completes, and the next run begins at the following tick. One long run costs whole intervals.

![A schedule tick is held back while a long run is still executing](assets/speed-scheduled-runs.gif)

For more information about scheduling, see [Schedule a scenario](/help/workfront-fusion/create-scenarios/config-scenarios-settings/schedule-a-scenario.md).

### Fair queue in a data store

When the target system, such as a DAM, accepts one write at a time, the order of writes is the only way to control speed. First in, first out makes a small project wait behind all of the assets of a large project that arrived first. With a fair order, the two projects take turns.

In the following example, project A has 1,000 assets and project B has 10 assets, with 10 seconds per write. With first in, first out, project B waits about 2.8 hours. With a fair order, project B waits 3 minutes 20 seconds, and project A is delayed by 100 seconds.

![Two bars show the order of DAM writes, first in first out compared with fair order](assets/speed-fair-order.gif)

To create a fair order, put the work in a data store and let one sequential scenario write the item with the lowest rank each time.

![An intake scenario fills a sorted data store, and a dispatcher writes the lowest rank to the DAM](assets/speed-fair-queue-pattern.gif)

The pattern uses two scenarios:

* **Intake scenario:** A fast, sequential scenario that starts with a webhook. It writes one record per asset to the data store. It makes no DAM calls and has no sleeps.
* **Dispatcher scenario:** A scheduled, sequential scenario, and the only scenario that writes to the DAM. In each cycle, it searches pending records sorted by rank and then arrival, with a limit of 1. It marks the record in progress, writes it, and marks it done.

The round is the rank of the record the dispatcher took last. A new project starts from the current round, so it joins the rotation instead of jumping the whole line or trailing behind it. Use the following formula to calculate the rank of each record:

`rank = max(round, project's last rank) + 1`

For more information on how to create a data store, see [Create and manage data stores](/help/workfront-fusion/create-scenarios/map-data/data-stores.md). For more information on how to add, search, and update records in a data store, see [Data store modules](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/data-store-modules.md). For more information on how to schedule the dispatcher scenario, see [Schedule a scenario](/help/workfront-fusion/create-scenarios/config-scenarios-settings/schedule-a-scenario.md).

### Sleeps

Use a sleep only as a last resort. A sleep is paid on every message and holds a worker doing nothing.

In a sequential scenario, there is only one worker, so every sleep delays the whole queue. In the following example, each message takes 2 seconds of work and a sleep adds 3 seconds. With 1 worker, 1,000 messages take 33 minutes without the sleep and 83 minutes with it.

![A sequential scenario with and without a sleep module](assets/speed-sleeps-sequential.gif)

Without sequential processing, the other workers keep going. With the same 4 workers, the queue still clears 2.5 times slower, taking 20 minutes 50 seconds instead of 8 minutes 20 seconds. Each sleeping worker is also unavailable to every other scenario in the pool.

![A scenario using several workers with and without a sleep module](assets/speed-sleeps-not-sequential.gif)

For information about the Sleep module, see [Sleep](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/tools-modules.md#sleep) in the article Tools modules.

## Ways to split work or call other scenarios

### Call a child scenario with HTTP

A parent scenario can call a child scenario with an [!UICONTROL HTTP] module. The child scenario starts with a custom webhook. Whether the parent waits depends on whether the child ends with a [!UICONTROL Webhook response] module:

* **The child has no Webhook response module:** The webhook answers `200 Accepted` at once. The parent scenario continues without a result while the child scenario runs on its own.
* **The child ends with a Webhook response module:** The parent's [!UICONTROL HTTP] module waits and gets the child's result. The parent waits up to 5 minutes. After that, usually because no worker was free, it gets `200 Accepted` and no result.

The wait is the child's queue wait plus the child's run time, up to 5 minutes.

![A parent scenario calls a child scenario with and without a Webhook response module](assets/speed-http-to-child-webhook.gif)

For more information on how to create a custom webhook and add a Webhook response module, see [Webhooks](/help/workfront-fusion/references/apps-and-modules/universal-connectors/webhooks-updated.md). For more information on how to configure the HTTP module, see [HTTP modules](/help/workfront-fusion/references/apps-and-modules/universal-connectors/http-modules.md). For more information on the 5-minute webhook response timeout, see [Fusion performance guardrails](/help/workfront-fusion/references/scenarios/fusion-performance-guardrails.md#webhooks).

### Chain: wait or fire and forget

The [!UICONTROL Chain] connector calls a child scenario. By default, the parent scenario waits and gets the child's output, and the wait does not count toward the parent's 40-minute timeout. With [!UICONTROL Fire and Forget], the parent continues at once, but never learns whether the child ran, succeeded, or failed. [!UICONTROL Fire and Forget] is off by default.

The child scenario must reach the [!UICONTROL Return response to parent] module on every route. Otherwise, the parent waits forever.

In the following example, the parent run takes 30 seconds when it waits for the child and returns the output, and 10 seconds with [!UICONTROL Fire and Forget] and no output.

![A parent scenario waiting for a child scenario compared with fire and forget](assets/speed-chain-connector.gif)

For more information on how chained scenarios work, see [Chain multiple scenarios together](/help/workfront-fusion/create-scenarios/plan-a-scenario/chain-scenarios.md). For more information on how to configure the Chain modules, see [Chain modules](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/chain-modules.md). For more information on scenario timeouts, see [Fusion performance guardrails](/help/workfront-fusion/references/scenarios/fusion-performance-guardrails.md#scenarios).

### Iterator and aggregator

An iterator turns an array into separate bundles. The modules after it run once per bundle, one after another, in the same run on the same worker. An aggregator gathers the bundles back into one, so 8 calls become 1 bulk call or 1 file.

In the following example, 8 items take 16 seconds with a call per item, and 5 seconds with one bulk call.

![Eight items handled with a call per item and with an aggregator and one bulk call](assets/speed-iterator-and-aggregator.gif)

For more information, see [Iterator module](/help/workfront-fusion/references/modules/iterator-module.md) and [Aggregator module](/help/workfront-fusion/references/modules/aggregator-module.md).

### Fan out to child scenarios

An iterator alone handles items one at a time. Instead, send each item to a child scenario, with [!UICONTROL Chain] set to [!UICONTROL Fire and Forget] or with an HTTP call to a webhook. Free workers then run the children in parallel. Waiting for each child makes the process sequential again.

In the following example, 20 items take 10 seconds each. An iterator in one run takes 3 minutes 20 seconds. Fire and forget with 4 free workers takes 51 seconds. Waiting for each child takes 3 minutes 25 seconds.

![20 items handled by an iterator in one run, fanned out to child scenarios, and waiting for each child](assets/speed-fan-out.gif)

For more information on how to configure the Chain and HTTP modules, see [Chain modules](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/chain-modules.md) and [HTTP modules](/help/workfront-fusion/references/apps-and-modules/universal-connectors/http-modules.md).

### Webhook priority

All scenarios in a pool share one queue. When many automations compete for workers, an important message can wait behind others. Give its webhook a higher priority, and free workers take its messages first. A run in progress is not interrupted. You set the priority in the [!UICONTROL Priority] column on the [!UICONTROL Webhooks] page. Team admins, organization admins, and organization owners can change it.

In the following example, one worker is free and 6 messages from webhook A are queued when an important message from webhook B arrives. Each message takes 4 seconds. With the same priority, B waits 23 seconds. With high priority, B waits 3 seconds.

![One worker takes messages from two webhooks with the same priority and with webhook B on high priority](assets/speed-webhook-priority.gif)

For more information on how to set a webhook's priority, see [Set a webhook's priority](/help/workfront-fusion/manage-scenarios/edit-webhooks.md#set-a-webhooks-priority) in the article Edit webhooks.

## Summary of what sets the speed

| Approach | What it does | Speed |
| --- | --- | --- |
| Parallel workers | Scenarios share a worker pool and one queue, and every free worker takes the next message. A sleep keeps a worker busy, so it counts as time per message. | Messages per second ≈ free workers ÷ time per message |
| Sequential processing | Reserves at most one worker, so messages run one at a time, in order. | Messages per second = 1 ÷ (work + sleep) |
| Sequential batching | Keeps one worker and one call at a time, but takes a batch per run. | Messages per second = batch size ÷ time per run |
| Batched schedule | The pile can be any size. Speed is set by how many items one run takes and how often it starts. | Items per minute = batch size ÷ interval |
| Scheduled runs | Runs never overlap. A tick that arrives during a run is skipped. | Only one run at a time |
| Single-threaded target | Order is the only lever. A data store and one sequential dispatcher take the lowest rank first. | rank = max(round, project's last rank) + 1 |
| HTTP to a child webhook | The parent waits for the child's answer, up to 5 minutes, only if the child has a Webhook response module. | Parent wait = child queue wait + child run time, up to 5 minutes |
| Chain | Waiting returns the child's output. Fire and Forget frees the parent at once but hides the child's result. | Parent run = own work + child run (wait) or own work (fire and forget) |
| Iterator and aggregator | An iterator runs the next modules once per item. An aggregator turns many bundles into one call or file. | Calls = items (iterator) or 1 (with aggregator) |
| Fan-out | Hands each item to a child scenario without waiting. | Time ≈ items × time per item ÷ free workers |
| Webhook priority | Higher-priority webhooks are handled first. | Higher priority, taken first |
| Sleeps | Paid on every message, and the worker does nothing. | Time per message = work + sleep |
