---
title: The scenario editor
description: The scenario editor allows you to create and edit scenarios in a visual interface.
author: Becky
feature: Workfront Fusion
exl-id: 47ccecf0-751c-4026-96a9-329c33cb6801
TQID: 'https://experienceleague.adobe.com/0NhWgeBcqYtVJ7XKqZ30O1lg3fKSs7YijEhhYBQ-jfg'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
---
# The scenario editor

The scenario editor allows you to create and edit scenarios in a visual interface.

The new scenario editor experience:

![New scenario editor](assets/scenario-editor-new.png)

The classic scenario editor experience

![Scenario editor](assets/scenario-editor.jpg)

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
 </tbody> 
</table>

For more detail about the information in this table, see [Access requirements in documentation](/help/workfront-fusion/references/licenses-and-roles/access-level-requirements-in-documentation.md).

+++

## New and classic experiences

Workfront Fusion is transitioning the scenario editor to a new experience. During this transition, both the classic and new experiences are available, and you can switch between them at any time. We recommend using the new experience.

The new experience includes:

* A redesigned canvas, with card-style modules, a minimap, and zoom controls.
* New scenario editor controls, including Find and replace, Snippets, and Undo/Redo.
* An Ask AI button.
* An updated connector picker with category navigation and the ability to mark favorites inline.
* A dark mode that follows your appearance setting.
* Designer settings, which let you customize the canvas background, link style, text size, and more.
* Your own layout of a scenario, which you can arrange without changing the scenario for other users.
* Favorites that you can star in the module browser.
* Notes that you can add anywhere on the canvas.
* The ability to fold a router to hide its routes.
* [Live Trail](/help/workfront-fusion/manage-scenarios/live-trail.md), a panel that shows a scenario run as it happens.
* Several Developer Tools that are now built into the scenario editor.
* Temporary debug logs, which you can turn on in the scenario settings.
* A Search that finds module names, mapped values, module settings, and filter conditions, and keyboard shortcuts for common panel actions. 

To switch between the classic and new experiences:

1. In the scenario editor, locate the **[!UICONTROL Try the new design]** toggle in the upper-right corner.
1. Click the toggle to switch to the new experience. 
1. To return to the classic experience, click the toggle again.

The scenario reloads when you switch. Your choice is saved for your user, so it does not change the experience that your teammates see. Switching does not change the scenario itself.

If you do not see the toggle, the new experience might not be available to your organization yet. Contact your Workfront Fusion administrator.

## Use the scenario editor in the new experience (Recommended)

* [Open the scenario editor and add a module:](#open-the-scenario-editor-and-add-a-module)
* [Available scenario editor actions](#available-scenario-editor-actions)

### Open the scenario editor and add a module:

1. Click **[!UICONTROL Scenarios]** ![Scenarios icon](assets/scenarios-icon.png) in the left panel.
1. Click the placeholder module to open the list of apps and services.
1. Select the app or service that you want to start with:

   * Browse by category using the panel on the left ([!UICONTROL Favorites], [!UICONTROL All apps], [!UICONTROL Adobe Workfront], [!UICONTROL Adobe Firefly Services], [!UICONTROL Adobe Creative & Content], [!UICONTROL Adobe Cloud Services], [!UICONTROL Generative AI], or [!UICONTROL Built-in]).
   * Enter a term in the search box to filter the list.
   * To add a connector to your favorites, hover over the connecter, then click the star icon next the connector.

   For detailed information about configuring a module, see [Configure a module](/help/workfront-fusion/create-scenarios/add-modules/configure-a-modules-settings.md).

### Available scenario editor actions

* [Editing actions](#editing-actions)
* [Scheduling](#scheduling)
* [Controls](#controls)
* [Tools](#tools)
* [Favorites](#favorites)
* [Ask AI](#ask-ai)
* [Canvas navigation](#canvas-navigation)
* [Canvas display](#canvas-display)
* [Designer settings](#designer-settings)
* [Your own layout of a scenario](#your-own-layout-of-a-scenario)
* [Keyboard shortcuts](#keyboard-shortcuts)

#### Editing actions

These actions are available at the top of the screen, rather than in the bottom toolbar.

![Top of the screen](assets/top-bar-new.png)

| Action | Details |
| ---------- | ---------- |
| Scenario name | The scenario's name is shown at the top-left of the screen. To rename the scenario, click on the name and enter a new one. |
| Compact view | Toggle a view where modules on the canvas shrink to small tiles, the grid tightens, and long module names wrap instead of being cut off. Switching views does not reload the scenario. Your Compact view choice is saved only for you. For more information, see [Your own layout of a scenario](#your-own-layout-of-a-scenario). |
| Designer settings | Open the Designer settings panel to customize how the canvas looks and how scenarios are laid out. For more information, see [Designer settings](#designer-settings). The gear icon is next to the **[!UICONTROL Compact view]** toggle. |
| Feedback | Send feedback about the new experience. This button is in the upper-right corner of the scenario editor, next to the Compact view toggle. |
| Undo </br>![Undo icon](assets/undo-icon.png) | Undo the most recent actions, most recent first. You can undo actions from the current session only. |
| Redo </br>![Redo icon](assets/redo-icon.png) | Redo recent actions. You can redo actions from the current session only. |
| History  </br>![Edit history icon](assets/edit-history-icon.png) | View a history of changes made in this session. You can also undo all session changes. |

#### Scheduling

![scheduling panel](assets/new-scheduling-area.png)

| Action | Details |
| ---------- | ---------- |
| Run once | Run once is icon-only in the new design. Hover over the icon to see the **[!UICONTROL Run once]** tooltip. Here, you can test run the scenario and verify that the it runs as you expect before you activate it |
| Activation toggle | Activate or deactivate your scenario. After you activate it, the scenario will execute according to its schedule. |
| Schedule the scenario | By default, a scenario with a polling trigger runs every 15 minutes. You can change this by defining when and how often an activated scenario runs. Polled fusion scenarios can be scheduled to run as often as every 5 minutes. For more information, see [Schedule a scenario](/help/workfront-fusion/create-scenarios/config-scenarios-settings/schedule-a-scenario.md). |

#### Controls

You may need to click on the three-dot icon in the Controls area to view some of these controls.

![controls panel](assets/controls-new.png)

| Action | Details |
| ---------- | ---------- |
| Save <p>![Save icon](assets/save-icon-new.png)</p> | <p>After saving your scenario, a new version will be available under the three-dot menu in case you need to access it in the future. Previously saved scenario versions are available for 60 days after the next scenario version is created. </p><p>To retain scenario version history beyond 60 days for audit purposes, we recommend saving and archiving a blueprint of the scenario in another location.</p> |
| Scenario settings <p>![Scenario settings icon](assets/scenario-settings-icon-new.png)</p> | The scenario settings panel contains advanced settings for the scenario. For more information about the settings available, see [Configure scenario settings](/help/workfront-fusion/create-scenarios/config-scenarios-settings/configure-scenario-settings.md). Request and response details are not kept for every run. To collect them for the scenario's regular runs, turn on Temporary debug logs. For more information, see [Temporary debug logs](/help/workfront-fusion/create-scenarios/config-scenarios-settings/configure-scenario-settings.md#temporary-debug-logs). |
| Notes <p>![Notes icon](assets/notes-icon-new.png)</p> | Make notes about the scenario. Other users can view these notes when they are in the scenario. In the new experience, you can place a note anywhere on the canvas, and you can use this button to show or hide all notes. For more information, see [Add notes to a scenario](/help/workfront-fusion/create-scenarios/config-scenarios-settings/add-notes-to-scenario.md). |
| Auto-align <p>![Auto-align icon](assets/auto-align-icon-new.png)</p> | Auto-align the modules in your scenario. The spacing is set by the **[!UICONTROL Spacing for auto-align]** setting in [Designer settings](#designer-settings). Auto-aligning changes only your own layout, not the layout that other users see. For more information, see [Your own layout of a scenario](#your-own-layout-of-a-scenario). |
| Search <p>![Search icon](assets/search-modules-icon-new.png)</p> | Open Search (press **Ctrl + K** on Windows or **⌘ K** on Mac). Search finds modules by name or ID. It also finds every mapped value, every module setting, and every filter condition in the scenario. Results for mapped values, module settings, and filter conditions show where the match was found, for example _Mapper · Approval ID_; module-name matches display the module title and metadata (ID, app, and module type) without text highlighting. Filters are listed in their own section. To find every place that uses a value, paste a reference such as `{{1.name}}`. Search finds exactly that reference, but not `{{21.name}}` or `{{1.names}}`. Click a result to open the module or filter. The matching field is briefly highlighted and scrolled into view. As you move through filter results with the arrow keys, the canvas shows the filter and the two modules that it connects. <!-- BECKY CHECK ME: Search row rewritten from the 11/2/26 release note (fusion-2026-11-2.md) (renamed from 'Search modules' to 'Search'). The old text also said you can search by module type or application; the release note does not mention that, so I removed it. Confirm, and confirm the icon and the tool tip label. --> |
| Find and replace <p>![Find and replace icon](assets/find-and-replace-icon-new.png)</p> | <p>Search for and replace variables, mapped value sources, or connections across the scenario's modules. Use the tabs to:</p><ul><li>Replace a mapped variable across the whole scenario or in one module.</li><li>Remap references from one source module to another.</li><li>Copy a connection to one or all compatible modules from the same app.</li></ul><p>The panel previews the modules that will be affected before you make the change. Select a row in the preview to go to that module on the canvas.</p> <p>For more information, see [Find and replace variables, sources, and connections in a scenario](/help/workfront-fusion/manage-scenarios/find-and-replace.md).</p> |
| Snippets <p>![Snippets icon](assets/snippets-icon-new.png)</p> | <p>Snippets are scenario sections that are saved as a unit. To create one, select modules and save them as a snippet. In the Snippets panel, you can search, tag, preview, pin, sort, and drag and drop snippets, and import and export them. You can share snippets with teams or organizations, or send a copy directly to another user. Shared snippets display on their own tab.</p> <p>For more information, see [Save and reuse scenario sections with snippets](/help/workfront-fusion/create-scenarios/add-modules/use-snippets.md).</p> |
| Explain flow <p>![Explain flow icon](assets/explain-flow-icon-new.png)</p> | View an animation where moving dots show how data flows through the scenario. |
| Export Blueprint <p>![Export Blueprint icon](assets/export-blueprint-icon-new.png)</p> | Export a blueprint of the current scenario. For more information, see [Copy modules or scenarios](/help/workfront-fusion/create-scenarios/add-modules/copy-modules-or-scenarios.md). |
| Export as headless template <p>![Export as headless template icon](assets/export-as-headless-template-icon-new.png)</p> | Export the scenario as a headless template. |
| Import Blueprint <p>![Import Blueprint icon](assets/import-blueprint-icon-new.png)</p> | Import a previously exported scenario blueprint. For more information, see [Copy modules or scenarios](/help/workfront-fusion/create-scenarios/add-modules/copy-modules-or-scenarios.md). |
| DevTool <p>![DevTool icon](assets/devtool-icon-new.png)</p> | Using the DevTool, you can check all the manual runs of your scenario, review all the performed operations, and see the details of every API call performed. You can see which module, operation, or single response caused the error, and use that knowledge to refine your scenario. For more information, see [Debug a scenario](/help/workfront-fusion/manage-scenarios/debug-a-scenario.md). |
| Previous Versions <p>![Previous version icon](assets/previous-version-icon-new.png)</p> | View previous versions of this scenario. For more information, see [View and manage scenario versions](/help/workfront-fusion/manage-scenarios/restore-a-scenario-version.md). |

#### Tools

![tools panel](assets/tools-new.png)

| Action | Details |
| ---------- | ---------- |
| Flow control | Configure settings to control the way data flows through the scenario. For more information, see [Flow control](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/flow-control.md). |
| Tools | The tools section contains several useful modules that can enhance your scenarios. For more information, see [Tools](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/tools-modules.md). |
| Text parser | Use the Text parser tool to parse text for use in other scenario modules. For more information, see [Text parser](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/text-parser.md). |

#### Favorites

![Favorites panel](assets/favorites-new.png)

You can use Favorites to quickly access the apps you use often.

To star an app:

1. Right-click an empty spot on the canvas and select **[!UICONTROL Add a module]** to open the module browser.
1. Select the star next to the app name.

   Starred apps appear in the **[!UICONTROL Favorites]** list at the top of the module browser and in the **[!UICONTROL Favorites]** section of the bottom toolbar.

To remove an app from your favorites, select its star again.

| Action | Details |
| ---------- | ---------- |
| Your favorite apps | The apps you've starred are shown here. |
| Add favorite icon | Click this icon to select another app to add to the favorites section. |
| Overflow icon | If you have more favorites than can fit in the toolbar, an overflow (three-dot) icon displays so you can access the rest. |

Keep the following in mind:

* You have one list of favorites for all of your organizations. It follows you across browsers and devices.
* You can star built-in tools such as Flow control and Tools. They appear in the **[!UICONTROL Favorites]** list of the module browser. The toolbar already has buttons for them.
* A custom app that exists in only one organization appears in your favorites only in that organization.
* Your favorites start empty. Favorites that you marked before this change were not carried over.

#### Ask AI

![Ask AI button](assets/ask-ai-new.png)

Click **Ask AI** to open Adobe's AI Assistant. This option may not be available based on your organization's AI settings.

#### Canvas navigation

![Canvas navigation controls](assets/canvas-navigation-new.png)

| Action | Details |
| ---------- | ---------- |
| Zoom in / zoom out | Zoom the canvas view in or out. |
| Focus | Return to a view that fits your whole scenario on the screen. |
| Minimap | View a thumbnail overview of the entire scenario. The minimap shows your current viewport. Click within it, or click and drag, to move around the canvas. |

#### Canvas display

The new canvas also changes how scenarios look as you work.

| Feature | Details |
| ---------- | ---------- |
| Module cards | Each module is a horizontal card that shows the app icon, module name, description, and module ID. Routers display as a compact branch tile, and directives display as small accent cards. |
| Links | Links between modules are curved and end in arrowheads that show direction. Error handler links are dashed. |
| Module status | Green, yellow, and red indicators show the status of each module. |
| Zoom detail | Card details display as you zoom in. When you zoom out, modules simplify to icons so that you can still see the whole scenario. |
| Fold a router | In edit mode, you can fold a router to hide its routes. For more information, see [Fold a router](/help/workfront-fusion/create-scenarios/add-modules/router-module.md#fold-a-router). |
| Dark mode | The canvas follows your dark appearance setting under your Adobe preferences, including module cards, links, panels, controls, and status information. |
| Open module or filter | When you open a module, the canvas no longer moves. Instead, the module gets a moving dashed outline. When you open a filter, its label on the connection gets the same outline. The outline color matches the module's color and adjusts automatically so that it stays visible in light and dark mode. |
| Right-side panel | Module setup, module inspection, the module browser, Find and replace, Snippets, [Live Trail](/help/workfront-fusion/manage-scenarios/live-trail.md), and request and response details open in the same panel on the right side of the canvas. </br>To resize the panel, drag its left edge to make it wider or narrower, or double-click the edge to return to the default width. Your width is remembered, including when you sign in from another browser. On a smaller screen, the panel automatically fits the window. While a panel is maximized, you can't change its width. |

#### Designer settings

Designer settings change how the new scenario editor looks and behaves. Your settings are saved for your user and apply to every scenario. They follow you across browsers and devices. They never change a scenario or what your teammates see. The settings are also available when you view an execution in History and in Incomplete executions.

To open Designer settings, click the gear button next to **[!UICONTROL Compact view]**.

![Designer settings icon](assets/designer-settings-icon-new.png)

>[!NOTE]
>
>If you don't see this button, your organization has not enabled this feature.

Canvas settings:

| Setting | Details |
| ---------- | ---------- |
| [!UICONTROL Background pattern] | Select dots, a grid, or no pattern. |
| [!UICONTROL Background colour] | Select the default grey, one of seven colors shown as circles, or **[!UICONTROL Custom colour]**. Workfront Fusion uses a light or dark shade of the color for readability. |
| [!UICONTROL Background tint] | Select **[!UICONTROL Subtle]**, **[!UICONTROL Normal]**, or **[!UICONTROL Strong]**. |
| [!UICONTROL High contrast] | Turn on to increase the contrast of the canvas. |
| [!UICONTROL Minimap] | Show or hide the minimap in the lower-right corner of the canvas. |
| [!UICONTROL Snap to grid when dragging] | Snap modules to the grid when you drag them. This requires a dots or grid background pattern. |
| [!UICONTROL Show module IDs] | Show the ID of each module on the canvas. |

Layout settings:

| Setting | Details |
| ---------- | ---------- |
| [!UICONTROL Spacing for auto-align] | Select **[!UICONTROL Tight]**, **[!UICONTROL Normal]**, or **[!UICONTROL Loose]**. While you are editing, the canvas re-arranges immediately. Otherwise, the spacing applies the next time you auto-align. |
| [!UICONTROL Link style] | <p>Select **[!UICONTROL Curved]** or **[!UICONTROL Straight]**. Straight links have rounded corners.</p><p>This setting is not shown in the EMS-branded experience, where links are shown as a row of dots.</p> |
| [!UICONTROL Text size] | Select **[!UICONTROL Small]**, **[!UICONTROL Regular]**, or **[!UICONTROL Large]**. |

To return all settings to their original values, click **[!UICONTROL Reset to defaults]** at the bottom of Designer settings.

#### Your own layout of a scenario

In the new experience, the way you arrange a scenario is saved for you only. The following actions change only your own layout:

* Moving modules
* Auto-aligning
* Turning Compact view on or off
* Folding or unfolding routers

These changes save automatically. They don't count as a change to the scenario, they don't show an unsaved-changes warning, and they don't create a new scenario version. Adding, removing, and setting up modules still change the scenario for everyone.

Keep the following in mind:

* Undo and Redo apply to changes to the scenario, not to moving modules.
* If you have view-only access to a scenario, you can still turn Compact view on or off and fold routers for yourself. You need edit access to move modules.
* History and Incomplete executions show your arrangement of the scenario.
* A scenario reopens at the zoom level and position where you left it, in the same browser.

##### Share your layout

The **[!UICONTROL My layout]** section of Designer settings has the following options:

| Option | Details |
| ---------- | ---------- |
| [!UICONTROL Make this the default layout] | Saves your arrangement as the scenario's default layout, which users see until they arrange the scenario themselves. This also saves the scenario. You need edit access to the scenario. |
| [!UICONTROL Reset to the shared layout] | Discards your arrangement and shows the scenario's default layout. This option appears only after you have arranged the scenario yourself. |

##### Owner of the default layout

The user who most recently selected **[!UICONTROL Make this the default layout]** owns the default layout. This is usually the user who created the scenario. When the owner moves modules, the default layout changes for everyone. The **[!UICONTROL My layout]** section tells the owner: "You set this scenario's default layout, so your changes update it for everyone."

The classic experience always shows the default layout.

#### Keyboard shortcuts

These shortcuts help you work in panels without moving the mouse.

| Shortcut (Mac / Windows) | What it does |
| ---------- | ---------- |
| **⌘ Enter** / **Ctrl + Enter** | Confirms the open panel (same as **OK**). Works while you type. With no panel open, runs the scenario once. |
| **Esc** | Closes the open panel without saving. If the mapping panel is open, closes only that panel. |
| **⌥ ←** / **⌥ →** (Mac), **Alt + ←** / **Alt + →** (Windows) | Confirms the panel and opens the previous or next module. Also available as the **‹ ›** buttons in the panel header. Works when the cursor is not in a text field. |
| **⌘ Shift + Enter** / **Ctrl + Shift + Enter** | Confirms the open panel and runs the scenario once. Nothing runs if the panel has errors. |
| **⌘ K** / **Ctrl + K** | Opens Search. |
| **?** | Shows the list of all scenario designer shortcuts. Also available from the three-dot menu, under **Keyboard shortcuts**. |

* Wide panels show a reminder of the confirm and cancel shortcuts at the bottom.
* The **Run once** and **Save** buttons show their shortcuts in their tooltips.
* When you move to the next or previous module and it is hidden behind the panel or off-screen, the canvas moves just enough to show it.

## Use the scenario editor in the classic experience

* [Open the scenario editor and add a module: (Classic)](#open-the-scenario-editor-and-add-a-module-classic)
* [Available scenario editor actions (Classic)](#available-scenario-editor-actions-classic)

### Open the scenario editor and add a module: (Classic)

1. Click **[!UICONTROL Scenarios]** ![Scenarios icon](assets/scenarios-icon.png) in the left panel.
1. Click the question mark icon ![question icon](assets/question-mark-full-size.png), then find and click the app or service that you want to start with. For detailed information about configuring a module, see [Configure a module](/help/workfront-fusion/create-scenarios/add-modules/configure-a-modules-settings.md).

### Available scenario editor actions (Classic)

* [Run your scenario (Classic)](#run-your-scenario-classic)
* [Scheduling (Classic)](#scheduling-classic)
* [Controls (Classic)](#controls-classic)
* [Tools (Classic)](#tools-classic)
* [Favorites (Classic)](#favorites-classic)

#### Run your scenario (Classic)

![run scenario button](assets/run-your-scenario.png)

|Action|Details|
|----------|----------|
|Test-run the scenario|Verify that the scenario runs as you expect before you activate it. Once activated, the scenario will execute according to its schedule. If everything does not run as expected, see [Add error handling](/help/workfront-fusion/create-scenarios/config-error-handling/error-handling.md) to learn how to handle errors.|

#### Scheduling (Classic)

![scheduling panel](assets/scheduling-scenario-editor.png)

| Action | Details |
| ---------- | ---------- |
| Schedule the scenario | By default, a scenario runs every 15 minutes. You can change this by defining when and how often an activated scenario runs. Fusion scenarios can be scheduled to run as often as every 5 minutes. For more information, see [Schedule a scenario](/help/workfront-fusion/create-scenarios/config-scenarios-settings/schedule-a-scenario.md). |

#### Controls (Classic)

You may need to click on the three-dot icon in the Controls area to view some of these controls.

![controls panel](assets/controls-editor-scenario.png)

| Action | Details |
| ---------- | ---------- |
| Save <p>![Save icon](assets/save-icon.png)</p> | <p>After saving your scenario, a new version will be available under the three-dot menu in case you need to access it in the future. Previously saved scenario versions are available for 60 days after the next scenario version is created. </p><p>To retain scenario version history beyond 60 days for audit purposes, we recommend saving and archiving a blueprint of the scenario in another location.</p> |
| Scenario settings <p>![Scenario settings icon](assets/scenario-settings-icon.png)</p> | The scenario settings panel contains advanced settings for the scenario. For more information about the settings available, see [Configure scenario settings](/help/workfront-fusion/create-scenarios/config-scenarios-settings/configure-scenario-settings.md). |
| Notes  <p>![Notes icon](assets/notes-icon.png)</p> | Make notes about the scenario. Other users can view these notes when they are in the scenario. |
| Auto-align <p>![Auto-align icon](assets/auto-align-icon.png)</p> | Auto-align the modules in your scenario. |
| Search modules <p>![Search modules](assets/search-modules-icon.png)  </p> | Enter a search term to locate a module, then click the search results to be taken to that module. You can search by module name, ID, type, or application. |
| Explain flow  <p>![Explain Flow icon](assets/explain-flow-icon.png) </p> | View an animation where moving dots show how data flows through the scenario. |
| DevTool <p>![DevTool icon](assets/devtool-icon.png)</p> | Using the DevTool, you can check all the manual runs of your scenario, review all the performed operations, and see the details of every API call performed. You can see which module, operation, or single response caused the error, and use that knowledge to refine your scenario. For more information, see [Debug a scenario](/help/workfront-fusion/manage-scenarios/debug-a-scenario.md). |
| Export Blueprint  <p>![Export Blueprint icon](assets/export-blueprint-icon.png) </p> | Export a blueprint of the current scenario. |
| Export as headless template  <p>![Export as headless template icon](assets/export-as-headless-template-icon.png) </p> | Export the scenario as a headless template. |
| Import Blueprint  <p>![Import Blueprint icon](assets/import-blueprint-icon.png) </p> | Import a previously exported scenario blueprint. |
| Previous Version  <p>![Previous version icon](assets//previous-version-icon.png) </p> | View previous versions of this scenario. |

#### Tools (Classic)

![tools panel](assets/tools-scenario-editor.png)

| Action | Details |
| ---------- | ---------- |
| Flow control | Configure settings to control the way data flows through it. For more information, see [Flow control](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/flow-control.md). |
| Tools | The tools section contains several useful modules that can enhance your scenarios. For more information, see [Tools](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/tools-modules.md). |
| Text parser | Use the Text parser tool to parse text for use in other scenario modules. The Text parser does not require a connection. For more information, see [Text parser](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/text-parser.md). |

#### Favorites (Classic)

![Favorites panel](assets/favorites-scenario-editor.png)

You can use the Favorites icon to add modules you use often.

