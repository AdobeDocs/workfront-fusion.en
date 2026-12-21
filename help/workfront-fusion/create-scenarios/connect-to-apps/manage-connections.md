---
product-previous: workfront-fusion
product-area: workfront-integrations
navigation-topic: connections-annd-webhooks
title: Manage connections
description: For most apps, it is necessary to create a connection, through which Adobe Workfront Fusion can communicate with the given third-party service according to the settings of the specific scenario.
author: Becky
feature: Workfront Fusion
exl-id: 26d7caad-8e12-4f04-ac7c-f71686c90ee6
TQID: 'https://experienceleague.adobe.com/P-zEd2tJCk9-uzE1xW6COpTCdFJiIq4NwGRLDdpCSVU'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: f48b5020-b9cd-4d99-bc6e-42c35e90c1f8
    internal-label: Integrations
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
---
# Manage connections

A connection represents the authorization and permissions that Fusion uses to access the application. You can create one or more connections for each application, and can use the same connection in multiple modules or scenarios. 

You can manage these connections in the Connections area.

For more information on connections, see [Connection overview](/help/workfront-fusion/get-started-with-fusion/understand-fusion/connection-overview.md).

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
   <p>Connector-based (legacy): To connect to applications outside the Workfront family of products, you must have Workfront Fusion for Work Automation and Integration </p>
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

## View and manage connections

You can manage all connections from the Connections area. 

>[!NOTE]
>
>Connections are owned by teams. If you cannot find the connection you are looking for, check that you are viewing the correct team.
>
>To select a new team, click the team name in the left navigation and select a new team.

1. To open the Connections area, click **Connections** ![Connections icon](assets/connections-icon.png) in the left navigation.
1. Locate the connection you want to manage, then perform one or more of the following steps in the line for that connection.
1. (Optional) Assign an environment and connection type by clicking the **Environment** and **Type** dropdowns and selecting an option.
1. (Optional) To view which permissions were given to Workfront Fusion for the connection, click the View icon ![View connection permissions](assets/view-connection-permissions.png) for that connection.
1. (Optional) To rename a connection, highlight the connection name and type the new name.
1. (Optional) To change the settings of a connection, such as a password, client secret, or Vault DNS, check the checkbox next to the connection, then click **Edit** near the bottom of the screen. For more information, see [Edit a connection](#edit-a-connection).
1. (Optional) To reauthorize a connection, check the checkbox next to the connection, then click **Reauthorize** near the bottom of the screen.
1. (Optional) To delete a connection, check the checkbox next to the connection, click **Delete** near the bottom of the screen, then click **Really?**.
1. (Optional) To verify that the connection to the service was established successfully, check the checkbox next to the connection, then click **Verify** near the bottom of the screen.
1. (Optional) To view active scenarios that use this connection, check the checkbox next to the connection, then click **Fetch Active Scenarios**. You can then click a scenario in the Active scenarios list to go to that scenario.

## Edit a connection

* [Edit a connection](#edit-a-connection-1)
* [Edit, Reauthorize, or Verify](#edit-reauthorize-or-verify)
* [Troubleshooting](#troubleshooting)

The **Edit** action lets you change the settings of an existing Veeva Vault, Adobe Workfront, or Workfront Planning connection, such as a password, client secret, Vault DNS, or Workfront instance, without creating a new connection. Scenarios keep using the same connection, so you do not need to remap anything.

Your changes are saved only after Workfront Fusion confirms that they work. If the new values are rejected, nothing is saved and the connection keeps working with its previous settings.

Edit is currently available only for connections to the following apps. Connections for other apps do not have an Edit action. For the fields you can edit for each connection type, see:

* [Edit a Veeva Vault connection](/help/workfront-fusion/references/apps-and-modules/third-party-connectors/veeva-vault-modules.md#edit-a-veeva-vault-connection)
* [Edit a Workfront connection](/help/workfront-fusion/references/apps-and-modules/adobe-connectors/workfront-modules.md#edit-a-workfront-connection)
* [Edit a Workfront Planning connection](/help/workfront-fusion/references/apps-and-modules/adobe-connectors/workfront-planning-modules.md#edit-a-workfront-planning-connection)

### Edit a connection

>[!IMPORTANT]
>
>* You need permission to view and edit connections in the team. If you do not have this permission, the Edit option is not visible.
>* We recommend having the new field values ready before beginning this process. Password-type fields are never shown. They are always empty in the form and must be entered again, even if you are changing something else.
>* For connection types that open a sign-in window, allow pop-ups for Fusion in your browser.

1. Open the team's **Connections** page.
1. Select the checkbox of the connection you want to change.

   An action bar appears at the bottom of the screen with the options **Edit**, **Verify**, **Reauthorize**, **Fetch Active Scenarios**, and **Delete**.
1. Click **Edit**.

   A form opens with the connection's name as its title and the fields you can change, filled with the current values. Password and secret fields are empty.
1. (Optional) To change advanced fields, select **Show advanced settings**.
1. Change the values, and re-enter any empty required secret.
1. Click **Save**.

   Fusion tests the connection with the new values. This takes a few seconds. 
1. (Conditional) If a sign-in window appears, sign in and approve access. The window closes and Fusion tests the connection.

   If the check succeeds, the form closes, a green check mark appears next to **Edit**, and the list is refreshed. The new settings are saved and are used by all scenarios from their next run.

   If the check fails, the form stays open and shows the reason, for example "Accounts verify failed" or an error from Veeva or Adobe. Nothing has been saved. Correct the values and click **Save** again, or click **Close** to keep the previous settings.

>[!TIP]
>
>Before you edit a connection, click **Fetch Active Scenarios** to see which scenarios use it. The edit does not change those scenarios, but they use the new settings from their next run.

### Edit, Reauthorize, or Verify

| Action | Use it when | What it does |
| --- | --- | --- |
| Edit | A setting changed: a new password or client secret, a different Vault DNS or profile, another Workfront instance or lane, or different scopes. | Lets you change the settings, checks the new values, and saves them only if the check succeeds. |
| Reauthorize | The settings are still correct, but the authorization expired or was revoked. | Signs in again with the current settings. Nothing can be changed. |
| Verify | You only want to know whether the connection works. | Tests the connection with its current settings. Nothing is changed. |

### Troubleshooting for connection editing

| Symptom | Cause and solution |
| --- | --- |
| The Edit option is not visible | The connection is not for Veeva Vault, Adobe Workfront, or Workfront Planning, or you do not have permission to edit connections in this team. |
| The form shows "There is nothing to configure in this connection." | The connection type has no editable fields. |
| The form shows "Accounts verify failed" or an error from Veeva or Adobe | The new values were rejected, for example a wrong password or secret, Vault DNS, profile, instance name, or lane. Nothing was saved. Correct the values and save again. |
| Nothing happens after you click Save for a sign-in connection | The browser blocked the sign-in window. Allow pop-ups for Fusion and save again. |
| You closed the sign-in window without finishing | Nothing was saved, and the connection keeps its previous settings. The form may still report that the connection was verified, because Fusion tests the unchanged connection. Open Edit again to apply the change. |
| Saving takes several seconds | This is expected. Fusion tests the connection with the new values before saving. |

## Renew a connection

Workfront Fusion usually obtains access rights to a given service for an unlimited period of time. Some applications require the access permission to be renewed after a certain period of time. In these cases, Workfront Fusion notifies you via email shortly before its access rights expire.

To renew a connection:

1. To open the Connections area, click **Connections** ![Connections icon](assets/connections-icon.png) in the left navigation.
1. Locate the connection you want to renew.
1. In the line for that connection, check the checkbox next to the connection, then click **Reauthorize** near the bottom of the screen.

## Resources

* For more information on connection metadata, such as environment and type, see [Connection metadata](/help/workfront-fusion/references/connections/connection-metadata.md).
