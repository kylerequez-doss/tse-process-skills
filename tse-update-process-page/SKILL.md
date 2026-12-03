---
name: tse-update-process-page
description: Update an existing process page in the TSE Process Library in Notion. Lists the process pages from the library index, lets the user pick one, asks which template fields to change, asks for each new value interactively, shows a before → after draft, then rewrites only those sections and adds a revision-history row. Use when the user says /tse-update-process-page, "update a TSE process", "edit the process page", "change the procedure / video / roles of <process>", or wants to fix or refresh a page created by /tse-create-process-page.
---

# Update a TSE process page

Changes the sections the user picks on **one** existing process page and leaves everything else exactly as it was. Interactive, like `/tse-create-process-page`: every question goes through `AskUserQuestion`, never plain chat text.

## Fixed locations

- **Index page:** `42bf16c5ee3681988dd6f2e9182dc036`
  https://app.notion.com/p/42bf16c5ee3681988dd6f2e9182dc036
- **Baseline template (section order and placeholders):** `42bf16c5ee3681ccadffdd16df073376`
  https://app.notion.com/p/42bf16c5ee3681ccadffdd16df073376
- Process pages are the child pages listed under `## Processes` on the index (before `## Templates`).

## Tools

Load the deferred Notion tools first:
`ToolSearch` → `select:mcp__claude_ai_Notion__notion-fetch,mcp__claude_ai_Notion__notion-update-page,mcp__claude_ai_Notion__notion-get-self`

## Fields and sections (template order)

| # | Field | Where it lives on the page | When cleared |
|---|---|---|---|
| 1 | Title | page title property (`update_properties`) | not allowed |
| 2 | Icon | page icon | remove icon (`"none"`) |
| 3 | Purpose | `## Purpose` body | grey placeholder (required) |
| 4 | Applies when | `Applies when` row of the `## Scope` table | grey placeholder in the cell (required) |
| 5 | Does not apply to | `Does not apply to` row of the `## Scope` table | remove the row |
| 6 | Roles and responsibilities | `## Roles and responsibilities` table (header row + one row per role) | remove the section |
| 7 | Prerequisites | `## Prerequisites` checklist | remove the section |
| 8 | Procedure | numbered list under `## Procedure` | grey placeholder (required) |
| 9 | Decision points | ⚠️ yellow callout right after the Procedure list | remove the callout |
| 10 | Walkthrough video | `## Walkthrough video` body | template's blue "Required" callout (the section always stays) |
| 11 | Known issues | `## Known issues` bullets | remove the section |
| 12 | References | `## References` bullets | remove the section |

Grey placeholders are the template's own text wrapped in `<span color="gray">…</span>`.

Every page also has two maintained blocks that aren't user fields:
- **Document info table** at the top (Team / Created / Last updated / Walkthrough video). Never change `Created`; if the row is missing, add it after Team using the date of the first Revision history row. Set `Last updated` to today on every update, and set `Walkthrough video` to `Included` or `Missing` when the video changes.
- **Revision history** table at the end, after `---`, with columns Date / Change / Changed by. Add one row per update. `Changed by` is always a mention of the person who made the change.

Fetched tables come back with each cell on its own lines (`<td>\nText\n</td>`). Copy that exact form into `old_str`. For a new row, `new_str` can use the compact `<td>Text</td>` form.

Older pages may still use the previous layout (`## When to use it`, `## Who does it`, `## Before you start`, `## Steps`, `## 🎥 Walkthrough video`, `## Gotchas`, `## Related links`, grey change-log line). If you find one, tell the user and offer to move it to the current template layout first, keeping all its content.

## Steps

1. **Read the index and template, and identify the user.** `notion-fetch` both, and call `notion-get-self` for the user's id (used in Revision history as `<mention url="user://{user_id}" />`). If `notion-get-self` fails, ask the user for their name with `AskUserQuestion` and write it as plain text. Collect the process pages under `## Processes` (title + URL). If the template's sections differ from the table above, follow the template and tell the user this skill file needs updating.

2. **Pick the page.** If the user named the process (args or conversation), match it against the list and offer it as the first option. Otherwise ask with `AskUserQuestion`:
   - Up to 3 process titles as options (the ones the user most likely means, or the most recent), plus `Cancel`. The question text says: "Not listed? Type the title in Other."
   - If what they type matches nothing, or more than one page, show the closest matches and ask again. Never guess.

3. **Read the page.** `notion-fetch` the chosen page. Record the current value of every field in the table, or "empty" for sections that aren't there. Keep the exact fetched text of each section: you need it as `old_str` later. Note any blocks that aren't part of the template (e.g. a 🧪 dummy banner). They must survive untouched.

4. **Pick the fields to change.** One `AskUserQuestion` call with three **multiSelect** questions:
   - "Basics": Title · Icon · Purpose · Applies when
   - "Who & how": Does not apply to · Roles and responsibilities · Prerequisites · Procedure
   - "Extras": Decision points · Walkthrough video · Known issues · References

   Each option's description shows the current value, shortened to about 60 characters, or "empty". Selecting nothing in all three means stop: nothing changes.

5. **Ask for the new values.** For the selected fields only, at most 4 questions per call, in template order. The options for each field:
   - `Keep current` (description: the current value). Lets the user back out of that field.
   - `Clear`: the "When cleared" behavior from the table. Not offered for Title.
   - For **list fields** (Prerequisites, Procedure, Known issues, References), the question text says: "Type the full new list in Other, separated by `;`. Start with `+` to add items to the end of the current list instead."
   - For **Roles and responsibilities**, use the format `Role: responsibility; Role: responsibility`. `+` appends rows.
   - For **Walkthrough video**, type a URL in Other.
   - For **Icon**, type one emoji in Other, or choose `Pick one for me`.
   - Everything else: type the new text in Other.

6. **Check a new video.** YouTube: `curl -s -o /dev/null -w "%{http_code}" "https://www.youtube.com/oembed?url=<url>&format=json"` must return 200. Other hosts: `curl -sI` must return 2xx/3xx. If the check fails, tell the user and ask again (`Keep current` / `Clear` / Other). Don't embed a broken link.

7. **Confirm.** Show a compact table with Field, Before and After for the changed fields only. Then ask with `AskUserQuestion`: `Apply changes` / `Change a field` / `Cancel`. For **Change a field**, re-ask that one field and show the table again.

8. **Apply.**
   - Title and icon: `notion-update-page` with `command: "update_properties"` (title in `properties.title`, icon in `icon`).
   - Content: **one** `notion-update-page` call with `command: "update_content"` and one `content_updates` entry per changed section. `old_str` is the section's exact fetched text, from its heading up to the next heading. `new_str` is the rewritten section. Never use `replace_content`.
   - A field that was **empty and is now filled**: insert its section in template order. Anchor the `old_str` on the next section that does exist (e.g. replace `## Procedure` with `## Prerequisites\n\n- [ ] …\n\n## Procedure`). A cleared `Does not apply to` row that is filled again goes back in as the second row of the Scope table.
   - Clearing a section: replace its text with an empty string, or with the placeholder for required fields.
   - **Document info:** in the same `update_content` call, set the `Last updated` cell to today, and the `Walkthrough video` cell to `Included` / `Missing` if the video changed.
   - **Revision history:** in the same call, add a row after the last row of the Revision history table: `<tr>\n<td>{YYYY-MM-DD}</td>\n<td>Updated {field list}</td>\n<td><mention url="user://{user_id}" /></td>\n</tr>`. Anchor `old_str` on the last row's exact fetched text plus the closing `</table>`. If the page has no Revision history, add the template's `---`, `## Revision history` heading and table at the end. If the table still has the old `Who / why` header, rename it to `Changed by`.
   - Use the syntax the page already uses (callouts, `<video source="…">caption</video>`, `<mention url="…">` for links to other process pages). For anything new, read `notion://docs/notion-flavored-markdown-spec` first.
   - If Notion reports an unmatched `old_str`, re-fetch the page and retry once with the fresh text. If it fails again, stop and say which section didn't change.

9. **Verify.** `notion-fetch` the page and check that every changed section shows the new value and that nothing else changed. If the title changed, the index link updates on its own (it's a child page). Fetch the index to confirm.

10. **Report** in 3–5 lines: the page's raw URL, which fields changed, which were cleared, and whether the video is missing. Write raw URLs, not only markdown links.

## Rules

- One page per run.
- Change only the selected fields. Don't reword, reorder or "tidy" anything else on the page.
- Every Revision history row names the person who made the change. Never leave Changed by empty.
- Use only what the user gave. Don't invent steps, roles or links.
- Never delete the page, and never edit the template or the index content. Renaming a page through its title is fine.
- If the page isn't under `## Processes` on the index, stop and ask: it may be the template or something else.
