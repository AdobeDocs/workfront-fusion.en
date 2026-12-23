---
title: View the Insights dashboard for an organization
description: Fusion administrators can view a dashboard that shows execution metrics for an organization.
author: Becky
feature: Workfront Fusion
exl-id: 8f80f86a-69e5-48a1-9812-87322a4959a6
TQID: 'https://experienceleague.adobe.com/tBZCbpImQxY42gOE8e04aQwCJC8EKgrDTIAt6Sw1KaU'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
---
# View the Insights dashboard for an organization

The Fusion Insights Dashboard allows you to quickly see which scenarios are running the most, where delays are occurring, and how effectively your worker pools are operating. This provides real-time visibility into execution volumes, queue depth, pool utilization, and scenario-level performance.

Insights is the default landing page for Workfront Fusion. When you open Workfront Fusion, you land on Insights. You can still reach every other area from the left navigation.

<!-- BECKY CHECK ME: The request says Insights is the landing page for all Fusion users. The Access requirements table below says you must be a Workfront Fusion administrator for your organization. Confirm what access requirements should say now, and confirm that the widgets and the Performance widget access rules in this article are unchanged for users who are not administrators. -->

## Access requirements

+++ Expand to view access requirements for the functionality in this article.

<table style="table-layout:auto">
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Adobe Workfront package</td> 
   <td> <p>Adobe Workfront Workflow Ultimate and Adobe Workfront Automation and Integration Ultimate</p><p>Workfront Ultimate</p></td> 
  </tr> 
  <tr data-mc-conditions=""> 
   <td role="rowheader">Adobe Workfront licenses</td> 
   <td> <p>Standard</p></td> 
  </tr> 
  <tr data-mc-conditions=""> 
   <td role="rowheader">Access level configurations</td> 
   <td> 
     <p>You must be a Workfront Fusion administrator for your organization.</p>
   </td> 
  </tr> 
 </tbody> 
</table>

For more detail about the information in this table, see [Access requirements in documentation](/help/workfront-fusion/references/licenses-and-roles/access-level-requirements-in-documentation.md).

+++

## Insights dashboard components

>[!NOTE]
>
>Metrics are shown by worker pool. To view a different worker pool, click the Pool field near the upper-left corner of the dashboard, then select the pool you want to view metrics for.

<!--

>[!NOTE]
>
>Organizations can request provisioning for one additional worker pool (for a total of 2).

-->

In the Fusion Insights dashboard, you can see metrics in the following areas.

### Failed executions logs

* **Failed Executions Logs**
   This table lists every failed or warning scenario execution across your organization, so you can find and troubleshoot problem runs without leaving the dashboard.

### Operations

* **Organization Operations**
   This chart allows you to view the number of operations used in your organization. You can select specific teams or scenarios, and view operations in the last week, month, or year. 
* **Operations by Connector**
   This donut chart shows which connectors run most of your organization's operations  in the last week, month, or year. The top eight connectors are listed individually, and the rest are grouped as **Other**.

   To see details for a connector, hover over its section of the chart. A window shows the connector's name, the number of operations, and its share of the total operations.
* **Operations by Team**
   This ranked list shows the teams that ran the most operations  in the last week, month, or year, with each team's share of the total. To filter the other widgets by a team, including the **Webhook queues** widget, click the team.
* **Top scenarios by operations**
   This chart allows you to view which scenarios are using the most operations. You can select specific teams, or view data for the last day, week, or month.
* **Data store storage**
   This widget shows how full your team's data stores are, so you can spot a store that is about to run out of space.

   * The widget lists the selected team's data stores, largest first, with empty ones last. Each row shows the store name. To open the store, click the name.
   * Each bar shows how much of the store's own capacity is used, labeled `size / max size`. The color of the bar shows how full the store is:

     * Blue: The store is at a normal level.
     * Orange, with a **[!UICONTROL High]** badge: The store is at 50% or more of its capacity.
     * Red, with a **[!UICONTROL Near limit]** badge: The store is at 80% or more of its capacity.

   * The top-right corner of the widget shows how much storage the team has allocated across all its data stores, compared with the team's storage limit. For example, "70 MB of 500 MB allocated". If the team has no limit, the widget shows only the amount allocated, for example "70 MB allocated".
   * The widget shows the data stores for one team at a time. To choose the team, use the team picker in the Resources header. When you click a team in the **Operations by Team** widget, that team is also selected in this widget.
   * The list loads more data stores as you scroll. If the team has no data stores, the widget displays "No data stores yet". If the widget cannot load, it displays "Couldn't load data store storage". To update the widget, click **[!UICONTROL Refresh]**.

   <!-- BECKY CHECK ME: The request refers to "the team picker in the Resources header", but this article does not describe a Resources section or header. Confirm the exact name and location of that header and picker in the live UI. Also confirm whether the Refresh button in the request is the widget's own Refresh button or the page-level Refresh button described under "Refresh the Insights dashboard", and whether "the top-right corner" is the top-right corner of the widget. -->

>[!NOTE]
>
>The timeframe selected at the top of the Operations sections applies to all the metrics in that section.

### Resources

>[!NOTE]
>
>The widget shows the webhooks for one team at a time. To choose the team, use the team picker in the Resources header. When you click a team in the **Operations by Team** widget, that team is also selected in this widget.

* **Webhook queues**
   This widget shows which of your webhooks have events waiting to be processed, so you can spot a backlog before events are delayed or lost.

   * The widget lists only webhooks that have a queue, largest first. Each row shows the scenario name, with the webhook name underneath. To open the scenario or webhook, click the name.
   * Each bar shows the queue's share of your organization's limit, labeled `queued / limit – percent`. The color of the bar shows how full the queue is:

     * Blue: The queue is at a normal level.
     * Orange, with a **[!UICONTROL High]** badge: The queue is at 50% or more of the limit.
     * Red, with a **[!UICONTROL Near limit]** badge: The queue is at 80% or more of the limit.

   * A **[!UICONTROL Disabled]** badge means events are waiting, but nothing is processing them.
   * The list loads more webhooks as you scroll. If no events are waiting, the widget displays "No queued events". If the widget cannot load, it displays "Couldn't load webhook queues".

<!--

* **Executions waiting to be processed**
   This chart shows the number of executions waiting to be processed (also known as the execution backlog) at a given point in time. 

   A high number of executions waiting to be processed may affect performance in your Fusion instance. You will receive a notification if your execution backlog reaches 5000 executions. We recommend identifying responsible scenarios and modifying or disabling them. If the high execution backlog persists, the Fusion team will protect the performance of your Fusion instance by disabling the responsible scenarios.
* **Pool Utilization**
   This chart shows worker pool utilization over time. If this chart routinely shows worker pool utilization, you may want to assign some scenarios to another pool.

   If a pool is nearing 100% utilization, other resources that use the same pool may be delayed or disrupted. If this occurs, we recommend reassigning a high-usage scenario to another worker pool, or modifying existing scenarios to be less resource intensive.
* **Executions per scenario**
   This chart displays executions per scenario. Different colors represent different scenarios. When you hover over the chart, a window appears that shows which color is which scenario.

   You can use this chart to identify which scenarios may be causing an execution backlog or high worker pool utilization. 
* **Duration of executions**
   This chart displays executions per scenario. Different colors represent different scenarios. When you hover over the chart, a window appears that shows which color is which scenario.

   You can use this chart to identify scenarios that are taking longer than usual, including those affected by issues with a connected app or service.

-->

## View the Fusion Insights Dashboard

You can open the Fusion Insights Dashboard from the left navigation to view execution metrics for your entire organization, or open it from a scenario to see the **[!UICONTROL Organization Operations]** widget already filtered to that scenario and its team.

### View the Fusion Insights Dashboard for the entire organization

1. In Fusion, click **Insights** in the left navigation.
  
   The Dashboard opens. Insights also opens automatically when you open Workfront Fusion.

1. To view data for a specific point in time, hover over a dashboard and adjust your cursor to be over the point in time you want to view.

   A line appears over that point in time on all the graphs, and a window showing data for that time appears on each graph.
1. To view data for a specific scenario in the Executions per scenario chart or the Duration of executions chart, click on a bar of the color for the scenario you want to view data for. To return to the view showing all scenarios, click on the graph again.
1. To go to a specific scenario shown in the Executions per scenario chart or the Duration of executions chart, right click on a bar of the color for the scenario, and select **Open scenario in new tab**.
1. To expand a chart, click the **Expand** icon ![Expand icon](assets/expand-icon.png) at the upper-right corner of that chart.
1. To change the time range of the dashboard, the Time Range field in the upper-right corner of the dashboard, then select a new time frame. The longest available time frame is 24 hours, and the shortest is 15 minutes.
1. To refresh the charts, click the Refresh icon near the upper-right corner of the dashboard.
1. To view a different worker pool, click the Pool field near the upper-left corner of the dashboard, then select the pool you want to view.

### Open the Insights dashboard from a scenario

You can open the Insights dashboard with the **[!UICONTROL Organization Operations]** widget filtered to a specific scenario and team.

To go to the Insights page from a scenario:

1. Open the scenario detail page:

   1. Click the **[!UICONTROL Scenario]** tab in the left panel, then click a scenario you would like details on.

      Or

      If you are working on the scenario in the scenario editor, click the left arrow ![Exit editing arrow](assets/exit-editing-arrow.png) near the upper-left corner of the window.
1. Click the **Reports** tab near the top of the page.

   The **[!UICONTROL Organization Operations]** widget opens filtered to that scenario and team, and the page scrolls to the widget.
   If you have removed the widget from the page, a warning with an **[!UICONTROL Add widget]** button appears instead.

## Customize the Insights dashboard

You can choose which widgets appear on the Insights dashboard, and in what order.

### Add, remove, or reorder widgets

1. In the left navigation, click **Insights** ![Insights icon](assets/insights-icon.png).
1. Click **[!UICONTROL Customize]** in the Insights header.

   A side panel opens. It lists every widget as a card that shows a preview, the widget name, and a description.

1. To show or hide a widget, click its card, or click the **[!UICONTROL Add widget]** or **[!UICONTROL Remove widget]** button on the card.

   Widgets that are shown have a checkmark.
1. To reorder widgets, drag a widget card to a new position in the panel.

   A dashed placeholder and a drop bar show where the card will land.

Widgets that are added in later releases appear in the panel automatically.

If you remove all of the widgets, the page displays a "No widgets on this page" message.

### Change the background

The top of the Insights dashboard, which shows "Welcome to Adobe Workfront Fusion" followed by your name, can use one of eight gradient backgrounds.

1. In the left navigation, click **Insights** ![Insights icon](assets/insights-icon.png).
1. Click **[!UICONTROL Customize]** in the upper-right corner of the screen.
1. In the **[!UICONTROL Background]** section, select the tile for the background you want.

   The background changes immediately.

Your background is saved to your profile, so it follows you across sessions and devices. Each user sets their own background, and your choice does not change the background that other users see.

## Refresh the Insights dashboard

To reload the data of every widget, click the **[!UICONTROL Refresh]** icon ![Refresh icon](assets/refresh-icon.png) next to **[!UICONTROL Customize]**.

* Each widget keeps its filters.
* The **[!UICONTROL Refresh]** button shows a pending state until all widgets finish loading.
* Charts keep the previous chart under a loading spinner, and the Executions Log dims its table under a spinner while the data reloads.
* If a refresh fails, widgets keep their last good data.

## Take the Insights tour

The first time you open the Insights dashboard, a welcome dialog gives you the option to start a tour or skip it. Because Insights is now the first page that opens in Workfront Fusion, this is usually the first page you see.

The tour highlights each widget, in your saved order, as well as the **[!UICONTROL Customize]** button and panel, including the background tiles, the **[!UICONTROL Refresh]** button, and the **[!UICONTROL Replay tour]** button in the title bar.

To restart the tour at any time, click the tour information icon ![information icon](assets/insights-tour-information.png) in the title bar.

The tour does not start when you open the Insights dashboard from a link in a scenario. For more information, see [Open the Insights dashboard from a scenario](#open-the-insights-dashboard-from-a-scenario) in this article.

## Search for scenarios and teams by ID

In the **[!UICONTROL Organization Operations]** and **[!UICONTROL Top Scenarios by Operations]** widgets, the **[!UICONTROL Scenario]** and **[!UICONTROL Team]** fields match on ID as well as name. Each option shows its ID under the name, for example "ID 123".

* The lists load the first 500 scenarios and the first 200 teams. If you enter an ID that is not in the loaded list, Fusion looks it up automatically after a short delay.
* If you clear a scenario, the team that was filled in automatically for that scenario is also cleared.

>[!NOTE]
>
>The scenario filter in the Executions Log does not match on ID.

## Use dark mode

The Insights dashboard and its widgets automatically follow your dark mode setting. When you change the setting, the page updates immediately, without reloading, and keeps your current state. Light mode is unchanged.

## Performance widget access

The **[!UICONTROL Performance]** widget is shown only to users who have one of the following permissions:

* Organization Edit in the active organization
* Organization View on the admin page

The widget is hidden from the page and from the **[!UICONTROL Customize]** panel for other users. If a user is granted access later, the widget returns in its saved position. Opening the Insights URL directly does not bypass this check.

## Filter and triage executions in the Execution Log

Use the Execution Log to find scenario executions that failed or returned a warning across your organization, and reactivate any scenarios that were automatically deactivated after repeated failures.

1. In the Execution Log, filter executions by any of the following:

   * [!UICONTROL Team]
   * [!UICONTROL Scenario]
   * [!UICONTROL Run type]
   * [!UICONTROL Date range]
   * [!UICONTROL Deactivation state]
   * [!UICONTROL Error message]

   For most filters, you can choose to match only the values you select, or everything except them.

1. Click an execution to view more detail about its error.
1. To get a plain-language explanation of an error, hover over the failed execution and click **[!UICONTROL Explain]**. For more information, see [Explain a scenario error with AI](/help/workfront-fusion/manage-scenarios/explain-errors-with-ai.md).
1. To reactivate one or more scenarios that were automatically deactivated after repeated failures, select the executions, then click **Activate**.

   >[!NOTE]
   >
   >Before reactivating a scenario, investigate the cause of the failures, such as expired credentials or a connector issue, so the scenario doesn't immediately fail again.
