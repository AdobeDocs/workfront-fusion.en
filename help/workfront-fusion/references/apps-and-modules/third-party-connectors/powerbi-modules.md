---
title: Power BI modules
description: Adobe Workfront Fusion requires an Adobe Workfront Fusion license in addition to an Adobe Workfront license.
author: Becky
feature: Workfront Fusion
exl-id: 73eb70e1-3f3d-419d-9cde-3ec3cda224f8
TQID: 'https://experienceleague.adobe.com/JYHqJHWDLrc6DDe6L8UwgKUCU0nxXib0ESCGYdMz4nQ'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
---
# [!DNL Power BI] Modules

[!DNL Power BI] is an application that allows you to visualize and present data to your stakeholders. It can take data from a variety of sources.

>[!NOTE]
>
>Workfront Fusion is not a data source. While Workfront Fusion can create and use data sources, it does not store your data.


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
   <p>If your organization has a Select or Prime Workfront package that does not include Workfront Automation and Integration, your organization must purchase Adobe Workfront Fusion.</li></ul>
   </td> 
  </tr>
 </tbody> 
</table>

For more detail about the information in this table, see [Access requirements in documentation](/help/workfront-fusion/references/licenses-and-roles/access-level-requirements-in-documentation.md).

For information on Adobe Workfront Fusion licenses, see [Adobe Workfront Fusion licenses](/help/workfront-fusion/set-up-and-manage-workfront-fusion/licensing-operations-overview/license-automation-vs-integration.md).

+++

## Microsoft Power BI API information

The Microsoft Power BI connector uses the following:

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Base URL</td> 
   <td> https://api.powerbi.com/v1.0</td> 
  </tr> 
  <tr> 
   <td role="rowheader">API version</td> 
   <td> v1.0 </td> 
  </tr> 
  <tr> 
   <td role="rowheader">API tag</td> 
   <td>v1.0.2</td> 
  </tr>
 </tbody> 
 </table>

## Connect [!DNL Power BI] to Workfront Fusion {#connect-power-bi-to-workfront-fusion}

* [Connect Power BI to Workfront Fusion using a personal account](#connect-power-bi-to-workfront-fusion-using-a-personal-account)
* [Connect Power BI to Workfront Fusion using a service principal](#connect-power-bi-to-workfront-fusion-using-a-service-principal)

### Connect Power BI to Workfront Fusion using a personal account

For instructions about connecting your [!DNL Power BI] account to Workfront Fusion with a personal account, see [Create a connection to Adobe Workfront Fusion - Basic instructions](/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md).

### Connect Power BI to Workfront Fusion using a service principal

You can create a connection that uses a service principal (an Application API connection) instead of a personal account. This is useful when you want the connection to run as an application or service identity rather than a specific person. This may be useful so the integration doesn't break if, for example, that person leaves the company or changes their password.

+++ Expand to view instructions for connecting Power BI to Adobe Workfront Fusion using a service principal.

>[!IMPORTANT]
>
>This connection type is available for all [!DNL Power BI] modules except the modules in the [Apps](#apps) category. The Apps modules do not support service principal authentication. To use them, create a connection with a personal account.

* [Prerequisites to connecting Power BI to Workfront Fusion using a service principal](#prerequisites-to-connecting-power-bi-to-workfront-fusion-using-a-service-principal)
* [Create the app registration in Microsoft Entra ID](#create-the-app-registration-in-microsoft-entra-id-service-principal)
* [Create a client secret](#create-a-client-secret-service-principal)
* [Collect your connection details](#collect-your-connection-details-service-principal)
* [Give the service principal access to Power BI](#give-the-service-principal-access-to-power-bi)
* [Create the connection](#create-the-connection-service-principal)

#### Prerequisites to connecting Power BI to Workfront Fusion using a service principal

To create this connection, you need the following:

* **Global Administrator** or **Application Administrator** access in Microsoft Entra ID, to register the app. If you do not have this access, ask someone on your IT or identity team to complete that step for you.
* Administrator access to Power BI, to give the service principal access to your Power BI content. This is often a different person than the person that manages Microsoft Entra ID.

#### Create the app registration in Microsoft Entra ID (Service principal) {#create-the-app-registration-in-microsoft-entra-id-service-principal}

1. Sign in to the [!DNL Microsoft Entra] admin center.
1. Go to **[!UICONTROL App registrations]** > **[!UICONTROL New registration]**.
1. Give the app a clear, recognizable name. For example, `Workfront Fusion Power BI Integration`.
1. Leave **[!UICONTROL Redirect URI]** blank. This connection does not involve anyone signing in through a browser.
1. Select **[!UICONTROL Register]**.
1. Continue to [Create a client secret](#create-a-client-secret-service-principal).

#### Create a client secret {#create-a-client-secret-service-principal}

1. In your new app registration, go to **[!UICONTROL Certificates & secrets]**.
1. Select **[!UICONTROL New client secret]**, add a description, and choose an expiry period.
1. Select **[!UICONTROL Add]**.
1. Copy the secret's **[!UICONTROL Value]** immediately. It is displayed only once. If you navigate away before copying it, you must create a new one.
1. Continue to [Collect your connection details](#collect-your-connection-details-service-principal).

#### Collect your connection details (Service principal) {#collect-your-connection-details-service-principal}

1. From the app registration's **[!UICONTROL Overview]** page, note the following values. You enter these when creating the connection in the module.

   <table style="table-layout:auto">
    <col>
    <col>
    <tbody>
     <tr>
      <td role="rowheader">[!UICONTROL Tenant ID]</td>
      <td>On the Overview page, labeled <b>Directory (tenant) ID</b>.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Client ID]</td>
      <td>On the Overview page, labeled <b>Application (client) ID</b>.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Client Secret]</td>
      <td>The value you copied in <a href="#create-a-client-secret-service-principal" class="MCXref xref">Create a client secret</a>.</td>
     </tr>
    </tbody>
   </table>

1. Continue to [Give the service principal access to Power BI](#give-the-service-principal-access-to-power-bi).

#### Give the service principal access to Power BI

Registering the app in Microsoft Entra ID only creates its identity. It does not yet give the app any access to your [!DNL Power BI] data. You grant that access in [!DNL Power BI].

For instructions, see the Power BI documentation.

#### Create the connection {#create-the-connection-service-principal}

1. In a [!DNL Power BI] module, click **[!UICONTROL Add]** next to the [!UICONTROL Connection] field to open the **[!UICONTROL Create a connection]** box.
1. In the [!UICONTROL Connection type] field, select **[!UICONTROL Microsoft Power BI (Application API)]**.
1. Fill out the following fields:

   <table style="table-layout:auto">
    <col>
    <col>
    <tbody>
     <tr>
      <td role="rowheader">[!UICONTROL Connection name]</td>
      <td>Enter a name for the connection that you are creating.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Tenant ID]</td>
      <td>Enter the <b>Directory (tenant) ID</b> from the app registration's Overview page.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Client ID]</td>
      <td>Enter the <b>Application (client) ID</b> from the app registration's Overview page.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Client Secret]</td>
      <td>Enter the client secret value you copied in <a href="#create-a-client-secret-service-principal" class="MCXref xref">Create a client secret</a>.</td>
     </tr>
    </tbody>
   </table>

1. Click **[!UICONTROL Continue]** to save the connection and return to the module.

   If everything is set up correctly, the connection validates successfully.

+++

## [!DNL Power BI] modules and their fields

When you configure [!DNL Power BI], Workfront Fusion displays the fields listed below. Along with these, additional fields might display, depending on factors such as your access level in the app or service. A bold title in a module indicates a required field.

If you see the map button above a field or function, you can use it to set variables and functions for that field. For more information, see [Map information from one module to another in Adobe Workfront Fusion](/help/workfront-fusion/create-scenarios/map-data/map-data-from-one-to-another.md).

![Map toggle](/help/workfront-fusion/references/apps-and-modules/assets/map-toggle-350x74.png)

* [Dashboards](#dashboards)
* [Reports](#reports)
* [Dataset](#dataset)
* [Apps](#apps)
* [Other](#other)

### Dashboards

* [Create a Dashboard](#create-a-dashboard)
* [Get a Dashboard](#get-a-dashboard)
* [Get a Dashboard Tile](#get-a-dashboard-tile)
* [List Dashboard Tiles](#list-dashboard-tiles)
* [List Dashboards](#list-dashboards)

#### [!UICONTROL Create a Dashboard]

This action module creates a new dashboard.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>For instructions about connecting your [!DNL Power BI] account to Workfront Fusion, see <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Create a connection to Adobe Workfront Fusion - Basic instructions</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Name]</td>
      <td>Enter or map a name for the Dashboard.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Group ID]  </td>
      <td>Select or map the ID of the Group that will own the new Dashboard.</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL Get a Dashboard]

This action module retrieves metadata of a specified dashboard.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>For instructions about connecting your [!DNL Power BI] account to Workfront Fusion, see <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Create a connection to Adobe Workfront Fusion - Basic instructions</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Enter a Dashboard ID]</td>
      <td>
        <p>Select or map the option to choose the dashboard that you want to retrieve metadata for.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Dashboard ID]</td>
      <td>
        <p>Enter or map the ID of the dashboard that you want to retrieve metadata for.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Group ID]  </td>
      <td>Select or map the ID of the Group that owns the dashboardsthat you want to retrieve metadata for.</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL Get a Dashboard Tile]

This action module retrieves metadata of a specified dashboard tile.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>For instructions about connecting your [!DNL Power BI] account to Workfront Fusion, see <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Create a connection to Adobe Workfront Fusion - Basic instructions</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Enter a Dashboard ID]</td>
      <td>
        <p>Select or map the option to choose the dashboard details you want to retrieve.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Dashboard ID]</td>
      <td>
        <p>Enter or map the ID of the dashboard that you want to retrieve details for.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Tile ID]</td>
      <td>Enter or map the ID of the [!DNL Power BI] tile you want to retrieve details for.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Group ID]  </td>
      <td>Select or map the ID of the Group that owns the tile you want to retrieve.</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL List Dashboard Tiles]

This search module retrieves a list of dashboard tiles.

<table>
<col/>
<col/>
<tbody>
  <tr>
    <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>For instructions about connecting your [!DNL Power BI] account to Workfront Fusion, see <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Create a connection to Adobe Workfront Fusion - Basic instructions</a></p> </td> 
  </tr>
  <tr>
    <td role="rowheader">[!UICONTROL Enter a Dashboard ID]</td>
    <td>
      <p>Select or map the option to choose the dashboard whose tiles you want to list.</p>
    </td>
  </tr>
  <tr>
    <td role="rowheader">[!UICONTROL Dashboard ID]</td>
    <td>
      <p>Enter or map the ID of the dashboard that contains the tiles you want to list.</p>
    </td>
  </tr>
  <tr>
    <td role="rowheader">[!UICONTROL Group ID]  </td>
    <td>Select or map the ID of the Group that owns the dashboards that contains the tiles you want to list.</td>
  </tr>
  <tr>
    <td role="rowheader">[!UICONTROL Limit]  </td>
    <td>
      <p>Enter or map the maximum number of records you want the module to return during each scenario execution cycle.</p>
    </td>
  </tr>
</tbody>
</table>

#### [!UICONTROL List Dashboards]

This search module retrieves a list of dashboards.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>For instructions about connecting your [!DNL Power BI] account to Workfront Fusion, see <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Create a connection to Adobe Workfront Fusion - Basic instructions</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Group ID]  </td>
      <td>
        <p>Select or map the ID of the Group that owns the dashboards you want to list.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Limit]  </td>
      <td>
        <p>Enter or map the maximum number of records you want the module to return during each scenario execution cycle.</p>
      </td>
    </tr>
  </tbody>
</table>

### Reports

* [Copy a Report](#copy-a-report)
* [Delete a Report](#delete-a-report)
* [Get a Report](#get-a-report)
* [List Reports](#list-reports)

#### [!UICONTROL Copy a Report]

This action module copies an existing report.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>For instructions about connecting your [!DNL Power BI] account to Workfront Fusion, see <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Create a connection to Adobe Workfront Fusion - Basic instructions</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Enter a Report ID]</td>
      <td>
        <p>Select or map the option to choose the report that you want to copy.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Report ID]</td>
      <td>
        <p>Enter or map the ID of the report that you want to copy.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Group ID]  </td>
      <td>Select or map the ID of the Group that owns the report that you want to copy.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL New Copied Report Name]</td>
      <td>Enter or map a name for the new report.</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL Delete a Report]

This action module deletes a report.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>For instructions about connecting your [!DNL Power BI] account to Workfront Fusion, see <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Create a connection to Adobe Workfront Fusion - Basic instructions</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Enter a Report ID]</td>
      <td>
        <p>Select or map the option to choose the report that you want to delete.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Report ID]</td>
      <td>
        <p>Enter or map the ID of the report that you want to delete.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Group ID]  </td>
      <td>Select or map the ID of the Group that owns the report that you want to delete.</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL Get a Report]

This action module retrieves metadata of a specified report.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>For instructions about connecting your [!DNL Power BI] account to Workfront Fusion, see <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Create a connection to Adobe Workfront Fusion - Basic instructions</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Enter a Report ID]</td>
      <td>
        <p>Select or map the option to choose the report that you want to retrieve metadata for.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Report ID]</td>
      <td>
        <p>Enter or map the ID of the report that you want to retrieve metadata for.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Group ID]  </td>
      <td>Select or map the ID of the Group that owns the report that you want to retrieve metadata for.</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL List Reports]

This search module retrieves a list of reports.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>For instructions about connecting your [!DNL Power BI] account to Workfront Fusion, see <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Create a connection to Adobe Workfront Fusion - Basic instructions</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Group ID]  </td>
      <td>
        <p>Select or map the ID of the Group that owns the reports you want to list.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Limit]  </td>
      <td>
        <p>Enter or map the maximum number of records you want the module to return during each scenario execution cycle.</p>
      </td>
    </tr>
  </tbody>
</table>


### Dataset

* [Add/Delete Rows in a Dataset Table](#add-or-delete-rows-in-a-dataset-table)
* [Create a Dataset](#create-a-dataset)
* [Delete a Dataset](#delete-a-dataset)
* [Get a Dataset](#get-a-dataset)
* [List Datasets](#list-datasets)
* [Refresh a Dataset](#refresh-a-dataset)

#### [!UICONTROL Add or Delete Rows in a Dataset Table]

This action module adds or deletes rows of a specified push dataset table.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>For instructions about connecting your [!DNL Power BI] account to Workfront Fusion, see <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Create a connection to Adobe Workfront Fusion - Basic instructions</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Enter a table]</td>
      <td>Select or map the option to select the dataset that contains the table you want to adjust.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Dataset ID]</td>
      <td>Enter or map the ID of the dataset that contains the rows you want to add or delete.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Table Name]  </td>
      <td>
        <p>Enter or map the name of the table that contains the rows you want to add or delete.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Group ID]  </td>
      <td>Enter or map the ID of the group that owns the dataset.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Select the Action]</td>
      <td>
        <p>Select or map the action that you want to perform.</p>
        <ul>
          <li>
            <p>[!UICONTROL Add rows]</p>
          </li>
          <li>
            <p>[!UICONTROL Delete All Rows]</p>
          </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Rows]</td>
      <td>
        <p>Add the row fields.</p>
        <ul>
          <li>
            <p><b>[!UICONTROL Key]</b>
            </p>
            <p>Enter or map the key name.</p>
          </li>
          <li>
            <p><b>[!UICONTROL Field Type]</b>
            </p>
            <p>Select or map the field type:</p>
            <ul>
              <li>
                <p>Boolean</p>
              </li>
              <li>
                <p>Date</p>
              </li>
              <li>
                <p>Text</p>
              </li>
              <li>
                <p>Number</p>
              </li>
            </ul>
          </li>
          <li>
            <p>[!UICONTROL Value]</p>
            <p>Enter or map the key value.</p>
          </li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL Create a Dataset]

This action module creates a new dataset.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>For instructions about connecting your [!DNL Power BI] account to Workfront Fusion, see <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Create a connection to Adobe Workfront Fusion - Basic instructions</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Name]</td>
      <td>Enter or map a name for the dataset.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Group ID]  </td>
      <td>Select or map the ID of the Group that will own the new dataset.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Default Mode]</td>
      <td>
        <p>Select or map the default mode for the dataset:</p>
        <ul>
          <li>
            <p><b>[!UICONTROL As Azure]</b>: A dataset with a live connection to [!DNL Azure Analysis Service]</p>
          </li>
          <li>
            <p><b>[!UICONTROL As on Prem]</b>: A dataset with a live connection to [!DNL On-premise Analysis] Service</p>
          </li>
          <li>
            <p><b>[!DNL Push]</b>:  A dataset that allows programmatic access for pushing data into [!DNL Power BI]</p>
          </li>
          <li>
            <p><b>[!DNL Push Streaming]</b>: A dataset that supports data streaming and allows programmatic access for pushing data into [!DNL Power BI]</p>
          </li>
          <li>
            <p><b>[!DNL Streaming]</b>: A dataset that supports data streaming</p>
          </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Tables]</td>
      <td>Add tables to the dataset. For fields, see <a href="#Table" class="MCXref_0">Table fields</a></td>
    </tr>
    <tr>
      <td role="rowheader">[!DNL Data sources]</td>
      <td>Add the data sources. For fields, see <a href="#Data" class="MCXref_0">Data sources fields</a>.</td>
    </tr>
    <tr>
      <td role="rowheader">[!DNL Default Retention Policy]  </td>
      <td>
        <p>Select or map the intentional policy for the dataset:</p>
        <ul>
          <li>
            <p>[!UICONTROL None]</p>
          </li>
          <li>
            <p>[!UICONTROL Basic FIFO]</p>
          </li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

##### Table fields

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Name]</td>
      <td>
        <p>  Enter or map a name for the table.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Columns]</td>
      <td>
        <p>Add the columns:</p>
        <ul>
          <li>
            <p><b>[!UICONTROL Name]</b>
            </p>
            <p>Enter (map) a column name.</p>
          </li>
          <li>
            <p><b>[!UICONTROL Data Type]</b>
            </p>
            <p>Select or map the data type:</p>
            <ul>
              <li>
                <p>[!UICONTROL String]</p>
              </li>
              <li>
                <p>[!UICONTROL Integer]</p>
              </li>
              <li>
                <p>[!UICONTROL Boolean]</p>
              </li>
              <li>
                <p>[!UICONTROL Date Time]</p>
              </li>
            </ul>
          </li>
          <li>
            <p><b>[!UICONTROL Format String]</b>
            </p>
            <p>Enter (map) the format string.</p>
          </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Rows]</td>
      <td>Enter or map row details.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Measures]</td>
      <td>Add the measure for the tables.</td>
    </tr>
  </tbody>
</table>

##### Data sources fields

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Database]  </td>
      <td>
        <p>Enter or map the database that you want to use.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Server]  </td>
      <td>
        <p>Enter or map the name of the server you want to use.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL URL]  </td>
      <td>
        <p>Enter or map the URL that you want to use.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Data source ID]</td>
      <td>
        <p>  Enter or map the ID of the data source.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Data source Type]  </td>
      <td>
        <p>Select or map the data source type. Example: SQL.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Gateway ID]  </td>
      <td>Enter or map the ID of the gateway you want to use.</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL Delete a Dataset]

This action module deletes a dataset.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>For instructions about connecting your [!DNL Power BI] account to Workfront Fusion, see <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Create a connection to Adobe Workfront Fusion - Basic instructions</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Enter a Report ID]</td>
      <td>
        <p>Select or map the option to choose the dataset that you want to delete.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Report ID]</td>
      <td>
        <p>Enter or map the ID of the dataset that you want to delete.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Group ID]  </td>
      <td>Select or map the ID of the Group that owns the dataset that you want to delete.</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL Get a Dataset]

This action module retrieves metadata of a specified dataset.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>For instructions about connecting your [!DNL Power BI] account to Workfront Fusion, see <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Create a connection to Adobe Workfront Fusion - Basic instructions</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Enter a Report ID]</td>
      <td>
        <p>Select or map the option to choose the report that you want to retrieve metadata for.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Report ID]</td>
      <td>
        <p>Enter or map the ID of the dataset that you want to retrieve metadata for.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Group ID]  </td>
      <td>Select or map the ID of the Group that owns the dataset that you want to retrieve metadata for.</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL List Datasets]

This search module retrieves a list of datasets.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>For instructions about connecting your [!DNL Power BI] account to Workfront Fusion, see <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Create a connection to Adobe Workfront Fusion - Basic instructions</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Group ID]  </td>
      <td>Select or map the ID of the Group that owns the report that you want to retrieve metadata for.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Limit]</td>
      <td>
        <p>Enter or map the maximum number of records you want the module to return during each scenario execution cycle.</p>
      </td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL Refresh a Dataset]

This action module refreshes a specified dataset.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>For instructions about connecting your [!DNL Power BI] account to Workfront Fusion, see <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Create a connection to Adobe Workfront Fusion - Basic instructions</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Enter a dataset]</td>
      <td>Select or map the option to select the dataset that you want to refresh.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Dataset ID]</td>
      <td>Enter or map the ID of the dataset that you want to refresh.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Table Name]  </td>
      <td>
        <p>Enter or map the name of the table that contains the rows you want to add or delete.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Group ID]  </td>
      <td>Enter or map the ID of the group that owns the dataset.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Notify Option]  </td>
      <td>
        <p>Select or map the option to notify:</p>
        <ul>
          <li>
            <p>[!UICONTROL Mail on Completion]</p>
          </li>
          <li>
            <p>[!UICONTROL Mail on Failure]</p>
          </li>
          <li>
            <p>[!UICONTROL No Notification]</p>
          </li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

### Apps

>[!NOTE]
>
>The Apps modules do not support the service principal connection type. For more information, see [Connect Power BI to Workfront Fusion using a service principal](#connect-power-bi-to-workfront-fusion-using-a-service-principal).

* [Get an App](#get-an-app)
* [Get an App's Dashboard](#get-an-apps-dashboard)
* [Get an App's Report](#get-an-apps-report)
* [List App's Dashboards](#list-apps-dashboards)
* [List App's Reports](#list-apps-reports)
* [List Apps](#list-apps)
* [Watch Apps](#watch-apps)

#### [!UICONTROL Get an App]

This action module retrieves metadata of a specified app.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>For instructions about connecting your [!DNL Power BI] account to Workfront Fusion, see <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Create a connection to Adobe Workfront Fusion - Basic instructions</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL App ID]  </td>
      <td>
        <p>Select or map the ID of the app you want to retrieve.</p>
      </td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL Get an App's Dashboard]

This action module retrieves metadata of a specified app's dashboard.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>For instructions about connecting your [!DNL Power BI] account to Workfront Fusion, see <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Create a connection to Adobe Workfront Fusion - Basic instructions</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL App ID]  </td>
      <td>
        <p>Select or map the ID of the app that contains the dashboard you want to retrieve.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Report ID]</td>
      <td>
        <p>  Select or map the ID of the dashboard you want to retreive.</p>
      </td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL Get an App's Report]

This action module retrieves metadata of a specified app's report.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>For instructions about connecting your [!DNL Power BI] account to Workfront Fusion, see <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Create a connection to Adobe Workfront Fusion - Basic instructions</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL App ID]  </td>
      <td>
        <p>Select or map the ID of the app that contains the report you want to retrieve.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Report ID]</td>
      <td>
        <p>  Select or map the ID of the report you want to retreive.</p>
      </td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL List Apps]

This search module retrieves a list of all apps installed.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>For instructions about connecting your [!DNL Power BI] account to Workfront Fusion, see <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Create a connection to Adobe Workfront Fusion - Basic instructions</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Limit]  </td>
      <td>
        <p>Enter or map the maximum number of records you want the module to return during each scenario execution cycle.</p>
      </td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL List App's Dashboards]

This search module retrieves a list of dashboards from a specified app.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>For instructions about connecting your [!DNL Power BI] account to Workfront Fusion, see <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Create a connection to Adobe Workfront Fusion - Basic instructions</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL App ID]</td>
      <td>Select or map the ID of the app that you want to list dashboards from.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Limit]  </td>
      <td>
        <p>Enter or map the maximum number of records you want the module to return during each scenario execution cycle.</p>
      </td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL List App's Reports]

This search module retrieves a list of all reports from the specified app.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>For instructions about connecting your [!DNL Power BI] account to Workfront Fusion, see <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Create a connection to Adobe Workfront Fusion - Basic instructions</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL App ID]</td>
      <td>Select or map the ID of the app that you want to list reports from.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Limit]  </td>
      <td>
        <p>Enter or map the maximum number of records you want the module to return during each scenario execution cycle.</p>
      </td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL Watch Apps]

This trigger module starts a scenario when an app is updated.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>For instructions about connecting your [!DNL Power BI] account to Workfront Fusion, see <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Create a connection to Adobe Workfront Fusion - Basic instructions</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Limit]  </td>
      <td>
        <p>Enter or map the maximum number of records you want the module to return during each scenario execution cycle.</p>
      </td>
    </tr>
  </tbody>
</table>

### Other

#### [!UICONTROL Make an API Call]

This action module performs an API call to the [!DNL Power BI] API.

<table style="table-layout:auto"> 
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>For instructions about connecting your [!DNL Power BI] account to Workfront Fusion, see <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Create a connection to Adobe Workfront Fusion - Basic instructions</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">
        <p>[!UICONTROL Path]</p>
      </td>
      <td>
        <p>Enter a path relative to <code>https://api.powerbi.com</code>. Example: <code>/v1.0/myorg/datasets</code>.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">
        <p>[!UICONTROL Method]</p>
      </td>
      <td>
        <p>Select the [!UICONTROL HTTP] request method you need to configure the API call. For more information, see [!UICONTROL HTTP] request methods.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Headers]</td>
      <td>
        <p>Add the headers of the request in the form of a standard JSON object.</p>
        <p>For example, <code>{"Content-type":"application/json"}</code></p>
        <p>Workfront Fusion adds authorization headers and x-api-key headers automatically.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Query String]  </td>
      <td>
        <p>Enter the request query string.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Body]</td>
   <td> <p>Add the body content for the API call in the form of a standard JSON object.</p> <p>Note:  <p>When using conditional statements such as <code>if</code> in your JSON, put the quotation marks outside of the conditional statement.</p> 
     <div class="example" data-mc-autonum="<b>Example: </b>"> 
      <p> <img src="/help/workfront-fusion/references/apps-and-modules/assets/quotes-in-json-350x120.png" style="width: 350;height: 120;"> </p> 
     </div> </p> </td>     </tr>
  </tbody>
</table>
