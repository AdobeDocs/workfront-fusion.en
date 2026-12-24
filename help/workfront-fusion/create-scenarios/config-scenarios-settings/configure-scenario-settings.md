---
content-type: reference
title: Configure scenario settings
description: You can configure specific settings for scenarios in the scenario settings panel.
author: Becky
feature: Workfront Fusion
exl-id: 105e3d39-b0ef-4c22-901d-fb4f29e685a9
TQID: 'https://experienceleague.adobe.com/3EtKXHUMeJ7FL9pEJpYVpT59fvnlyeC1BMpMK2KGD6M'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
---
# Configure scenario settings

You can configure specific settings for scenarios in the scenario settings panel. 

>[!NOTE]
>
>Workfront Fusion is transitioning the scenario editor to a new experience. During this transition, both the classic and new experiences are available, and you can switch between them at any time. We recommend using the new experience. For more information, see [New and classic experiences](/help/workfront-fusion/get-started-with-fusion/navigate-fusion/scenario-editor.md#new-and-classic-experiences) in the article Scenario editor.

## Access requirements

+++ Expand to view access requirements for the functionality in this article.

<table style="table-layout:auto">
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Adobe Workfront package</td> 
   <td> <p>Any Adobe Workfront Workflow package and any Adobe Workfront Automation and Integration package</p><p>Workfront Ultimate</p><p>Workfront Prime and Select packages, with an additional purchase of Workfront Fusion.</p> </td> 
  </tr> 
  <tr data-mc-conditions=""> 
   <td role="rowheader">Adobe Workfront licenses</td> 
   <td> <p>Standard</p><p>Work or higher</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Product</td> 
   <td>
   <p>If your organization has a Select or Prime Workfront package that does not include Workfront Automation and Integration, your organization must purchase Adobe Workfront Fusion.</li></ul>
   </td> 
  </tr>
 </tbody> 
</table>

For more detail about the information in this table, see [Access requirements in documentation](/help/workfront-fusion/references/licenses-and-roles/access-level-requirements-in-documentation.md).

+++

## Open the scenario settings

* [Open the scenario settings in the new experience (Recommended)](#open-the-scenario-settings-in-the-new-experience-recommended)
* [Open the scenario settings in the classic experience](#open-the-scenario-settings-in-the-classic-experience)

### Open the scenario settings in the new experience (Recommended)

1. Click **Scenarios** in the left panel.
1. Find the scenario you want, then click the name.
1. Click anywhere on the scenario to enter the scenario editor.
1. Click the **Scenario settings** icon ![Scenario settings icon](/help/workfront-fusion/get-started-with-fusion/navigate-fusion/assets/scenario-settings-icon-new.png) in the Controls area.

   You may need to click the three-dot icon in the Controls area first to view it.

   In the [!UICONTROL Scenario settings] panel that displays, you can configure various advanced settings for the scenario.
1. Enable or disable the Scenario settings as needed. See [Scenario settings options](#scenario-settings-options) below.

### Open the scenario settings in the classic experience

1. Click **Scenarios** in the left panel.
1. Find the scenario you want, then click the name.
1. Click anywhere on the scenario to enter the scenario editor.
1. Click the gear icon near the lower-left corner of the page.

   ![Scenario settings](assets/scenario-settings-350x221.png)

   In the [!UICONTROL Scenario settings] panel that displays, you can configure various advanced settings for the scenario.
1. Enable or disable the Scenario settings as needed. See [Scenario settings options](#scenario-settings-options) below.

## Scenario settings options

### Description

Here, you can enter a description for the scenario, which will appear in the Scenarios list. Descriptions are limited to 240 characters.

Click **[!UICONTROL Describe with AI]** to have AI generate a description of the scenario for you automatically, based on the scenario's modules and configuration.

### [!UICONTROL Sequential processing]

This option forces all executions to happen in order and is primarily relevant for Webhooks and for Incomplete Executions.

When sequential processing is enabled, parallel executions of the scenario are disabled.

**Instant Webhooks**: If a webhook trigger is configured as `instant` and "Sequential processing" is enabled, then all instant webhook payloads will be queued and processed in the order that they arrive. This can be useful when processing events from external systems in an exact order.

>[!NOTE]
>
>There will be automatic processing delays as each payload is processed before the next is started.

Sequential processing limits a scenario to one worker at a time, which can slow it down. For more information, see [Sequential processing](/help/workfront-fusion/create-scenarios/plan-a-scenario/speed-up-scenarios.md#sequential-processing) in the article Speed up scenarios.

**Incomplete Executions**: If "Incomplete Executions" is also enabled, if an error occurs during the execution of a scenario, the scenario is paused. One of the following then occurs:

* If the Sequential processing option is **enabled**, Workfront Fusion stops processing the pre-existing sequence until all incomplete executions are resolved.
* If the Sequential processing option is **disabled**, the scenario continues to run according to its schedule, accompanied by repeated attempts to rerun the incomplete executions.

   For more information on incomplete executions, see [View and resolve incomplete executions](/help/workfront-fusion/manage-scenarios/view-and-resolve-incomplete-executions.md).

   >[!NOTE]
   >
   >Sequential processing may cause a delay in the execution of a scenario. If there are incomplete executions still in the queue when an instant scenario triggers or a scheduled scenario is set to execute, that scenario will execute after all of the executions before it in the queue are complete.
   >
   >If the use case for your scenarios does not require sequential processing, we recommend disabling the sequential processing option.

   For more information on scheduling, see [Schedule a scenario](/help/workfront-fusion/create-scenarios/config-scenarios-settings/schedule-a-scenario.md).

### Data is confidential

Once a scenario has been executed, you can by default display information about which data was processed by modules in the scenario. If you do not want this information to be stored, enable the [!UICONTROL Data is confidential] option.

>[!IMPORTANT]
>
>If you enable this option, it may be difficult to solve errors that may occur during the execution of a scenario.

### [!UICONTROL Allow storing of incomplete executions]

This option determines how Adobe Workfront Fusion proceeds if an error occurs during the execution of a scenario. With this option enabled, the scenario is paused and moved to the incomplete execustion folder. This gives you the possibility to fix the issue and continue executing from where the scenario was stopped. If this option is disabled, the scenario run stops and a rollback phase is started.

For more information on incomplete executions, see [View and resolve incomplete executions](/help/workfront-fusion/manage-scenarios/view-and-resolve-incomplete-executions.md).

### Enable data loss

This option has to do with enabling data loss if Workfront Fusion fails to save a bundle to the queue of incomplete executions (for example, due to a lack of free space). With this option enabled, the data is lost in order to prevent interruptions in the overall scenario execution. This is useful for scenarios where the highest priority is continuous execution and the incoming erroneous data is not that important.

Beyond that, when executing a scenario, a module can sometimes encounter a file that is larger than the maximum allowed size. In this case, Workfront Fusion proceeds in accordance with the setting of the [!UICONTROL Enable data loss] option and a warning message is shown.

For more information on incomplete executions, see [View and resolve incomplete executions](/help/workfront-fusion/manage-scenarios/view-and-resolve-incomplete-executions.md).

For more information about maximum file size, see [Fusion performance guardrails](/help/workfront-fusion/references/scenarios/fusion-performance-guardrails.md#files).

For more information on warnings, see [Error types](/help/workfront-fusion/references/errors/error-processing.md).

### [!UICONTROL Auto commit]

The [!UICONTROL Auto commit] setting applies to transactions and defines how a scenario is processed. This setting is on by default for new scenarios.

* **On:** The commit phase for each module starts immediately after that module's operation phase is complete. Data is committed right away and cannot be restored if an error occurs.
* **Off:** No commit occurs until the operation phase is complete for all modules in the scenario.

Not every module supports transactionality. Transactions are supported only by modules marked with the tag "ACID".

Turn off [!UICONTROL Auto commit] when you need all modules to succeed before any changes are committed. For example, turn it off when a failure in a later module should roll back the changes made by earlier modules.

For information about how commit settings affect failed runs, see [[!UICONTROL Commit trigger last]](#commit-trigger-last) and [[!UICONTROL Allow storing of incomplete executions]](#allow-storing-of-incomplete-executions).

### [!UICONTROL Commit trigger last]

The [!UICONTROL Commit trigger last] setting controls when the trigger module commits. This setting is on by default for new scenarios.

* **On:** The trigger commits only after the rest of the scenario run succeeds. If a module fails, the trigger does not commit, so the failed item is picked up again on the next run.
* **Off:** The trigger commits earlier in the run. An item that fails later in the run might be skipped without notice.

Leave [!UICONTROL Commit trigger last] on unless you have a specific reason to turn it off. For example, turn it off when reprocessing a failed item would cause duplicate side effects.

### Maximum number of cycles

>[!NOTE]
>
>You must enable the **Show advanced settings** checkbox to see this option.


Setting more cycles can be useful when you want to prevent connection interruption to a third-party service and assure that all records are processed within the one scenario run.

* If the scenario starts with a polling trigger, the setting defines the maximum number of cycles allowed during the scenario execution.

   For more information on polling triggers, see [Polling triggers](/help/workfront-fusion/get-started-with-fusion/understand-fusion/module-overview.md#polling-triggers) in the article Module overview.

* If the scenario starts with an instant trigger, the setting is ignored and all the pending events are processed during a single scenario execution, one event per one cycle.

   For more information on instant triggers, see [Instant triggers](/help/workfront-fusion/get-started-with-fusion/understand-fusion/module-overview.md#instant-triggers) in the article Module overview.

* If the scenario does not start with a trigger (instant/polling), the specified maximum number of cycles is always performed.

>[!BEGINSHADEBOX]

**Examples:**  Workfront > [!UICONTROL Watch record] watches for new issues that come in, and Workfront >[!UICONTROL Convert object] converts the new request into a project and assigns it the appropriate template.

![Scenario settings](assets/new-scenario-settings-ex-1.png)

A [!UICONTROL more cycles] setting is applied only when you schedule your scenario execution. When you use the [!UICONTROL Run once] button, cycle settings are taken into account.

#### Max number of cycles is set to 1 (default)

![Maximum number of cycles](assets/new-max-number-cycles.png)

The Max number of cycles in the Workfront > Watch records module is set to `10`.
If 100 requests are submitted to Workfront, and the Max number of cycles field is set to 10, then 90 files are left unprocessed after one scenario run. The next 10 files are processed in the next scheduled scenario execution.

#### Max number of cycles is set to 10

The Max number of cycles in the Workfront > Watch records module is set to `10`.

If 100 files are added to the Dropbox folder and the Max number of cycles option is set to 10, then 10 files are processed during the first cycle, the next 10 files in the second cycle, the next 10 files in the third cycle and so on, until all files are processed.

All files are processed within 1 scenario run.

You can see the already-run cycles in the History area of the Scenario Details page.

For more information about this page, see [Scenario details](/help/workfront-fusion/get-started-with-fusion/navigate-fusion/scenario-details.md).

>[!ENDSHADEBOX]

For information on using Maximum number of cycles with sequential processing to control how quickly a scenario runs, see [Sequential batching](/help/workfront-fusion/create-scenarios/plan-a-scenario/speed-up-scenarios.md#sequential-batching) in the article Speed up scenarios.

### Number of consecutive errors

Defines the maximum number of consecutive execution attempts before the execution of a scenario is deactivated (excluding `DataError`, `DuplicateDataError`, `ModuleTimeoutError`, and `ConnectionError`).

For more information on errors, see [Error types](/help/workfront-fusion/references/errors/error-processing.md).

>[!NOTE]
>
>If a scenario starts with an instant trigger, the setting is ignored and the scenario is deactivated immediately once the first error has occurred.

### Notify on warning / Notify on error / Notify when scenario is disabled

>[!NOTE]
>
>These scenario-level notification checkboxes are not available in Scenario settings in the new Scenario Designer. Manage notification settings at the team level instead.

To set a scenario-level override for a notification type, check or uncheck the box next to the notification type. 

For information on notification settings, including scenario-level overrides, see [Set notification options](/help/workfront-fusion/set-up-and-manage-workfront-fusion/set-up-and-manage-orgs-and-teams/set-up-orgs-teams-and-users/set-team-notification-options.md).

### Temporary debug logs

>[!NOTE]
>
>* Temporary debug logs are available only in the new scenario designer, and only if the feature is enabled for your organization. 
>* Changing the setting requires permission to edit the scenario.

Request and response details are not kept for every scheduled or triggered run, because they take a lot of storage. Run once always keeps them.

To collect request and response details for the scenario's regular runs, choose how long to collect them:

* For the next 1 hour
* For the next 1 day
* For the next run
* For the next 10 runs

The change applies right away. You do not need to save the scenario.

While temporary debug logs are on, the setting shows when they stay on until, or how many runs are left. To stop collecting request and response details before then, click **Turn off**.

Debug logs switch off automatically when the time or the number of runs is used up. Every run counts, including scheduled runs that find no new data.

>[!NOTE]
>
>Temporary debug logs are available only in the new experience, and only if the feature is enabled for your organization. To change this setting, you must have permission to edit the scenario.

<!-- BECKY CHECK ME: section added from the 10/23/26 release notes. Confirm the exact option labels, where the setting sits in the panel (I placed it before Worker pool), and the access requirement wording. Add a screenshot. -->

### Worker pool

>[!NOTE]
>
>This setting is visible only if the following two conditions are met:
>
>* You are an organization admin or owner
>* More than one worker pool is associated with your organization

This setting assigns the scenario to a specific worker pool associated with your organization, allowing you to dedicate resources to high priority scenarios.

<!--

>[!NOTE]
>
>Organizations can request provisioning of one additional worker pool (for a total of 2).

-->
