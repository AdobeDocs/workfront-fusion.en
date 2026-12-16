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

Use Adobe Customer Journey Analytics MCP in Adobe Workfront Fusion to query Customer Journey Analytics (CJA) using natural-language prompts, and use the results in your scenarios. You can discover available data views, metrics, dimensions, and other components, run reports, and optionally create or update supported components through tools that you explicitly select.

The app connects to CJA using Adobe IMS OAuth Server-to-Server credentials. The data and operations that are available depend on the CJA permissions of the technical account, and the tools that you select in the module.

An AI provider processes the prompt and selects among the tools that you allow. CJA credentials and AI provider credentials are separate.

<!-- BECKY CHECK ME: The handoff says the connector is not yet in production, and that production rollout and the release date are not confirmed. The source manifest marks the app as beta. Do not publish this article until availability is confirmed. Also confirm whether this article, and the release note, must identify the app as beta, and add a beta note like the one in the GitHub Copilot Agent modules article if so. -->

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

* Access to the Customer Journey Analytics organization and data views that you want to use.
* An Adobe Developer Console project with OAuth Server-to-Server credentials and the Customer Journey Analytics API.
* The technical account assigned to an appropriate CJA API product profile.
* **MCP Read-only Access** for discovering components and running reports, or **MCP Full Access** for supported create and update operations. The technical account also needs the underlying CJA permissions for each action that you request.
* An AI provider, configured through the module's LLM key, or through your Fusion administrator's Adobe Managed AI configuration.

For information on configuring product profiles, see [MCP permissions](https://developer.adobe.com/analytics-mcp/docs/guides/permissions) in the Adobe Analytics MCP documentation.

## Connect Adobe Customer Journey Analytics MCP to Workfront Fusion {#connect-adobe-customer-journey-analytics-mcp-to-workfront-fusion}

1. In the **[!UICONTROL Process a user prompt]** module, click **[!UICONTROL Add]** next to the **[!UICONTROL Connection]** field.
1. In the **[!UICONTROL Connection type]** field, select **[!UICONTROL Adobe Customer Journey Analytics MCP (server-to-server)]**.
1. Fill in the following fields:

   <table style="table-layout:auto">
    <col>
    <col>
    <tbody>
     <tr>
      <td role="rowheader">[!UICONTROL Client ID]</td>
      <td>Enter the client ID from the Adobe Developer Console Server-to-Server credential.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Client Secret]</td>
      <td>Enter the client secret from that credential.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL IMS organization ID]</td>
      <td>Enter the IMS organization ID that is associated with the credential and the CJA organization that you want to use.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Scopes]</td>
      <td>Enter the exact list of scopes that is shown for the Server-to-Server credential in the Adobe Developer Console. Copy the scopes from the credential.</td>
     </tr>
    </tbody>
   </table>

1. Click **[!UICONTROL Continue]** to create the connection and return to the module.

This connection does not use a browser sign-in. You do not need to configure a redirect URI, or provide a refresh token. Workfront Fusion obtains an access token from Adobe IMS using the credential, and renews it when required.

Creating a connection checks authentication and initializes the connection to the MCP server. It does not run an analytics report or call an AI provider. A successful connection does not prove that a particular tool or data view is authorized for the technical account.

Never put client secrets, access tokens, or AI provider keys in prompts, scenario input text, or screenshots.

<!-- BECKY CHECK ME: The handoff says the labels Client ID, Client Secret, IMS organization ID, and Scopes reflect a requested follow-up to version 1.0.1 that was not yet deployed. Confirm the connection type name and the four field labels in the live UI. Also confirm whether customers see a Common data field in the connection dialog (the handoff says to enter {} there), and add it if so. -->

## Adobe Customer Journey Analytics MCP module and its fields

When you configure the Adobe Customer Journey Analytics MCP module, Workfront Fusion displays the fields listed below. Along with these, additional fields might display, depending on factors such as your access level in the app or service. A bolded title in a module indicates a required field.

If you see the map button above a field or function, you can use it to set variables and functions for that field. For more information, see [Map information from one module to another](/help/workfront-fusion/create-scenarios/map-data/map-data-from-one-to-another.md).

![Map toggle](/help/workfront-fusion/references/apps-and-modules/assets/map-toggle-350x74.png)

Currently, there is only one module in the Adobe Customer Journey Analytics MCP connector. Reporting and component operations are tools that this module uses. They are not separate modules.

### Process a user prompt

This module sends a natural-language prompt to Customer Journey Analytics, and returns the answer. An AI model uses the tools that you select to carry out the request.

This module is not interactive. It does not work like a chat session that asks you to approve a write operation before it runs. If your business process requires approval, build the approval into your scenario before a step that can write.

<table style="table-layout:auto"> 
 <col/>
 <col/>
 <tbody>
  <tr>
   <td role="rowheader">[!UICONTROL Connection]</td>
   <td><p>For instructions about connecting your Customer Journey Analytics account to Workfront Fusion, see <a href="#connect-adobe-customer-journey-analytics-mcp-to-workfront-fusion" class="MCXref xref">Connect Adobe Customer Journey Analytics MCP to Workfront Fusion</a> in this article.</p><p>When you select a connection, the module loads the tool fields.</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Read-only tools]</td>
   <td><p>Select the read-only tools that the prompt can use. A count of the tools that you selected appears in the field label.</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Write tools]</td>
   <td><p>Select the tools that the prompt can use to change something, such as to create or update a component. Select only the tools that are necessary. A count of the tools that you selected appears in the field label.</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Tools with unknown permissions]</td>
   <td><p>This field appears when some tools do not have a recognized read-only annotation. Review these tools before you enable them.</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Enter your prompt]</td>
   <td><p>Enter or map the question or operation that you want the AI to carry out. The prompt can be up to 10,000 JavaScript string units. Some characters, including some emoji, count as two.</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Data view ID]</td>
   <td><p>Optional. Enter or map the ID of a data view. The module tells the AI model to use this ID in the tools that need it. This does not restrict which data the connection can access. Access is controlled by CJA.</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL LLM key] <i>(Optional, advanced)</i></td>
   <td>
    <p>Select the key for your AI provider. Leave this field blank only if your Fusion administrator has configured Adobe Managed AI.</p>
    <ul>
     <li><p><b>OpenAI or Anthropic</b>: Select a key that contains the provider and API key. The model and token settings depend on the key's configuration.</p></li>
     <li><p><b>Amazon Bedrock</b>: Select a key that contains the region, access key ID, and secret access key.</p></li>
    </ul>
    <p>CJA credentials do not authenticate with the AI provider. If no provider is configured, the module returns an error. Processing a prompt can incur charges from your AI provider.</p>
   </td>
  </tr>
 </tbody>
</table>

<!-- BECKY CHECK ME: The handoff labels the tool fields "Read-only tools (server hint)" and "Write tools (server hint)", and the prompt field "Enter your prompt". Confirm the exact labels in the live UI. Also confirm what to tell customers about Adobe Managed AI, which is configured by an administrator in app Common data (gateway URL and API key). Those settings are omitted here as administrator-only. -->

#### How tool selection works

* The AI model can use only the tools that you select. If you select no tools, the model has no tools. It does not mean that all tools are allowed.
* Mentioning a tool in the prompt does not enable it.
* The tool list comes from the connected server. If a tool that you selected is no longer available, or changes groups, reopen the module and refresh your selection.
* The groups reflect annotations from the server. They do not guarantee that a tool is harmless or authorized. For example, a tool such as `setDefaultSessionDataViewId` can change persistent server state, even if the server classifies it as read-only. Do not select it for ordinary reporting unless you want that change.
* To write, ask for the operation explicitly in the prompt, and select only the tools that are necessary. CJA permissions still apply. The list of tools that you select is enforced. Instructions in the prompt are not an equivalent security boundary.

#### Data views

The **[!UICONTROL Data view ID]** field guides the AI model. It does not restrict which tools can access which data view.

* To work with one data view, enter its ID in the field, and identify the data view in the prompt. Check the audit trail to verify the ID that was actually used.
* To work with several data views, identify them in the prompt, and state whether to process each one, only the first few, or a specific one. Leave the **[!UICONTROL Data view ID]** field blank. A list of IDs alone does not reliably tell the model to go through all of them.
* Do not add totals from different data views unless you have confirmed that they are comparable and do not overlap.

#### Output

The module returns its results in the **[!UICONTROL Data]** collection:

<table style="table-layout:auto"> 
 <col/>
 <col/>
 <tbody>
  <tr>
   <td role="rowheader"><code>data.response</code></td>
   <td>The final answer of the AI model, in natural language. It is not a guaranteed report schema.</td>
  </tr>
  <tr>
   <td role="rowheader"><code>data.auditTrail</code></td>
   <td>Details about the execution, including the prompt, the session identifier, timing, and tool calls when the runtime reports them.</td>
  </tr>
  <tr>
   <td role="rowheader"><code>data.auditTrail.toolCalls[]</code></td>
   <td>The tools that were called, with their arguments, output, whether they succeeded, sequence, and timing. Tool names in the audit trail can include a server prefix. For example, <code>cja__runReport</code> corresponds to <code>runReport</code> in the tool field.</td>
  </tr>
  <tr>
   <td role="rowheader"><code>data.summary</code></td>
   <td>Summary counts, the status, and the processing time.</td>
  </tr>
  <tr>
   <td role="rowheader"><code>data.usage</code></td>
   <td>Optional. The number of AI requests and tokens that the runtime reports. This is not a CJA business metric or a billing statement. The counts can be missing or partial.</td>
  </tr>
 </tbody>
</table>

To check the results of a report, look at the tool calls and their output in the audit trail, not only the final answer. A response can succeed without calling any CJA tool.

A zero that the reporting API returns is a valid result for that data view, metric, filters, and period. It does not mean that your organization has no analytics data. Missing rows, unavailable data, and tool errors are not zeros.

Treat analytics results and audit trails as sensitive data, and apply your normal access, retention, and sharing controls.

## Examples

These are sample prompts. The results depend on your permissions and data. Replace the placeholders with values that you are authorized to use. Select the tools that are listed for each example in the tool fields, and leave the write tools and unknown-permission tools unselected.

### Example: Discover accessible data views

Select the `findDataViews` tool, and use the following prompt:

```text
List the CJA data views accessible to this connection.
Return their actual names and IDs.
Report errors or empty results honestly.
Do not create or modify anything.
```

### Example: Discover metrics and dimensions

Select the `findMetrics` and `findDimensions` tools, and use the following prompt:

```text
For data view <DATA_VIEW_ID>, retrieve up to five metrics and five
dimensions. Return the actual names and IDs, grouped by type.
Use only retrieved results. Do not create or modify anything.
```

### Example: Run a daily report

Select the `describeCja`, `findMetrics`, `findDimensions`, and `runReport` tools, and use the following prompt:

```text
For data view <DATA_VIEW_ID>, discover an available count metric
and daily time dimension. Run a daily report from <START_DATE>
through <END_DATE>, inclusive, using the tool's supported date format.

Return the actual data-view ID, metric and dimension names and IDs,
the exact date range, and the daily values.
Do not invent values or substitute missing data with zero.
Report any error or missing required component.
Do not create or modify anything.
```

Use explicit dates, and a period that you know contains data.

## Troubleshooting

<table style="table-layout:auto"> 
 <col/>
 <col/>
 <tbody>
  <tr>
   <td role="rowheader">The connection cannot get an Adobe IMS token</td>
   <td>Check the client ID, client secret, scopes, and organization. Copy the scopes from the credential in the Adobe Developer Console. Do not paste credentials into support threads.</td>
  </tr>
  <tr>
   <td role="rowheader">An authorization or permission error occurs</td>
   <td>Check the technical account's product profile, its MCP access, and the underlying CJA permission for the action that you requested. After you change permissions, reconnect as the Adobe MCP permissions guide directs.</td>
  </tr>
  <tr>
   <td role="rowheader">The tool fields do not load, or a selected tool is no longer available</td>
   <td>Check the connection, reopen the module, and refresh your tool selection.</td>
  </tr>
  <tr>
   <td role="rowheader">The module returns an error that Adobe Managed AI requires a gateway URL and API key</td>
   <td>Ask your Fusion administrator to configure Adobe Managed AI, or select a supported LLM key in the module. These are not CJA credentials.</td>
  </tr>
  <tr>
   <td role="rowheader">The response is friendly, but has no CJA results</td>
   <td>Check the audit trail. Select only the tools that your request needs. A greeting does not need CJA.</td>
  </tr>
  <tr>
   <td role="rowheader">A report succeeds, but shows zeros</td>
   <td>Compare the same data view, metric, filters, and dates in CJA Workspace. Do not assume that all of your data is empty.</td>
  </tr>
  <tr>
   <td role="rowheader">Only one data view is queried, although you listed several</td>
   <td>Tell the prompt to go through each data view, and limit the scope. Check the <code>dataViewId</code> of each tool call in the audit trail.</td>
  </tr>
  <tr>
   <td role="rowheader">The token expires while the prompt is running</td>
   <td>Check the audit trail and validate the connection before you retry. The module does not automatically replay the prompt after a 401 error, and earlier calls might already have written data.</td>
  </tr>
 </tbody>
</table>

## Limitations

* The module reads one page of the tool list from the server. If the server's catalog has more than one page, tools on later pages might not appear.
* Tool execution depends on the AI provider and model, the tool schemas, your permissions, and your data. The number of tool calls, the time, and the token cost vary.
* Write workflows run automatically. Workfront Fusion does not provide a general approval step or a rollback.

<!-- BECKY CHECK ME: The handoff says that live create and update operations, all tool combinations, and every AI provider have not been verified. Only a read-only scenario was demonstrated. Confirm whether the Write tools field, and the write-related guidance in this article, should be published in the first release. The handoff also says to capture screenshots of the connection and module from the target Fusion environment, with secrets and customer data removed. -->
