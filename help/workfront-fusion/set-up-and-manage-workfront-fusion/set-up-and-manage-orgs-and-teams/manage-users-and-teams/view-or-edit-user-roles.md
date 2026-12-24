---
title: Manage Adobe Workfront Fusion users in your organization
description: Manage Adobe Workfront Fusion users in your organization
author: Becky
feature: Workfront Fusion
exl-id: 32c221fa-856b-4921-9fa6-5e60f2aa08cd
TQID: 'https://experienceleague.adobe.com/XdJ9BXb-lRUhJG-8ThzonprCyEEAIk--hKzVlfHJm4Q'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
---
# View or edit user roles 

Adobe Workfront Fusion administrators can manage user roles inside Workfront Fusion.


>[!NOTE]
>
>If your organization is currently in the process of moving to the Adobe Admin Console, you cannot manage users in Workfront (adding or deleting users.) You can perform these actions in the Adobe Admin Console after your migration is complete.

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
  <tr data-mc-conditions=""> 
   <td role="rowheader">Access level configurations</td> 
   <td> 
     <p>You must be a Workfront Fusion administrator for your organization.</p>
     <p>You must be a Workfront Fusion administrator for your team.</p>
   </td> 
  </tr> 
 </tbody> 
</table>

For more detail about the information in this table, see [Access requirements in documentation](/help/workfront-fusion/references/licenses-and-roles/access-level-requirements-in-documentation.md).

+++

## View or edit user roles for an organization

Adobe Workfront Fusion administrators can view and update user roles for an organization.

1. While logged in as a Workfront Fusion administrator, select **[!UICONTROL Org overview]** in the left navigation.
1. Select the **[!UICONTROL Users]** tab to view each user's organization role in the **[!DNL Role]** column.

>[!NOTE]
>
>For organizations managed in the Adobe Admin Console, organization roles are read-only in Workfront Fusion and must be updated in the Adobe Admin Console.

### Considerations when adding or changing organization Owners

Your organization can have more than one Owner. 

When assigning a user to or from an Owner role, consider the following. 

* Only an Owner can assign the Owner role, or assign another role to a current Owner.
* Only Admins can be upgraded to Owner.
* If there is only one Owner, that Owner role cannot be changed or removed.
* If there is only one Owner, that Owner cannot be deleted if there are other users in the organization.
* When an Admin is assigned an Owner role, they automatically become Admin in all teams within the org.
* When an Owner is assigned to another role, that user automatically becomes a Team Member in all teams.
* When a new team is created, all organization Owners automatically have access to the team through the organization (displayed as **Organization owner** in the team's Users table).

## View or edit user roles for a team

Adobe Workfront Fusion administrators and team administrators can view and update user roles.

>[!NOTE]
>
>In addition to the predefined roles, a team can have custom roles. For information about creating and managing custom roles, see [View and manage team roles](/help/workfront-fusion/set-up-and-manage-workfront-fusion/set-up-and-manage-orgs-and-teams/manage-users-and-teams/view-and-manage-team-roles.md).

1. While logged in as a Workfront Fusion administrator or team administrator, select the team you want to manage, then select **[!UICONTROL Team overview]** in the left navigation.
1. Select the **[!UICONTROL Users]** tab.
1. (Optional) To update the role of a user in the team, click the dropdown in the **[!DNL Role]** column in the row of that user, then select the new role.

