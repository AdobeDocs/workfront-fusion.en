---
title: Analyzer in Acrobat modules
description: In an Adobe Workfront Fusion scenario, you can upload documents to Analyzer in Acrobat, search for processed documents, and retrieve the structured insights extracted from them.
author: Becky
feature: Workfront Fusion, Digital Content and Documents
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
subfeature_v2:
  - id: b70a979b-965d-47a9-a360-e7ec2a19b8c1
    internal-label: Digital content and documents
---
# [!DNL Analyzer in Acrobat] modules

In an Adobe Workfront Fusion scenario, you can upload documents to [!DNL Analyzer in Acrobat], search for processed documents, and retrieve the structured insights extracted from them.

[!DNL Analyzer in Acrobat] processes documents (PDF, DOC, and DOCX) and extracts structured, auditable insights from them. You can use the extracted values to automate workflows. For example, you can fill in a form from a contract that is attached to a request.

For instructions on creating a scenario, see the articles under [Create scenarios: article index](/help/workfront-fusion/create-scenarios/create-scenarios-toc.md).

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

To use [!DNL Analyzer in Acrobat] modules, you must have a Technical Account in the Adobe Developer Console. A Technical Account uses OAuth Server-to-Server authentication, so the connection does not depend on an individual user's login.

To create a Technical Account, you must have Developer access, or be the System Administrator for your organization.

For instructions on creating a Technical Account, see [Adobe Acrobat Analyzer REST API Overview](https://developer.adobe.com/acrobat-sign/docs/overview/developer_guide/analyzer) in the Adobe Acrobat Sign developer documentation.

To upload documents, the connection must act on behalf of a user. That user must be in the same account as the Technical Account, and must be allowlisted for it. For information about allowlisting a user, see "Enable X-On-Behalf-of access" in the [Adobe Acrobat Analyzer REST API Overview](https://developer.adobe.com/acrobat-sign/docs/overview/developer_guide/analyzer).

## Connect [!DNL Analyzer in Acrobat] to Workfront Fusion {#connect-analyzer-in-acrobat-to-workfront-fusion}

To create a connection to [!DNL Analyzer in Acrobat], you need the Client ID, Client secret, and scopes from the OAuth Server-to-Server credential in your Adobe Developer Console project. For information, see [Prerequisites](#prerequisites).

1. In any [!DNL Analyzer in Acrobat] module, click **[!UICONTROL Add]** next to the **[!UICONTROL Connection]** field.
1. Fill in the following fields:

   <table style="table-layout:auto">
    <col>
    <col>
    <tbody>
     <tr>
      <td role="rowheader">[!UICONTROL Connection name]</td>
      <td>Enter a name for the connection.</td>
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
      <td role="rowheader">[!UICONTROL Adobe IMS environment] (Advanced)</td>
      <td>Select the Adobe IMS environment that issues the access token for your credentials. The default is <b>[!UICONTROL Production]</b>.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL On-behalf user]</td>
      <td>
       <p>Enter the user that this connection acts on behalf of, in the form <code>email:{email}</code> or <code>userid:{userGuid}</code>.</p>
       <p>This field is required to upload documents. It is optional for other operations. The user must be in the same account as your Technical Account, and must be allowlisted. If you leave this field empty, the caller is taken from the access token.</p>
      </td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Client ID]</td>
      <td>Enter the Client ID from your Adobe Developer Console credential.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Client secret]</td>
      <td>Enter the client secret from your Adobe Developer Console credential.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Scopes]</td>
      <td>Enter the comma-separated scopes from your Adobe Developer Console credential. The default is <code>openid,AdobeID,additional_info.projectedProductContext</code>.</td>
     </tr>
    </tbody>
   </table>

1. Click **[!UICONTROL Continue]** to create the connection and return to the module.

## [!DNL Analyzer in Acrobat] modules and their fields

When you configure [!DNL Analyzer in Acrobat] modules, Workfront Fusion displays the fields listed below. Along with these, additional [!DNL Analyzer in Acrobat] fields might display, depending on factors such as your access level in the app or service. A bolded title in a module indicates a required field.

If you see the map button above a field or function, you can use it to set variables and functions for that field. For more information, see [Map information from one module to another](/help/workfront-fusion/create-scenarios/map-data/map-data-from-one-to-another.md).

![Map toggle](/help/workfront-fusion/references/apps-and-modules/assets/map-toggle-350x74.png)

* [Documents](#documents)
* [Attributes](#attributes)
* [Other](#other)

### Documents

* [Find documents](#find-documents)
* [Get extracted values](#get-extracted-values)
* [Upload a document](#upload-a-document)

#### [!UICONTROL Find documents]

This module searches documents or retrieves their processing status.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>For instructions about connecting your [!DNL Analyzer in Acrobat] account to Workfront Fusion, see <a href="#connect-analyzer-in-acrobat-to-workfront-fusion" class="MCXref xref">Connect Analyzer in Acrobat to Workfront Fusion</a> in this article.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Filter expression]</td>
   <td>Enter or map a filter expression, as an [!DNL Analyzer in Acrobat] <code>FilterExpression</code> object. The object supports nested <code>andExpressions</code> or <code>filter</code>.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Limit]</td>
   <td>Enter or map the maximum number of documents you want the module to return during each scenario execution cycle. The default is <code>10</code>.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Document IDs]</td>
   <td>For each document that you want to find, click <b>Add item</b> and enter or map the document's ID.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Collection ID]</td>
   <td>Enter or map the ID of the collection that contains the documents that you want to find.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Connector ID]</td>
   <td>Enter or map the ID of the connector that the documents came from.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Attribute IDs]</td>
   <td>For each attribute that you want to filter the documents by, click <b>Add item</b> and enter or map the attribute's ID.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Statuses]</td>
   <td>For each processing status that you want to filter the documents by, click <b>Add item</b> and select the status.</td> 
  </tr> 
 </tbody> 
</table>

#### [!UICONTROL Get extracted values]

This module retrieves document details and extracted attribute values.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>For instructions about connecting your [!DNL Analyzer in Acrobat] account to Workfront Fusion, see <a href="#connect-analyzer-in-acrobat-to-workfront-fusion" class="MCXref xref">Connect Analyzer in Acrobat to Workfront Fusion</a> in this article.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Document ID]</td>
   <td>Enter or map the ID of the document that you want to retrieve the details and extracted values for.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Collection ID]</td>
   <td>Enter or map the ID of the collection that contains the document.</td> 
  </tr> 
 </tbody> 
</table> 

#### [!UICONTROL Upload a document]

This module uploads a document to [!DNL Analyzer in Acrobat] for processing.

>[!NOTE]
>
>To upload documents, the **[!UICONTROL On-behalf user]** field in your connection is required.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>For instructions about connecting your [!DNL Analyzer in Acrobat] account to Workfront Fusion, see <a href="#connect-analyzer-in-acrobat-to-workfront-fusion" class="MCXref xref">Connect Analyzer in Acrobat to Workfront Fusion</a> in this article.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Source file]</td>
   <td>Select a source file from a previous module, or map the source file's name and data.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Collection IDs]</td>
   <td>For each collection that you want to add the document to, click <b>Add item</b> and enter or map the collection's ID.</td> 
  </tr> 
 </tbody> 
</table>

<!-- BECKY CHECK ME: The screenshot shows the Source file options (a file from an earlier module, or Map) and the Collection IDs field, with no help text. The Source file description uses the standard wording from other connectors. Confirm the fields that appear when Map is selected, and confirm that Collection IDs are the collections that the uploaded document is added to. Also confirm whether this is an action, search, or trigger module, and add the type to the description above. -->

### Attributes

* [Find relevant attributes](#find-relevant-attributes)

#### [!UICONTROL Find relevant attributes]

This module retrieves the attribute groups available for searching.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>For instructions about connecting your [!DNL Analyzer in Acrobat] account to Workfront Fusion, see <a href="#connect-analyzer-in-acrobat-to-workfront-fusion" class="MCXref xref">Connect Analyzer in Acrobat to Workfront Fusion</a> in this article.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Includes]</td>
   <td>For each attribute source that you want to include in the response, click <b>Add item</b> and enter or map the source. If you do not add any, the module defaults to <code>user</code>.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Expand]</td>
   <td>For each additional field that you want to include in the response, click <b>Add item</b> and enter or map the field. If you do not add any, the response is not expanded.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Exclude]</td>
   <td>For each attribute state that you want to exclude from the response, click <b>Add item</b> and enter or map the state. If you do not add any, no attributes are excluded.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Collection ID]</td>
   <td>Enter or map the ID (UUID) of a collection to filter the attributes by.</td> 
  </tr> 
 </tbody> 
</table>

<!-- BECKY CHECK ME: Confirm the values that can be added in the Includes, Expand, and Exclude fields, and add them to the descriptions above if users need them. Also confirm whether this is an action, search, or trigger module, and add the type to the description above. -->

### Other

* [Make a custom API call](#make-a-custom-api-call)

#### [!UICONTROL Make a custom API call]

This module makes a custom API call to your organization's [!DNL Analyzer in Acrobat] API.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>For instructions about connecting your [!DNL Analyzer in Acrobat] account to Workfront Fusion, see <a href="#connect-analyzer-in-acrobat-to-workfront-fusion" class="MCXref xref">Connect Analyzer in Acrobat to Workfront Fusion</a> in this article.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>[!UICONTROL URL]</p> </td> 
   <td> <p>Enter a path relative to your [!DNL Analyzer in Acrobat] base URL.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>[!UICONTROL Method]</p> </td> 
   <td> <p>Select the HTTP request method you need to configure the API call. For more information, see <a href="/help/workfront-fusion/references/modules/http-request-methods.md" class="MCXref xref">HTTP request methods</a>.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Headers]</td> 
   <td> <p>Add the headers of the request in the form of a standard JSON object.</p> <p>For example, <code>{"Content-type":"application/json"}</code></p> <p> Workfront Fusion adds authorization headers automatically.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Query String]</td> 
   <td> <p>Enter the request query string. For each key/value pair, click <b>Add item</b> and enter the key and value.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Body]</td> 
   <td> <p>Add the body content for the API call in the form of a standard JSON object.</p> <p>Note:  <p>When using conditional statements such as <code>if</code> in your JSON, put the quotation marks outside of the conditional statement.</p> 
     <div class="example" data-mc-autonum="<b>Example: </b>"> 
      <p> <img src="/help/workfront-fusion/references/apps-and-modules/assets/quotes-in-json-350x120.png" style="width: 350;height: 120;"> </p> 
     </div> </p> </td> 
  </tr> 
 </tbody> 
</table>

