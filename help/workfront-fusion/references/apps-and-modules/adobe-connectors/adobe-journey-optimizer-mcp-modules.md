---
title: Adobe Journey Optimizer MCP modules
description: The Adobe Journey Optimizer MCP module sends a natural-language prompt to Adobe Journey Optimizer, using an AI model and the tools you select.
author: Becky
feature: Workfront Fusion
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
---
# Adobe Journey Optimizer MCP modules

<!-- BECKY CHECK ME: The request says customer production availability, approved beta labeling, and a successful customer-facing example still need owner confirmation. The manifest marks the app as beta (version 1.2.0). Do not publish this article, announce availability, or add a release date until the owner confirms. Also confirm whether this article must identify the connector as beta, and add a beta note like the one in the GitHub Copilot Agent modules article if so. -->

In an Adobe Workfront Fusion scenario, you can use the Adobe Journey Optimizer MCP module to send a natural-language prompt to Adobe Journey Optimizer. An AI model carries out the request using only the Adobe Journey Optimizer tools that you explicitly select. You can then map the response and the details of the run into later steps of your scenario.

The connector provides one module, **Process a user prompt**. It does not provide a separate module for each Adobe Journey Optimizer operation. The operations that are available depend on the tools that the connected service offers, the tools that you select, and the permissions of the technical account in your connection.

For information about connecting to MCP servers for other applications, see [Add an AI prompt to your scenario](/help/workfront-fusion/create-scenarios/add-modules/add-an-ai-prompt-to-your-scenario.md).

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

To use the Adobe Journey Optimizer MCP module, you need:

* An Adobe Journey Optimizer OAuth Server-to-Server credential from the Adobe Developer Console. An administrator who can securely provide the credential's Client ID, Client Secret, and scopes must approve the credential.
* A technical account for that credential with the Adobe Journey Optimizer product profile, role, sandbox, and operation access that the tools you plan to use require. <!-- BECKY CHECK ME: The handoff says the exact credential, product-profile, role, and sandbox grants need confirmation from the AJO owner. There is no universal scope list or role recipe. Add the confirmed requirements and any support links. -->
* The exact name of the sandbox where a tool that you select requires one.
* A separate AI provider configuration. Either your Fusion administrator configures Adobe Managed AI, or you select an LLM key for an AI provider. For more information, see [AI provider](#ai-provider).
* Approval from your organization to send the prompt, tool information, and results to the AI provider that you use, and to run any operations that the tools you select perform.

For information about creating credentials, see:

* [Adobe Journey Optimizer first API call](https://experienceleague.adobe.com/en/docs/journey-optimizer/using/connect-systems/apis/first-api-call)
* [Adobe Journey Optimizer authentication reference](https://developer.adobe.com/journey-optimizer-apis/references/authentication)

## Connect Adobe Journey Optimizer MCP to Workfront Fusion {#connect-adobe-journey-optimizer-mcp-to-workfront-fusion}

You can create a connection to Adobe Journey Optimizer directly from inside the Adobe Journey Optimizer MCP module.

1. In the **[!UICONTROL Process a user prompt]** module, click **[!UICONTROL Add]** next to the **[!UICONTROL Connection]** field.
1. Fill in the following fields:

   <table style="table-layout:auto">
    <col>
    <col>
    <tbody>
     <tr>
      <td role="rowheader">[!UICONTROL Connection name]</td>
      <td>Enter a name for the new connection.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Environment]</td>
      <td>Select whether you are connecting to a production or non-production environment.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Type]</td>
      <td>Select whether you are connecting to a service account or a personal account.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Client ID]</td>
      <td>Enter the Client ID of the Adobe Journey Optimizer OAuth Server-to-Server credential in the Adobe Developer Console.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Client Secret]</td>
      <td>Enter the Client Secret of the Adobe Journey Optimizer OAuth Server-to-Server credential in the Adobe Developer Console.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Scopes]</td>
      <td>Enter the exact scopes that the Adobe Developer Console lists for the Adobe Journey Optimizer OAuth Server-to-Server credential. Keep the commas or spaces that separate them. Do not enter scopes that you made up, scopes from another product such as Customer Journey Analytics, or user OAuth scopes such as <code>openid</code> and <code>AdobeID</code>.</td>
     </tr>
    </tbody>
   </table>

1. Click **[!UICONTROL Continue]** to create the connection and return to the module.

<!-- BECKY CHECK ME: The handoff lists the S2S connection fields as Connection name (platform), Client ID, Client Secret, and Scopes. It does not mention Environment and Type, which Fusion adds to other connections. I included them using the standard wording. Confirm against the connection dialog, and confirm whether the connection selector also needs a connection type step. -->

This connection does not use a browser sign-in. You do not enter an access token or refresh token, a redirect URI, an organization ID, a custom server address, or a sandbox in the connection. Workfront Fusion uses the credential to get an access token from Adobe IMS, and renews it when it is needed.

When you create the connection, Workfront Fusion checks that it can get a token, and that it can start a session with the Adobe Journey Optimizer MCP service. It does not run an Adobe Journey Optimizer tool or call an AI provider. A successful connection does not prove that the technical account has permission to use a particular tool or sandbox.

>[!IMPORTANT]
>
>Never put client secrets, access tokens, or AI provider keys in prompts, the Sandbox name field, scenario input text, or screenshots.

Only the server-to-server connection is offered in the module's **[!UICONTROL Connection]** field. User OAuth is not offered.

<!-- BECKY CHECK ME: The handoff says saved OAuth connections are not converted or deleted, but it has not been established that every existing scenario that uses an OAuth connection still opens and saves in the deployed editor. Get approved wording from the product owner about existing OAuth scenarios before publishing. Do not promise migration. -->

## Adobe Journey Optimizer MCP module and its fields

When you configure the Adobe Journey Optimizer MCP module, Workfront Fusion displays the fields listed below. Along with these, additional fields might display, depending on factors such as your access level in the app or service. A bolded title in a module indicates a required field.

If you see the map button above a field or function, you can use it to set variables and functions for that field. For more information, see [Map information from one module to another](/help/workfront-fusion/create-scenarios/map-data/map-data-from-one-to-another.md).

![Map toggle](/help/workfront-fusion/references/apps-and-modules/assets/map-toggle-350x74.png)

Currently, there is only one module in the Adobe Journey Optimizer MCP connector. The operations that Adobe Journey Optimizer offers are tools that this module uses. They are not separate modules.

### Process a user prompt

This module sends a natural-language prompt to Adobe Journey Optimizer and returns the answer. An AI model uses the tools that you select to carry out the request.

This module is not interactive. It does not work like a chat that asks you to approve an action before it runs. If your business process requires approval, build the approval into your scenario before the Process a user prompt module.

<table style="table-layout:auto"> 
 <col/>
 <col/>
 <tbody>
  <tr>
   <td role="rowheader">[!UICONTROL Connection]</td>
   <td><p>For instructions about connecting your Adobe Journey Optimizer account to Workfront Fusion, see <a href="#connect-adobe-journey-optimizer-mcp-to-workfront-fusion" class="MCXref xref">Connect Adobe Journey Optimizer MCP to Workfront Fusion</a> in this article.</p><p>When you select a connection, the module loads the tool fields.</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Sandbox name]</td>
   <td><p>Optional. Enter or map the exact name of the Adobe Journey Optimizer sandbox that you want the prompt to work in. This is a text field, not a list. For more information, see <a href="#sandbox-name" class="MCXref xref">Sandbox name</a> in this article.</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Read-only tools (server hint)]</td>
   <td><p>Select the tools that the Adobe Journey Optimizer MCP service labels as read-only, and that the prompt can use. The number of tools that are available appears in the field label. To select all of them, select <b>[!UICONTROL Select all]</b>. Select only the tools that the prompt needs. The service's read-only label is a hint, not a guarantee that a tool cannot change data.</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Write tools (server hint)]</td>
   <td><p>Select the tools that the prompt can use to change something, such as to create or update an item. The number of tools that are available appears in the field label. Select a write tool only when the action you want requires it and your business process authorizes it.</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Tools with unknown permissions]</td>
   <td><p>This field appears only when the Adobe Journey Optimizer MCP service offers tools that it has not labeled as read-only or as write tools. Review each tool individually before you select it. Do not assume that these tools are read-only.</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Enter your prompt]</td>
   <td><p>Enter or map the task that you want the AI to carry out. The prompt cannot be blank. It can be up to 10,000 JavaScript string units, counted before spaces at the beginning and end are removed. Some characters, including some emoji, count as two units. State the exact task, the context that the task needs, and the action you intend.</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL LLM key] <i>(Optional, advanced)</i></td>
   <td>
    <p>Select the key for your AI provider. If you leave this field blank, the module uses Adobe Managed AI, which your Fusion administrator must have configured. For more information, see <a href="#ai-provider" class="MCXref xref">AI provider</a> in this article.</p>
   </td>
  </tr>
 </tbody>
</table>

<!-- BECKY CHECK ME: Field order and labels come from the writer handoff, not from a screenshot. Confirm the exact labels (including Sandbox name and the (server hint) suffixes), the order of the fields, and whether LLM key appears first in the dialog as it does in the Customer Journey Analytics MCP module. Screenshots of the deployed module are still needed. -->

### Tool selection {#tool-selection}

* The AI model can use only the tools that you select. If you select no tools, the model has no tools. It does not mean that all tools are allowed.
* Mentioning a tool in the prompt does not enable it.
* The module reads the list of tools from the connected service when you select the connection. The tools that appear can change. If a tool that you selected is no longer available, or moves to another group, reopen the module and select the tools again.
* The read-only, write, and unknown groups reflect labels from the service. They are not an authorization decision. A tool in the read-only group is not proven harmless.
* The prompt can request an action, such as to create, update, publish, activate, run, or delete something, only if you selected a tool that can do it. The module does not ask for confirmation before the action. A permitted tool can run during the scenario without another approval step.
* Do not select every tool. Select the smallest set that the prompt needs.
* Even if you select no tools, the module still validates the connection and calls the AI provider. It is not a free test of your connection, and an AI provider can charge for it.

### Sandbox name {#sandbox-name}

The **[!UICONTROL Sandbox name]** field gives the prompt a single sandbox to work in.

| Situation | What the module does |
| --- | --- |
| You enter a sandbox name | Workfront Fusion sends the sandbox name with each request to the Adobe Journey Optimizer MCP service, and tells the AI model to use that name for the sandbox arguments of tools that need one. |
| You leave the field blank | Workfront Fusion sends no sandbox name. The AI model uses the exact sandbox names that your prompt provides when a tool requires one. |
| A tool requires a sandbox, and none is provided or the name is unclear | The AI model does not call that tool, and the response asks for the exact sandbox name. The module does not wait for a reply. Add the sandbox name to the field or prompt, then run the scenario again. |
| The field and the prompt name different sandboxes | The AI model is told to keep the sandbox name from the field. Avoid conflicts like this. |

Keep the following in mind:

* Enter the exact sandbox name, not its title or ID. The name can be up to 256 characters, before spaces at the beginning and end are removed. It can contain only printable ASCII characters. Tabs, line breaks, and other control characters are not allowed.
* Do not enter more than one sandbox name in the field. To work with more than one sandbox, leave the field blank and name each sandbox in the prompt, if the tool you selected supports it.
* After you change the sandbox name, check your tool selections.
* Entering a sandbox name does not give the technical account permission to use that sandbox, and it does not guarantee that the AI model uses the name correctly in every tool call. Check the arguments that the tool calls used in the response details.
* Sandbox names that you entered in older versions of the connection or module are ignored.

### AI provider {#ai-provider}

The AI provider that the module uses is separate from your Adobe Journey Optimizer credentials. Your Client ID, Client Secret, and scopes do not authenticate with the AI provider, and an LLM key does not give the technical account any permissions. If the AI provider is not configured, the module returns an error. Processing a prompt can incur charges from your AI provider.

* **Adobe Managed AI:** The module uses this provider if you leave the **[!UICONTROL LLM key]** field blank. Your Fusion administrator configures it. If the administrator has not configured Adobe Managed AI, a blank LLM key does not work.
* **OpenAI or Anthropic:** Select an LLM key that contains the provider and its API key.
* **Amazon Bedrock:** Select an LLM key that contains the region, access key ID, and secret access key.

<!-- BECKY CHECK ME: Confirm the LLM key dialog and the approved models and data handling with the owner, and confirm what to tell users about the administrator's Adobe Managed AI settings. The handoff says not to publish model names, regional availability, pricing, or entitlement claims without owner confirmation. -->

### Module output

The module returns its results in the **[!UICONTROL Data]** collection:

<table style="table-layout:auto">
 <col/>
 <col/>
 <tbody>
  <tr>
   <td role="rowheader"><code>data.response</code></td>
   <td>The text of the AI model's answer. A text answer does not prove that the operation it describes succeeded.</td>
  </tr>
  <tr>
   <td role="rowheader"><code>data.auditTrail</code></td>
   <td>The record of the run: session ID, original prompt, start time, end time, total duration, status, final response, the tool calls, and counts of total, successful, and failed tool calls.</td>
  </tr>
  <tr>
   <td role="rowheader"><code>data.auditTrail.toolCalls</code></td>
   <td>One entry for each tool call: ID, tool name, client name, arguments, start time, end time, duration, whether it succeeded, its order in the sequence, and its output. Use these entries to check which tool ran and what arguments it used.</td>
  </tr>
  <tr>
   <td role="rowheader"><code>data.summary</code></td>
   <td>The run condensed to total tool calls, successful calls, failed calls, processing time, and status.</td>
  </tr>
  <tr>
   <td role="rowheader"><code>data.usage</code></td>
   <td>Optional. The AI model usage that Workfront Fusion observed: status, number of model requests, requests with usage information, input tokens, output tokens, total tokens, and cache read and write input tokens. This is not an invoice, and it does not include usage by Adobe Journey Optimizer. Missing values mean the usage was not reported. A value of zero is a reported value.</td>
  </tr>
 </tbody>
</table>

If the run fails, the module can return an error instead of the output above. Check the individual tool outputs, error messages, and status before you rely on the response.

Prompts, mapped values, tool arguments, and results can include sensitive information. Do not include real customer records or credentials in prompts or examples.

## Examples

The following prompts are examples only. Replace every placeholder with a real value that you are authorized to use. Before you use an example, open the module and check the real name and arguments of each tool that you select. Do not rely on the example to choose a tool.

<!-- BECKY CHECK ME: The handoff says these examples are writing examples, not executed or certified tool recipes, and that no successful customer-facing example has been verified. Recorded business-read attempts returned HTTP 403. Replace or confirm these examples after the owner provides an approved, bounded, non-mutating run. Do not name specific tools or add argument JSON until the live schema is checked. -->

### Retrieve a limited number of items

1. Select the sandbox name in the **[!UICONTROL Sandbox name]** field. For example, enter `<EXACT_SANDBOX_NAME>`.
1. Select only one tool, a reviewed Adobe Journey Optimizer tool that lists journeys.
1. In the **[!UICONTROL Enter your prompt]** field, enter:

   > Use only the selected listing tool to retrieve at most five journey records, and summarize the identifiers and fields that it actually returns. Do not create, update, publish, activate, run, or delete anything. If the tool cannot do this, or required input is missing, do not call it, and explain the limitation. Report access errors instead of inventing records.

The limit of five records and the instruction not to change anything are instructions to the AI model. They are not enforced by Workfront Fusion. What the tool can do depends on the tool and on the permissions of the technical account.

### Provide the sandbox in the prompt

Leave the **[!UICONTROL Sandbox name]** field blank, and give the sandbox name in the prompt:

> In sandbox `<EXACT_SANDBOX_NAME>`, use only the selected listing tool to retrieve at most five journey records, and summarize the identifiers and fields that it actually returns. Do not change anything.

Without a sandbox name in the field, Workfront Fusion sends no sandbox name. Some tools might require more request context, so this approach does not work for every tool.

### Explain text without using Adobe Journey Optimizer data

Select no tools, and enter:

> Explain this journey-planning note in three bullet points: `<NON-SENSITIVE_TEXT>`. Use only the text provided here. Do not retrieve or modify any Adobe Journey Optimizer data.

The module still uses your AI provider, which can incur charges. This example does not show access to Adobe Journey Optimizer.

## Troubleshooting

<table style="table-layout:auto">
 <col/>
 <col/>
 <tbody>
  <tr>
   <td role="rowheader">The module or the server-to-server connection is not available</td>
   <td>The connector might not be available in your environment yet. Contact your Fusion administrator. Reopen the module and select the connection again to reload the fields.</td>
  </tr>
  <tr>
   <td role="rowheader">The connection cannot be created because the token request fails</td>
   <td>Ask your administrator to check the Client ID, the Client Secret, and the exact scopes that the Adobe Developer Console lists for the Adobe Journey Optimizer credential.</td>
  </tr>
  <tr>
   <td role="rowheader">The token request works, but the connection check fails</td>
   <td>A token alone is not enough. Check your network access to the Adobe Journey Optimizer MCP service and the technical account's Adobe Journey Optimizer permissions with your administrator.</td>
  </tr>
  <tr>
   <td role="rowheader">The tool fields do not load</td>
   <td>The tool fields load only after the connection is validated and the module has found the available tools. Check the connection and the error message that appears.</td>
  </tr>
  <tr>
   <td role="rowheader">An error says that the sandbox name is not valid</td>
   <td>Enter the exact sandbox name, not its title or ID. Use printable ASCII characters only, with no tabs or line breaks, and no more than 256 characters. Enter only one name, and map a value that is text.</td>
  </tr>
  <tr>
   <td role="rowheader">The response asks for a sandbox or for other missing input</td>
   <td>Add the exact sandbox name or other missing input to the field or the prompt, then run the scenario again. The module cannot wait for a reply during a run.</td>
  </tr>
  <tr>
   <td role="rowheader">An error says that a selected tool is no longer available</td>
   <td>Reopen the module, check the current list of tools, and select the tool that you want again. The module does not select another tool for you.</td>
  </tr>
  <tr>
   <td role="rowheader">The service returns HTTP 401 or 403</td>
   <td>Check the technical account's authorization and the request context with your Adobe Journey Optimizer administrator. These errors alone do not show which role is missing, whether the sandbox exists, or that a different scope or sandbox name would fix the problem.</td>
  </tr>
  <tr>
   <td role="rowheader">An error says that the AI configuration is missing</td>
   <td>Configure an LLM key for your AI provider, or ask your Fusion administrator to configure Adobe Managed AI. Your Adobe Journey Optimizer credentials are not AI provider credentials.</td>
  </tr>
  <tr>
   <td role="rowheader">The output has no tool calls</td>
   <td>Check that you selected tools. If you selected none, the model has no tools. The model might also have decided not to call a tool, for example because required context was missing. A response without tool calls does not contain live Adobe Journey Optimizer data.</td>
  </tr>
  <tr>
   <td role="rowheader">The run reports a processing failure</td>
   <td>Review the status and the tool outputs before you run the scenario again. The module does not retry on its own, and an operation might already have run before the error. Do not run a scenario again without checking, if the tools you selected can change data.</td>
  </tr>
 </tbody>
</table>

## Limitations

* The module reads only one page of the tool list from the connected service. If the service splits its tool list across pages, some tools might not appear.
* Results are generated by an AI model. The module does not guarantee that the model uses tools or arguments correctly, or that it stays within the limits that you describe in a prompt.
* The module does not guarantee read-only behavior, enforce the sandbox arguments of every tool call, or bypass permissions.
