---
name: tse-create-process-page
description: Add a new process to the TSE Process Library in Notion. Collects the fields of the Process Template (Baseline): title, purpose, scope (applies when / does not apply to), roles and responsibilities, prerequisites, procedure, decision points, walkthrough video, known issues, references. Then creates the process page under the library index, which also adds its clickable link to the index's Processes section. Use when the user says /tse-create-process-page, "add a TSE process", "new process page", "document this process in the library", or pastes notes about a TSE process they want written up.
---

# TSE process → Notion page

Turns the user's input into one process page that follows the baseline template exactly, created as a child page of the TSE Process Library index. A child page shows up as a clickable link on the index, so creating the page **is** creating the link. There is no separate link step.

## Fixed locations

- **Index page (parent):** `42bf16c5ee3681988dd6f2e9182dc036`
  https://app.notion.com/p/42bf16c5ee3681988dd6f2e9182dc036
- **Baseline template (source of truth for the layout):** `42bf16c5ee3681ccadffdd16df073376`
  https://app.notion.com/p/42bf16c5ee3681ccadffdd16df073376
- The index has the sections `## Processes` and then `## Templates`. New process pages go **at the end of Processes**, meaning just before `## Templates`.

## Tools

The Notion tools are deferred. Load them first:
`ToolSearch` → `select:mcp__claude_ai_Notion__notion-fetch,mcp__claude_ai_Notion__notion-create-pages,mcp__claude_ai_Notion__notion-update-page,mcp__claude_ai_Notion__notion-get-self`

## Steps

1. **Read the template.** `notion-fetch` the baseline template. If its sections differ from the field list below, follow the template, not this file, and tell the user the skill needs updating.

2. **Identify who is making the change.** Call `notion-get-self` and keep the user's id. They are written into Revision history as `<mention url="user://{user_id}" />`. Every row must name a person: if `notion-get-self` fails, ask the user for their name with `AskUserQuestion` and write it as plain text.

3. **Read the index.** `notion-fetch` the index page. Note the existing process pages (titles + URLs) so you can:
   - stop if a process with the same or a near-identical title already exists, and ask whether to update that page instead;
   - turn related-process names into page mentions.

4. **Collect the fields interactively with `AskUserQuestion`.** Don't ask in plain chat text. Prompt for **every** field, at most 4 questions per call, in 3 rounds (order below). The user types a value through the built-in "Other" box, or picks a preset option. **Every field can be left empty**, except the title.

   Option sets (each question needs 2–4 options; "Other" is added automatically for free text):
   - **Title:** options are 2–3 suggested titles if the user gave any hint (args or conversation), otherwise `"How to …" (type it in Other)` and `Cancel`. If they pick Cancel, stop.
   - **Icon:** `Pick one for me`, `No icon`.
   - **Optional fields** (Does not apply to, Prerequisites, Decision points, Known issues, References): `Leave empty`, plus `Type in Other` as a hint option.
   - **Required fields** (Purpose, Applies when, Procedure): `Leave empty for now (template placeholder)`, `Type in Other`.
   - **Roles and responsibilities:** `Use default roles (TSE on shift / Shift lead / Escalation contact)`, `Leave empty`, `Type in Other` (format: `Role: responsibility; Role: responsibility`).
   - **Walkthrough video:** `No video yet (Required placeholder)`, `Type URL in Other`.

   Put the format hint in the question text. For list fields (Prerequisites, Procedure, Known issues, References), say "separate items with `;`".

   Rounds:
   1. Title · Icon · Purpose · Applies when
   2. Does not apply to · Roles and responsibilities · Prerequisites · Procedure
   3. Decision points · Walkthrough video · Known issues · References

   If the user gave values up front (args, pasted notes), still ask every question, but offer their value as the first option, labeled `Use: <short value>`.

   After round 3, show the assembled draft as a compact table (field → value, or "empty"). Then ask one more `AskUserQuestion`: `Create page` / `Change a field` / `Cancel`. For **Change a field**, ask which field (by question), re-ask only that one, and show the draft again. Don't invent process content. An empty field stays empty.

   **Empty fields in the page:**
   - Purpose, Applies when, Procedure: keep them and use the template's grey placeholder text (`<span color="gray">…</span>`), so the gap is visible.
   - Does not apply to: drop that row from the Scope table.
   - Roles, Prerequisites, Known issues, References: leave the whole section out.
   - Decision points: leave the callout out.

   | Field | Required | Notes |
   |---|---|---|
   | Process title | yes | Start with "How to…" or use a verb phrase. No emoji in the title. |
   | Icon | no | One emoji. Pick a fitting one if not given. |
   | Purpose | yes | 1–2 sentences, plus the risk if it's skipped |
   | Applies when | yes | What starts the process (the trigger) |
   | Does not apply to | no | Look-alike cases that use a different process |
   | Roles and responsibilities | no | Rows of role → responsibility. Defaults: TSE on shift, Shift lead, Escalation contact (FPMO / Eng) |
   | Prerequisites | no | Checklist items (access, info on hand, setup) |
   | Procedure | yes | A numbered list |
   | Decision points | no | "if X → do Y" / when to escalate |
   | Walkthrough video URL | **required by the standard** | Loom, YouTube, Google Drive, or an uploaded file. If the user doesn't have one yet, create the page with the template's blue "Required" callout in its place and say the page is missing its video. |
   | Known issues | no | Bullets |
   | References | no | Other processes (become page mentions) or external URLs |

   If the user pasted rough notes, draft the fields from them, then show the draft in a short table and ask them to confirm before you create anything.

5. **Check the video.** For a YouTube link, check that it exists:
   `curl -s -o /dev/null -w "%{http_code}" "https://www.youtube.com/oembed?url=<url>&format=json"`. A result of 200 means it's OK. Anything else: tell the user and use the Required callout instead. For other hosts, a quick `curl -sI` that returns 2xx/3xx is enough. A 403 means Notion won't be able to play it either.

6. **Create the page** with `notion-create-pages`:
   - `parent`: `{"type":"page_id","page_id":"42bf16c5ee3681988dd6f2e9182dc036"}`
   - `position`: `{"type":"before_content","anchor":"## Templates"}`
   - `icon`: the emoji. `properties.title`: the title.
   - `allow_async`: false
   - `content`: the body below, following the empty-field rules above. `{today}` is today's date (YYYY-MM-DD). `{video_status}` is `Included` or `Missing`.

   ```
   <table fit-page-width="true" header-row="false" header-column="true">
   <colgroup>
   <col width="200" />
   <col />
   </colgroup>
   <tr>
   <td>Team</td>
   <td>Technical Support Engineering (TSE)</td>
   </tr>
   <tr>
   <td>Created</td>
   <td>{today}</td>
   </tr>
   <tr>
   <td>Last updated</td>
   <td>{today}</td>
   </tr>
   <tr>
   <td>Walkthrough video</td>
   <td>{video_status}</td>
   </tr>
   </table>

   ## Purpose

   {purpose}

   ## Scope

   <table fit-page-width="true" header-row="false" header-column="true">
   <colgroup>
   <col width="200" />
   <col />
   </colgroup>
   <tr>
   <td>Applies when</td>
   <td>{applies_when}</td>
   </tr>
   <tr>
   <td>Does not apply to</td>
   <td>{does_not_apply_to}</td>
   </tr>
   </table>

   ## Roles and responsibilities

   <table fit-page-width="true" header-row="true" header-column="false">
   <colgroup>
   <col width="200" />
   <col />
   </colgroup>
   <tr>
   <td>Role</td>
   <td>Responsibility</td>
   </tr>
   <tr>
   <td>{role}</td>
   <td>{responsibility}</td>
   </tr>
   </table>

   ## Prerequisites

   - [ ] {item}

   ## Procedure

   1. {step}

   <callout icon="⚠️" color="yellow_bg">
   <b>Decision points:</b> {decision_points}
   </callout>

   ## Walkthrough video

   <video source="{video_url}">{one-line caption}</video>

   ## Known issues

   - {issue}

   ## References

   - <mention url="{process page url}">{title}</mention>
   - [{label}]({external url})

   ---

   ## Revision history

   <table fit-page-width="true" header-row="true" header-column="false">
   <colgroup>
   <col width="140" />
   <col />
   <col />
   </colgroup>
   <tr>
   <td>Date</td>
   <td>Change</td>
   <td>Changed by</td>
   </tr>
   <tr>
   <td>{today}</td>
   <td>Page created</td>
   <td><mention url="user://{user_id}" /></td>
   </tr>
   </table>
   ```

   Table cells are inline only: use `<br />` for line breaks inside a cell. Before writing anything beyond this skeleton, read `notion://docs/notion-flavored-markdown-spec` (via `notion-fetch`). Don't invent syntax.

7. **Verify.** `notion-fetch` the index and confirm that the new page sits under `## Processes`, before `## Templates`. If it landed anywhere else, tell the user. Don't try to move blocks by rewriting the index.

8. **Report** in 3–5 lines: the new page's raw URL, the index's raw URL, which optional sections were left out, and whether the video is missing. Write raw URLs, not only markdown links (the user's terminal can't open links).

## Rules

- One process per run. If the user lists several, create them one at a time and confirm each draft.
- Don't edit the template or other process pages from this skill. To change an existing process, update that page instead (ask first).
- Every Revision history row names the person who made the change. Never leave Changed by empty.
- Use only the facts the user gave. Mark gaps as missing. Don't fill them with plausible-sounding steps.
- If the index or template IDs no longer resolve, stop and ask where the library moved.
