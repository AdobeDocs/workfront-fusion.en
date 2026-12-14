---
title: GitHub Copilot Agent modules
description: In an Adobe Workfront Fusion scenario, you can send a text prompt to GitHub Copilot and use its response in your scenario, as well as connect it to multiple third-party applications and services.
author: Becky
feature: Workfront Fusion
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
---
# [!DNL GitHub Copilot Agent] modules

Use [!DNL GitHub Copilot Agent] in Adobe Workfront Fusion to send a text prompt to [!DNL GitHub Copilot] and use its response in your scenario. The app connects through your [!DNL GitHub] account, and the available models and access depend on that account's [!DNL Copilot] eligibility and [!DNL GitHub] policies.

For instructions on creating a scenario, see the articles under [Create scenarios: article index](/help/workfront-fusion/create-scenarios/create-scenarios-toc.md).

For information about modules, see the articles under [Modules: article index](/help/workfront-fusion/references/modules/modules-toc.md).

<!-- BECKY CHECK ME: The handoff says the app's manifest still marks it as beta, and that beta positioning must be confirmed by the product owner. Confirm whether this article should say that the connector is in beta, and whether the page title needs a beta label. -->

<!-- BECKY CHECK ME: The handoff says to confirm product naming and branding before publishing. This article uses "GitHub Copilot Agent" throughout. It is a GitHub Copilot integration, not Microsoft 365 Copilot. -->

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

* You must have access to Workfront Fusion, and permission to configure the scenario and connection that you want to use.
* The [!DNL GitHub] account that the connection uses must have eligible [!DNL GitHub Copilot] access.
* To use the **Start on GitHub** execution mode, the [!DNL GitHub] account must also have access to the repository that you select, and permission to use GitHub-hosted agent execution.
* [!DNL GitHub] organization or enterprise rules, application approval, single sign-on (SSO), token permissions, and usage limits may affect your access.
* [!DNL Copilot] usage may incur charges under your [!DNL GitHub] plan and usage rules.

>[!NOTE]
>
>A successful connection test verifies your [!DNL GitHub] identity. It does not verify that you have [!DNL Copilot] entitlement, or permission to create a cloud task. The list of models available for your connection does not prove that every execution mode is authorized for your account.

<!-- BECKY CHECK ME: The handoff says the supported Copilot plan and token-permission matrix must be confirmed with the product owner before publication, and that no fixed price, quota, or list of supported plans should be published without confirmation. This article does not state any. Confirm whether you want to add them. The handoff also lists release administrator tasks (configuring the default GitHub OAuth client and registering the callback URL for the Fusion environment). Those are omitted here as internal. Confirm whether customers who supply their own OAuth client need callback URL instructions. -->

<!-- BECKY CHECK ME: The handoff does not give an API version or API tag for this connector, so this article has no "API information" section. Confirm whether to add one. -->

## Connect [!DNL GitHub Copilot Agent] to Workfront Fusion {#connect-github-copilot-agent-to-workfront-fusion}

You can connect [!DNL GitHub Copilot Agent] to Workfront Fusion with a [!DNL GitHub] OAuth connection, or with a [!DNL GitHub] fine-grained token.

* [Connect GitHub Copilot Agent to Workfront Fusion using GitHub OAuth](#connect-github-copilot-agent-to-workfront-fusion-using-github-oauth)
* [Connect GitHub Copilot Agent to Workfront Fusion using a fine-grained token](#connect-github-copilot-agent-to-workfront-fusion-using-a-fine-grained-token)

### Connect GitHub Copilot Agent to Workfront Fusion using GitHub OAuth

1. Add a [!DNL GitHub Copilot Agent] module to your scenario.
1. In the **[!UICONTROL Authentication]** field, select **[!UICONTROL GitHub OAuth]**.
1. Click **[!UICONTROL Add]** next to the **[!UICONTROL Connection]** field.
1. Fill in the following fields as needed:

   <table style="table-layout:auto">
    <col>
    <col>
    <tbody>
     <tr>
      <td role="rowheader">[!UICONTROL Connection name]</td>
      <td>Enter a name for the connection.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Allow private repository access]</td>
      <td>
       <p>Optional. This option is off by default. Leave it off if you use only the <b>Wait in Fusion</b> execution mode.</p>
       <p>For a [!DNL GitHub] OAuth app, enabling this option requests the broad <code>repo</code> scope. It does not grant access only to the repository that you name in the module.</p>
       <p>If you change this option, reconnect and approve the change on [!DNL GitHub] for it to take effect. Turning the option off does not revoke an existing grant. To remove the grant, revoke the application's authorization in [!DNL GitHub].</p>
      </td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Client ID]</td>
      <td>Optional advanced field. To use a custom [!DNL GitHub] OAuth client, enter its client ID here, together with its client secret. To use the Workfront Fusion OAuth client, leave this field and the client secret blank.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Client secret]</td>
      <td>Optional advanced field. If you entered a client ID, enter the client secret for your custom [!DNL GitHub] OAuth client. Never include a client secret in prompts, examples, screenshots, or support messages.</td>
     </tr>
    </tbody>
   </table>

1. Click **[!UICONTROL Continue]**, sign in to [!DNL GitHub], and authorize the application.
1. Select the connection that you created. The module loads its remaining fields.

By default, the connection requests the <code>read:user</code> scope, which does not by itself grant access to private repositories. If you use a [!DNL GitHub] App user token, configure repository permissions and installation access in [!DNL GitHub]. Selecting an OAuth scope does not grant those permissions.

Workfront Fusion tries to refresh an expiring OAuth credential when [!DNL GitHub] has issued a usable refresh token. If the refresh credential is missing, expired, or revoked, you must reconnect.

### Connect GitHub Copilot Agent to Workfront Fusion using a fine-grained token

1. In [!DNL GitHub], create a fine-grained personal access token with repository access and permissions that are appropriate for the operation you want to perform, and that your organization permits.
1. Add a [!DNL GitHub Copilot Agent] module to your scenario.
1. In the **[!UICONTROL Authentication]** field, select **[!UICONTROL GitHub fine-grained token]**.
1. Click **[!UICONTROL Add]** next to the **[!UICONTROL Connection]** field.
1. Enter a connection name, and enter your token in the **[!UICONTROL GitHub fine-grained token]** field.
1. Click **[!UICONTROL Continue]**, then select the connection that you created.

The connection accepts fine-grained tokens (which begin with <code>github_pat_</code>). It rejects classic personal access tokens (which begin with <code>ghp_</code>).

You are responsible for replacing a fine-grained token when it expires. Workfront Fusion does not refresh tokens that you supply.

A fine-grained token that is accepted by the connection might still not have permission to perform every [!DNL Copilot] operation. Do not grant broader permissions only to suppress an authorization error.

<!-- BECKY CHECK ME: The handoff says the exact supported token-permission combinations must be confirmed with the release owner. Confirm whether to document specific permissions for fine-grained tokens. -->

## [!DNL GitHub Copilot Agent] modules and their fields

When you configure [!DNL GitHub Copilot Agent] modules, Workfront Fusion displays the fields listed below. Along with these, additional fields might display, depending on factors such as your access level in the app or service. A bolded title in a module indicates a required field.

If you see the map button above a field or function, you can use it to set variables and functions for that field. For more information, see [Map information from one module to another](/help/workfront-fusion/create-scenarios/map-data/map-data-from-one-to-another.md).

![Map toggle](/help/workfront-fusion/references/apps-and-modules/assets/map-toggle-350x74.png)

* [Process a prompt](#process-a-prompt)
* [Get execution status](#get-execution-status)

### Process a prompt

This module sends a prompt to [!DNL GitHub Copilot]. Depending on the execution mode that you select, the module either waits for a text response, or submits a task to [!DNL GitHub].

<table style="table-layout:auto">
 <col>
 <col>
 <tbody>
  <tr>
   <td role="rowheader">[!UICONTROL Authentication]</td>
   <td>Select the type of connection that you want to use: <b>[!UICONTROL GitHub OAuth]</b> (the default) or <b>[!UICONTROL GitHub fine-grained token]</b>.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Connection]</td>
   <td>Select a [!DNL GitHub] connection of the type you selected. For instructions about connecting [!DNL GitHub Copilot Agent] to Workfront Fusion, see <a href="#connect-github-copilot-agent-to-workfront-fusion" class="MCXref xref">Connect GitHub Copilot Agent to Workfront Fusion</a> in this article.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Prompt]</td>
   <td>
    <p>Enter or map the text that you want to send. The prompt cannot be blank, and cannot be larger than 32 KiB of UTF-8 data. The limit is based on bytes, not characters.</p>
    <p>The prompt is sent to [!DNL GitHub] and [!DNL Copilot].</p>
   </td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Model]</td>
   <td>Select a model. The list of models depends on your [!DNL GitHub] account. The default is <b>[!UICONTROL Automatic]</b>. If you select <b>[!UICONTROL Automatic]</b>, the module does not report which model was used.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Execution mode]</td>
   <td>
    <p>Select how you want the module to run:</p>
    <ul>
     <li><p><b>[!UICONTROL Wait in Fusion]</b> (the default): The module waits for a text response and makes it available to later modules.</p></li>
     <li><p><b>[!UICONTROL Start on GitHub]</b>: The module submits a task for a [!DNL GitHub] repository, and returns after [!DNL GitHub] acknowledges the prompt. The module does not wait for the task to finish.</p></li>
    </ul>
   </td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL GitHub repository]</td>
   <td>This field appears when you select <b>[!UICONTROL Start on GitHub]</b>, and is required. Enter the repository in the form <code>owner/repository</code>. Do not enter a URL, or a GitLab repository.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Branch]</td>
   <td>This field appears when you select <b>[!UICONTROL Start on GitHub]</b>. Optional. Enter the name of a [!DNL GitHub] branch to associate with the task. If you leave this field blank, the default branch is used. This field does not create a branch.</td>
  </tr>
 </tbody>
</table>

#### Wait in Fusion

The module waits for a text response and makes it available to later modules in your scenario.

* The response is text only. The module cannot access repository files, run tools, create branches, or make commits.
* Each call is independent. You cannot resume a Wait session, or look it up later with the **[!UICONTROL Get execution status]** module.
* An execution ID that the module returns for this mode does not mean that a [!DNL GitHub] cloud task exists.

For an example of using this mode, see [Example: Use a text response in a scenario](#example-use-a-text-response-in-a-scenario).

#### Start on GitHub

<!-- BECKY CHECK ME: The handoff says the Start on GitHub and Get execution status content is conditional and must be published only after release validation. The last recorded QA attempt for Start failed authorization before the prompt was submitted, and no end-to-end Start-to-Status workflow has been verified. Do not publish this section, the Get execution status module, or the Start-related troubleshooting rows until the product owner confirms that Start is validated. If Start is not validated for this release, remove or comment out those parts. -->

The module submits a prompt for the repository that you select, and returns when [!DNL GitHub] acknowledges the submission.

* A result with the status <code>submitted</code> does not mean that the task is complete. It also does not mean that a branch, commit, or pull request was created.
* [!DNL GitHub]'s remote agent may use tools and change the repository, under your [!DNL GitHub] permissions and policies. The text-only limits of **[!UICONTROL Wait in Fusion]** do not apply to this mode.
* [!DNL GitHub] manages the task's runtime and retention after submission. Stopping the Workfront Fusion scenario does not cancel the remote task.
* There is no module to cancel a remote task. Workfront Fusion does not automatically retry a Start submission.

>[!IMPORTANT]
>
>If a submission fails ambiguously, a [!DNL GitHub] task may already exist. Before you retry, check your [!DNL GitHub] task history and any execution ID or task URL that the module returned. Do not configure automatic retries for this mode. Do not configure scenario error handling to resubmit a Start operation without checking first.

To view the task conversation and results, use [!DNL GitHub].

#### Output

The module returns its results in the **[!UICONTROL Data]** collection. The fields that are returned depend on the execution mode.

<table style="table-layout:auto">
 <col>
 <col>
 <col>
 <col>
 <tbody>
  <tr>
   <td role="rowheader"><b>Field</b></td>
   <td><b>Wait in Fusion</b></td>
   <td><b>Start on GitHub</b></td>
   <td><b>Description</b></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Execution ID]</td>
   <td>Yes</td>
   <td>Yes</td>
   <td>For Wait in Fusion, the ID of the local session. For Start on GitHub, the ID of the submitted [!DNL GitHub] task.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Connector status]</td>
   <td><code>completed</code></td>
   <td><code>submitted</code></td>
   <td>The outcome of the module. This is not the final state of a [!DNL GitHub] task.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Response text (Wait)]</td>
   <td>Yes</td>
   <td>No</td>
   <td>The text that [!DNL Copilot] generated.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Requested model (Wait)]</td>
   <td>Yes</td>
   <td>No</td>
   <td>The ID of the model that was requested. It may be <code>auto</code>. It is not necessarily the model that [!DNL GitHub] used.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL GitHub repository]</td>
   <td>No</td>
   <td>Yes</td>
   <td>The repository that you entered.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL GitHub task URL (when supplied)]</td>
   <td>No</td>
   <td>Sometimes</td>
   <td>The URL of the task, when [!DNL GitHub] supplies one. Do not build a task URL from the execution ID.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Started at]</td>
   <td>Yes</td>
   <td>No</td>
   <td>When the operation started.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Completed at (Wait)]</td>
   <td>Yes</td>
   <td>No</td>
   <td>When the response was completed.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Submitted at (Start)]</td>
   <td>No</td>
   <td>Yes</td>
   <td>When the task was submitted. This is not the time that the task completed.</td>
  </tr>
 </tbody>
</table>

The serialized result, including its metadata, cannot exceed 1 MiB. A larger result causes the module to fail. It is not truncated.

### Get execution status

<!-- BECKY CHECK ME: Conditional content. See the note under "Start on GitHub". The handoff says a complete Start-to-Status workflow has not been demonstrated. Do not publish this module until the product owner confirms it is validated. -->

This module reads the status of a task that you started on [!DNL GitHub]. It is read-only. Use it for a task that **[!UICONTROL Start on GitHub]** submitted, not for a **[!UICONTROL Wait in Fusion]** session.

The module reads [!DNL GitHub]'s remote session catalog. It does not resume the task, send a prompt, cancel the task, or return the response text of the cloud task. The tasks that the module can see depend on the [!DNL GitHub] identity of the connection. They are not limited to tasks that were created by this connection.

<table style="table-layout:auto">
 <col>
 <col>
 <tbody>
  <tr>
   <td role="rowheader">[!UICONTROL Authentication]</td>
   <td>Select the type of connection that you want to use: <b>[!UICONTROL GitHub OAuth]</b> or <b>[!UICONTROL GitHub fine-grained token]</b>.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Connection]</td>
   <td>Select a [!DNL GitHub] connection. The [!DNL GitHub] identity must be able to see the task and the repository.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL GitHub repository]</td>
   <td>Enter the repository that the task is in, in the form <code>owner/repository</code>.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Execution ID]</td>
   <td>Enter or map the execution ID that the <b>[!UICONTROL Process a prompt]</b> module returned when you started the task.</td>
  </tr>
 </tbody>
</table>

The module returns the following in the **[!UICONTROL Data]** collection:

<table style="table-layout:auto">
 <col>
 <col>
 <tbody>
  <tr>
   <td role="rowheader">[!UICONTROL Execution ID]</td>
   <td>The execution ID that you requested.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL GitHub repository]</td>
   <td>The repository that you selected.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Provider state available]</td>
   <td><code>true</code> if [!DNL GitHub] supplied a task state. Otherwise <code>false</code>.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL GitHub task state]</td>
   <td>The task state, exactly as [!DNL GitHub] reports it. This field is not returned if no state is available. A missing or idle state does not mean the task is complete.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Started at]</td>
   <td>The time that [!DNL GitHub] reports that the task started.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Updated at]</td>
   <td>The time that [!DNL GitHub] reports that the task was last modified.</td>
  </tr>
 </tbody>
</table>

If the task is not visible, the module returns a <code>NOT_FOUND</code> error. The task may not be indexed yet, may be inaccessible to your connection, or may no longer be retained. The error does not prove that the task never existed. To view the conversation and results, use the task URL that **[!UICONTROL Process a prompt]** returned, or your [!DNL GitHub] task history.

## Example: Use a text response in a scenario

1. Add the **[!UICONTROL GitHub Copilot Agent]** > **[!UICONTROL Process a prompt]** module to your scenario.
1. Select the authentication type and the connection.
1. Leave **[!UICONTROL Model]** set to **[!UICONTROL Automatic]**, and select **[!UICONTROL Wait in Fusion]** in the **[!UICONTROL Execution mode]** field.
1. In the **[!UICONTROL Prompt]** field, enter a prompt that does not contain sensitive information. For example: `Rewrite this update as two concise sentences: The connector setup is complete. Documentation review is next.`
1. Run the module.
1. In the next module, map **[!UICONTROL Data]** > **[!UICONTROL Response text (Wait)]**.

The response wording varies. Do not use **[!UICONTROL Wait in Fusion]** for requests that need to inspect a repository or create a commit.

## Timeouts

<!-- BECKY CHECK ME: The handoff says the 15-minute statement below is accurate only for a deployment whose administrator has set the module Common timeout to 900000 milliseconds. The QA value was confirmed, but the production value has not been verified. If the production timeout is absent, the code falls back to 20 seconds for Wait and Status, and 90 seconds for Start submission. Confirm the production value before publishing the statement. -->

The timeout for a module is 15 minutes. The timeout includes connection validation and startup. It does not limit how long a [!DNL GitHub] task runs.

Increasing the timeout does not fix a permissions error, and does not give **[!UICONTROL Wait in Fusion]** access to repository tools.

## Troubleshooting

Errors from these modules are named <code>CopilotAgentError</code>. Some errors include the stage at which they occurred, such as session creation or prompt submission. Use the stage to tell an access failure from a timeout.

<table style="table-layout:auto">
 <col>
 <col>
 <tbody>
  <tr>
   <td role="rowheader">The connection has expired, or an authentication error occurs</td>
   <td>Reconnect your [!DNL GitHub] OAuth connection, or replace an expired fine-grained token. Refreshing cannot restore access that was revoked.</td>
  </tr>
  <tr>
   <td role="rowheader">A forbidden, policy, or entitlement error occurs</td>
   <td>Review your account's [!DNL Copilot] eligibility, application approval, token and repository permissions, and [!DNL GitHub] policies. A 403 error alone does not identify the cause.</td>
  </tr>
  <tr>
   <td role="rowheader">A timeout occurs</td>
   <td>Ask your administrator to verify the module timeout. The timeout includes startup and validation. If a Start on GitHub submission times out, check your [!DNL GitHub] task history before you resubmit.</td>
  </tr>
  <tr>
   <td role="rowheader">The model list does not load</td>
   <td>Verify your connection and your access to the service.</td>
  </tr>
  <tr>
   <td role="rowheader"><code>NOT_FOUND</code> from Get execution status</td>
   <td>Verify the repository, the execution ID, and your [!DNL GitHub] visibility. The task may not be indexed yet, or may no longer be retained.</td>
  </tr>
  <tr>
   <td role="rowheader">A rate limit error occurs</td>
   <td>Check your [!DNL GitHub] usage and quota. Do not automatically resubmit an ambiguous Start on GitHub task.</td>
  </tr>
  <tr>
   <td role="rowheader">A TLS or network error occurs</td>
   <td>Ask your administrator to check certificates, DNS, connectivity, and proxy requirements. Do not disable TLS verification.</td>
  </tr>
  <tr>
   <td role="rowheader">The prompt or result is too large</td>
   <td>Reduce the content of the prompt, or the size of the response that you request. The limits are based on bytes, not characters.</td>
  </tr>
 </tbody>
</table>

## Data handling

* Prompts are sent to [!DNL GitHub] and [!DNL Copilot], and results can flow into later modules in your scenario.
* Remote tasks may retain repository context and task history, under [!DNL GitHub]'s policies. Deleting a local session does not delete remote history.
* Store credentials in Workfront Fusion connections. Never put them in prompts, source code, output examples, or screenshots.

<!-- BECKY CHECK ME: The handoff says not to promise a fixed retention period, zero data retention, or regional residency, and that this version targets GitHub.com. Do not advertise GitHub Enterprise Server support. This article makes none of those claims. Confirm whether you want to state that the connector supports GitHub.com only. -->
