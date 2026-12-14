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

## [!DNL Analyzer in Acrobat] API information

The [!DNL Analyzer in Acrobat] connector uses the following:

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Base URL</td> 
   <td>Your organization's regional host. For example, <code>https://analyzer-na1.adobe.io</code> for North America or <code>https://analyzer-eu1.adobe.io</code> for Europe.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">API tag</td> 
   <td>&nbsp;</td> 
  </tr>
 </tbody> 
</table>

<!-- BECKY CHECK ME: Confirm the API version and API tag for this connector. They are not in the request or in the developer documentation. Also confirm whether Workfront Fusion resolves the regional host for the user, or whether the user must enter it in the connection. -->

## Connect [!DNL Analyzer in Acrobat] to Workfront Fusion {#connect-analyzer-in-acrobat-to-workfront-fusion}

<!-- BECKY CHECK ME: The request does not describe the connection. Add the connection steps and fields here once confirmed: the label in the Connection type field, and the fields in the Create a connection box. The developer documentation says access uses a Technical Account with OAuth Server-to-Server authentication, so the fields may match the AEM Assets Server-to-Server connection (Client ID, Client Secret, Scopes). Do not publish until confirmed. -->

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
 </tbody> 
</table>

<!-- BECKY CHECK ME: Add the fields for [!UICONTROL Find documents] once confirmed from the module in QA. Also confirm whether this is an action, search, or trigger module, and add the type to the description above. -->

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
 </tbody> 
</table>

<!-- BECKY CHECK ME: Add the fields for [!UICONTROL Get extracted values] once confirmed from the module in QA. Also confirm whether this is an action, search, or trigger module, and add the type to the description above. -->

#### [!UICONTROL Upload a document]

This module uploads a document to [!DNL Analyzer in Acrobat] for processing.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>For instructions about connecting your [!DNL Analyzer in Acrobat] account to Workfront Fusion, see <a href="#connect-analyzer-in-acrobat-to-workfront-fusion" class="MCXref xref">Connect Analyzer in Acrobat to Workfront Fusion</a> in this article.</p> </td> 
  </tr> 
 </tbody> 
</table>

<!-- BECKY CHECK ME: Add the fields for [!UICONTROL Upload a document] once confirmed from the module in QA. Also confirm whether this is an action, search, or trigger module, and add the type to the description above. -->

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
 </tbody> 
</table>

<!-- BECKY CHECK ME: Add the fields for [!UICONTROL Find relevant attributes] once confirmed from the module in QA. Also confirm whether this is an action, search, or trigger module, and add the type to the description above. -->

### Other

* [Make a custom API call](#make-a-custom-api-call)

#### [!UICONTROL Make a custom API call]

This module makes a request to your organization's [!DNL Analyzer in Acrobat] API.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>For instructions about connecting your [!DNL Analyzer in Acrobat] account to Workfront Fusion, see <a href="#connect-analyzer-in-acrobat-to-workfront-fusion" class="MCXref xref">Connect Analyzer in Acrobat to Workfront Fusion</a> in this article.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL URL]</td> 
   <td><p>Enter a path relative to your organization's [!DNL Analyzer in Acrobat] base URL.</p></td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Method]</td> 
   <td><p>Select the HTTP request method you want to use for the API call. For more information, see <a href="/help/workfront-fusion/references/modules/http-request-methods.md" class="MCXref xref">HTTP request methods</a>.</p></td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Headers]</td> 
   <td>
    <p>Add the headers of the request in the form of a standard JSON object. For example, <code>{"Content-type":"application/json"}</code></p>
    <p>Workfront Fusion adds authorization headers automatically.</p>
   </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Query String]</td> 
   <td><p>Enter the request query string.</p></td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Body]</td> 
   <td><p>Add the body content for the API call in the form of a standard JSON object.</p></td> 
  </tr> 
 </tbody> 
</table>

<!-- BECKY CHECK ME: Confirm the fields of the Make a custom API call module. The rows above are the standard fields for this module in other connectors. Confirm the exact labels (for example, URL or Path), the base URL that the path is relative to, and which headers Fusion adds automatically. -->
