---
title: Adobe Customer Journey Analytics MCP modules
description: With the Adobe Customer Journey Analytics MCP modules, you can query analytics data using natural-language prompts and use the results in your Adobe Workfront Fusion scenarios.
author: Becky
feature: Workfront Fusion
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
---
# Adobe Customer Journey Analytics MCP modules

Use Adobe Customer Journey Analytics MCP in Adobe Workfront Fusion to query analytics data using natural-language prompts, and use the results in your scenarios. You can discover data views, metrics, and dimensions, run reports, and manage components through tools that you explicitly select.

The app connects using Adobe IMS OAuth Server-to-Server credentials. The operations that are available to you depend on the Customer Journey Analytics permissions of the connection.

<!-- BECKY CHECK ME: The request says implementation and read-only scenario testing are complete, but production rollout is pending. The expected release date is 2026-12-23. Do not publish this article until the product owner confirms that the connector is available in production. The request also says that "Needs announcement" was left blank. Confirm whether this needs a release note. -->

<!-- BECKY CHECK ME: The request does not say whether this connector is in beta, whether responses are AI-generated (as in the Adobe Experience Manager MCP connector), or whether it is dedicated to the Customer Journey Analytics MCP server only. Confirm whether this article needs a beta note or an AI-generated response note like the one in the Adobe Experience Manager MCP modules article. -->

For instructions on creating a scenario, see the articles under [Create scenarios: article index](/help/workfront-fusion/create-scenarios/create-scenarios-toc.md).

For information about modules, see the articles under [Modules: article index](/help/workfront-fusion/references/modules/modules-toc.md).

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
   <td role="rowheader">Adobe Workfront Fusion license</td> 
   <td>
   <p>Operation-based: Available to organizations with operation-based licenses</p>
   <p>Connector-based (legacy): Workfront Fusion for Work Automation and Integration </p>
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

For information on Adobe Workfront Fusion licenses, see [Adobe Workfront Fusion licenses](/help/workfront-fusion/set-up-and-manage-workfront-fusion/licensing-operations-overview/license-automation-vs-integration.md).

+++

## Prerequisites

* You must have access to Adobe Customer Journey Analytics.
* You must have Adobe IMS OAuth Server-to-Server credentials for the connection.
* The Customer Journey Analytics permissions of the connection determine which operations are available. For example, the connection must have the permissions that are needed to view a data view, or to manage components.

<!-- BECKY CHECK ME: The request does not say where users get the Server-to-Server credentials (for example, from the Adobe Developer Console), or which Customer Journey Analytics permissions or product profile the credentials need. Add the details, with a link to the Adobe documentation, once confirmed. -->

## Connect Adobe Customer Journey Analytics MCP to Workfront Fusion {#connect-adobe-customer-journey-analytics-mcp-to-workfront-fusion}

<!-- BECKY CHECK ME: The request does not describe the connection dialog. Add the connection steps and fields here once confirmed, from a screenshot of the Create a connection box. The request says the connection uses Adobe IMS OAuth Server-to-Server credentials, so the fields may match those of the Analyzer in Acrobat connection (Environment, Type, Client ID, Client secret, Scopes). -->

## Adobe Customer Journey Analytics MCP modules and their fields

When you configure Adobe Customer Journey Analytics MCP modules, Workfront Fusion displays the fields listed below. Along with these, additional fields might display, depending on factors such as your access level in the app or service. A bolded title in a module indicates a required field.

If you see the map button above a field or function, you can use it to set variables and functions for that field. For more information, see [Map information from one module to another](/help/workfront-fusion/create-scenarios/map-data/map-data-from-one-to-another.md).

![Map toggle](/help/workfront-fusion/references/apps-and-modules/assets/map-toggle-350x74.png)

<!-- BECKY CHECK ME: The request does not list the connector's modules or their fields. Add one section per module once confirmed from the connector in QA, with a screenshot of each module's fields. The request describes one capability: sending a natural-language prompt to Customer Journey Analytics and using the results. It says users can discover data views, metrics, and dimensions, run reports, and manage components through tools that they explicitly select, so the module may have fields for selecting tools, as the Adobe Experience Manager MCP module does (Read-only tools and Write/delete tools). -->
