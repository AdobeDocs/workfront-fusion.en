---
name: fusion-doc-request
description: Handle a Fusion documentation request from the #fusion-documentation Slack template - update the relevant Fusion docs article(s) in this repo, then create a matching task in the Product Documentation Workfront project with the feature description and a formatted release note filled in on the custom form. Use when the user shares a Slack documentation-request thread/message for a Fusion feature, or says something like "please update and create a task" for one.
---

# Fusion Documentation Request

This is a command (`.claude/commands/fusion-doc-request.md`), not a skill. When the user points to it, read this file and follow it directly.

Handles the recurring "New documentation request from {person}" pattern posted in the `#fusion-documentation` Slack channel: read the request, update the docs, then create a tracking task on the same Workfront custom form used for every prior request of this kind.

This is a different workflow from the `fusion-release-notes` skill. This skill updates a reference article and creates a Workfront task; it does not create or update a weekly Fusion release note page in this repo, even if the request says "Needs announcement: Yes". Only use `fusion-release-notes` if the user separately asks for a weekly release note.

## Step 1: Get the request details

If given a Slack link, parse the `channel_id` and `message_ts` out of the URL and fetch the thread (`slack_get_thread_replies` or `slack_read_thread`, depending on which Slack MCP tool is connected - try both if one fails). Keep the thread's permalink/URL - it's needed in Step 4.

Slack connections in this environment are flaky (expired tokens, disconnects mid-session). If a fetch fails:
- Retry once.
- If it still fails, tell the user plainly that the fetch failed and ask them to paste the request content directly. Don't guess at the content, and don't silently give up without saying so.

The request template has these fields - extract each one:

* **Feature Title**
* **Description**
* **Points to be added to documentation** *(sometimes present - specific sections/details the requester wants covered; treat these as required, not optional, if given)*
* **Expected release date**
* **Needs announcement** *(Yes/No - informational only; see the note above. Do not act on this field.)*

If the request links to a Confluence wiki page with the full spec, fetch it (`get_wiki_content`) before writing documentation. Don't rely on the Slack summary alone for technical details (exact field names, steps, UI labels) - pull those from the wiki spec when one is linked.

If the request says the feature works the same way as, or should be documented like, other existing features (for example, "same as the Application API connection for Azure DevOps and SharePoint"), read those sibling articles on the branch and model the new documentation on them. Do not go to the wiki for this; the wiki connector may be unavailable (401).

If the request instead links to a non-Confluence secondary source (e.g. an Experience League Community post, a support article, an AI-generated summary) rather than an authoritative spec, you may use it to fill in technical detail the Slack text lacks, but treat it as lower-confidence than the Slack request itself. Where it conflicts with or adds to the Slack text (a different name for the same button/field, a detail not mentioned in Slack at all), don't silently pick one - write the doc using the Slack request's wording as the primary source, and flag the discrepancy inline with an HTML comment (e.g. `<!-- BECKY CHECK ME: Slack calls this "Activate," but the linked community post calls it "Reactivate" - confirm against the live UI. -->`) per the guidance in Step 3.

## Step 2: Create a branch for the request

Before touching any files, create a new git branch for this request and check it out. Branch off the current default branch (`main`), not off whatever branch happens to be checked out.

If the user has already created and named the branch, use it instead of creating a new one, and record that name in the task's `Documentation Branch` field in Step 4.

Name the branch `becky-{short-kebab-case-description}`, derived from the **Feature Title** - the first word must be `becky`, matching this repo's existing branch convention (e.g. `becky-webhook-update`, `becky-storage-beta-sos`). Keep it short - a few words, not the full title verbatim.

If the working tree isn't clean (uncommitted changes from unrelated work), stop and tell the user rather than branching over it. On Windows, line-ending differences can make nearly every file appear modified in `git status`. Check for real changes with `git diff --ignore-cr-at-eol --stat` before deciding the tree is unclean, and don't treat line-ending noise as unrelated work.

This skill never commits, pushes, or opens a pull request. The user reviews the changes and does all of that themselves.

## Step 3: Update the documentation

Find the relevant existing article(s) in this repo (grep for related module names, UI labels, or settings names - don't guess the file). Update them to reflect the change, following that article's existing structure, heading level, and house style.

* Do not invent technical details (exact field names, permission scopes, config steps) that aren't in the Slack request or linked wiki spec. If something is unconfirmed, flag it inline as an HTML comment (e.g. `<!-- BECKY CHECK ME: confirm the exact permission scope before publishing -->`) rather than guessing - never as a visible callout. It must not render on the published page.
* If this requires a brand-new article file (not just an edit to an existing one), follow this repo's standing conventions: no fabricated `exl-id`/`TQID` in frontmatter, and convert the file to CRLF/no-BOM after creating it (the `Write` tool defaults to LF).
* Wiring a new page into "the TOC" means BOTH of these, not just one - a page can be linked from a sub-index while still being invisible to readers:
  - The master navigation file for the product area (e.g. `help/workfront-fusion/TOC.md`) - this is what actually drives the published nav tree.
  - Any in-content sub-index/landing page that also links to articles of this kind (e.g. `apps-and-modules-toc.md` for a new connector modules page).
  Check both explicitly and confirm the new entry sits in the same list, at the same nesting level, as its closest sibling articles in each file - don't assume adding it to one covers the other.
* Leave the doc changes uncommitted on the branch. Never run `git commit` or `git add`, even if asked mid-task to "finish up" - the user commits after reviewing the changes.
* Existing articles in this repo use CRLF line endings. When editing one, preserve CRLF. The `Edit` tool can fail to match multi-line text in CRLF files, so make the change with a script (for example Python, reading and writing bytes and converting `\n` to `\r\n`) and confirm afterward with `git diff --ignore-cr-at-eol --stat` that only the intended lines changed.
* Write every table row and field description so that it stands on its own. Readers may not read the rest of the article, so don't use references such as "that credential", "the above", or "as described earlier". Either repeat the thing, for example "the Adobe Developer Console Server-to-Server credential", or point to it with a link, for example "As described in [Section name](link)".
* If the user shares a screenshot of the UI, such as a connection dialog, use it to confirm exact labels and fields and to resolve open `BECKY CHECK ME` flags. It is reference material only and does not go into the article.

## Step 4: Create the Workfront task

Project: **Product Documentation tasks - for development Issues that require messaging**. Resolve its ID with `insights_find_id_by_name` (entity `project`) rather than hardcoding it, in case it ever changes - see Known values below for the last resolved ID.

Task fields:

| Field | Value |
|---|---|
| `name` | `Becky - {Feature Title}` |
| `projectID` | from the project lookup above |
| `parentID` | the parent task ID (`parentID`, a system field - no `DE:` prefix) - see Known values below. This makes the new task a subtask, not a top-level task in the project. |
| `assignedToID` | the current user, from `insights_get_current_user` |
| `categoryID` | the Product Documentation custom form ID - see Known values below. If it's ever unclear, query `task.task_categoryID` on any recent sibling task in this project to confirm. |
| `description` | the **complete Slack message text** (all fields from the request template, not a paraphrase), followed by a link to the Slack conversation |
| `DE:Release notes` | a formatted release note, see format below |
| `DE:Preview Date Known` | `Yes`, by default |
| `DE:Preview Date` | the date cited in the original Slack message (the request's **Expected release date**), by default |
| `taskConstraint` + `constraintDate` | Set `taskConstraint` to `MFO` (Must Finish On) with `constraintDate` = the date cited in the original Slack message (the request's **Expected release date**), so the task's planned completion date matches it too. |
| `DE:Articles to update` | the list of articles you created or updated for this request (see below) |
| `DE:Documentation Branch` | the name of the git branch the doc changes are on (see below) |
| Product/Area | select `Fusion` (an enum field on the Product Documentation form; confirm the exact field name with `insights_search_fields` if it's ever unclear) |

`DE:Articles to update` (a text field on the Product Documentation form) lists every article file you created or changed in Step 3, one repo-relative path per line (for example `help/workfront-fusion/manage-scenarios/explain-errors-with-ai.md`). Include new articles (add `(new)` after the path) and any TOC or index files you edited. Because the doc edits happen in Step 3, the list is known by the time the task is created, so set it in the same create call. If the user asks you to create the task without making doc edits, leave the field empty, and update it later if doc edits are made.

`DE:Documentation Branch` (a text field on the Product Documentation form) holds the exact name of the git branch the doc edits are on, for example `becky-explain-errors-with-ai`. Use the branch the user named or the one currently checked out in the repo you edited; don't invent a name. Set it in the same create call as the other fields. If the user asks you to create the task without making doc edits and no branch exists yet, leave the field empty and update it later.

Set the preview date fields and the planned completion date as part of this same create call - don't leave them for later or wait to be asked. If the user gives a different date later, or says the date isn't actually known yet, update accordingly, but default to filling them in every time.

New tasks default to an As Soon As Possible constraint with 0 duration, under which `plannedStartDate`/`plannedCompletionDate` are scheduler-derived and a direct write to either is silently dropped (no error, the date just doesn't change). Setting `taskConstraint: "MFO"` with `constraintDate` is the reliable way to pin the planned completion date to the date cited in the Slack message. Read `workfront://knowledge/task/update` before this write - it's a scheduling/date field per the MCP server's rules.

The `description` field has a hard 4000-character limit. If the complete Slack message text doesn't fit:

1. Create the task first with a short `description` instead: Feature Title, Expected release date, Needs announcement, a one-line summary of the request, a note that the full request text is posted as the first comment on the task, and the Slack thread link.
1. Then post the complete, verbatim Slack message text (all template fields, not a paraphrase) as a comment on the newly created task, via `comment-stream_create_comment` (`objectCode` `task`, `objectID` the new task's ID) - this tool has no comparable length limit. Include both `content` (plain text) and `contentHTML` (structured with headings/lists, not just bare `<p>` tags).

Release note wording for the `DE:Release notes` field: start the description with the user benefit, in the form "To {benefit}, we've {change}." For example, "To keep your integrations from breaking when a person leaves your company, we've added ...".

Release note format for the `DE:Release notes` field. Always start with `***FUSION***` on its own line, then a blank line, then the title - this marks the note as belonging to Fusion (as opposed to core Workfront) at a glance:

```markdown
***FUSION***

## {Feature Title}

{Description of what changed and why it matters, in second person. A sentence or two is enough for a simple change - use multiple paragraphs and/or a bulleted list for anything with several parts or steps, the same way a full weekly release note would.}

For more information, see [{Article title}](/help/workfront-fusion/{path-to-article}.md).
```

Before the create call, call `read_workflow_docs` with `workfront://tools/create-any-object` - this call sets custom fields and an enum value (`DE:Preview Date Known`), which requires it per the MCP server's rules.

## Step 5: Confirm back to the user

Report plainly:

* The branch you worked on (nothing committed, pushed, or opened as a pull request - per Step 2).
* Which doc file(s) you changed and what you added.
* That the changed articles are listed in the task's `Articles to update` field.
* The branch name you entered in the task's `Documentation Branch` field.
* That the changes are uncommitted on the branch, awaiting the user's review.
* The task name and URL.
* The exact field values you set, including the preview date fields.
* Anything you weren't fully confident about - e.g. Slack was unreachable and you worked from pasted text only, the target doc article was ambiguous, or a technical detail wasn't in the source material and got flagged instead of guessed.

## Known values (from prior runs)

Confirm these still resolve rather than assuming they're permanent:

* Project "Product Documentation tasks - for development Issues that require messaging" maps to ID `5e69583f00236b9f767c3e3944100ee4`
* Parent task "Becky - Tasks from Fusion-Documentation channel" maps to ID `6a9b065100003a7554832780c2015e93` (in the same project) - resolve with `insights_find_id_by_name` (entity `task`) rather than hardcoding, in case it ever changes
* Product Documentation custom form (`categoryID`) is `5d7275b9000514604bd969d418725843`
* Custom fields used: `DE:Release notes`, `DE:Preview Date Known`, `DE:Preview Date`, `DE:Articles to update`, `DE:Documentation Branch`
