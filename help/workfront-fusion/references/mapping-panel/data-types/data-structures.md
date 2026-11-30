---
title: Data structures
description: A data structure is a document that describes in detail the format of the data being transferred to Adobe Workfront Fusion. Based on this document, the scenario editor is able to figure out which module returns or receives which kind of data. The data structure documents are most commonly used for serializing/parsing data formats such as JSON, XML, CSV and others.
author: Becky
feature: Workfront Fusion
exl-id: 93abf8a5-a3a1-448e-834b-1cc81b88036b
TQID: 'https://experienceleague.adobe.com/e8cGFEEP3-wxExVZNNRG8bf-6CbpN56xGTGbHSV6MVg'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
---
# Data structures

A data structure is a document or pattern that describes in detail the format of the data being processed in Adobe Workfront Fusion. Based on this document, the scenario editor is able to figure out which module returns or receives which kind of data. The data structure documents are most commonly used for serializing/parsing data formats such as JSON, XML, CSV and others.

You can create a data structure from the Data structures page, or in the settings of the module that requires data structure specification. For more information, see [View and manage data structures](#view-and-manage-data-structures) in this article.

Supported data types are described in the [Data types](/help/workfront-fusion/references/mapping-panel/data-types/item-data-types.md) article.


## View and manage data structures

The Data structures page lists the data structures that your team owns. For each structure, the list shows the structure's name, its ID, and whether Strict mode is enabled.

To view and manage data structures:

1. Click **[!UICONTROL Data structures]** in the left panel.
1. (Optional) To create a data structure, click the button for creating a structure on the page.
1. (Optional) To find a structure, enter its name or ID in the **[!UICONTROL Search]** field.
1. (Optional) To show only the structures that have Strict mode enabled or disabled, filter the list by Strict mode.
1. (Optional) To see a structure's fields and nested content without opening the editor, select **[!UICONTROL View structure]** for that structure.
1. (Optional) To see where a structure is used, select **[!UICONTROL View dependents]** for that structure.

   The data stores and scenarios that reference the structure are listed. Click a data store or scenario to open it.

1. (Optional) To change a structure's fields or Strict setting, edit the structure.

   If existing data stores or scenarios might be affected by the change, a warning appears before you save it.

1. (Optional) To delete a structure, select **[!UICONTROL Delete]** for that structure. The following rules apply:

   * You cannot delete a structure that a data store uses.
   * If scenarios use the structure, a warning appears. To continue, select **[!UICONTROL Delete anyway]**.
   * If Fusion cannot check whether the structure is in use, it does not delete the structure.

1. (Optional) To delete several structures at once, select the structures, then delete them together.

   Fusion skips the structures that cannot be deleted. When it finishes, a summary lists what was deleted, what was skipped, and what failed.

<!-- BECKY CHECK ME: The request does not give the labels or locations of the controls. Confirm the label of the button that creates a structure, how the Strict mode filter works and what it is called, where View structure, View dependents, Edit, and Delete appear (for example, in a row menu), how you select several structures, and the label of the button that deletes them. Also confirm that the page was previously documented as the Data structure overview section, and add screenshots if needed. -->

## Data structure generator

You don't always need to create data structures. Workfront Fusion can generate data structures from existing data. You provide a data sample, and then the generator automatically creates a data structure based on that data sample. You can then manually modify the created data structure if necessary.

To generate a data structure, see [Set up the data structure](/help/workfront-fusion/create-scenarios/map-data/data-stores.md#set-up-the-data-structure) in the article Data stores.

![Data structure generator](assets/data-structure-generator-350x341.jpg)
