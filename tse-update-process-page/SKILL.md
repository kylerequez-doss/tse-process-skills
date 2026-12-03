---
name: tse-update-process-page
description: Update an existing process page in the TSE Process Library in Notion. Lists the process pages from the library index, lets the user pick one, asks which template fields to change, asks for each new value interactively, shows a before → after draft, then rewrites only those sections and adds a change-log entry. Use when the user says /tse-update-process-page, "update a TSE process", "edit the process page", "change the steps / video / owner of <process>", or wants to fix or refresh a page created by /tse-create-process-page.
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
`ToolSearch` → `select:mcp__claude_ai_Notion__notion-fetch,mcp__claude_ai_Notion__notion-update-page`

## Fields and sections (template order)

| # | Field | Where it lives on the page | When cleared |
|---|---|---|---|
| 1 | Title | page title property (`update_properties`) | not allowed |
| 2 | Icon | page icon | remove icon (`"none"`) |
| 3 | Purpose | `## Purpose` body | gray placeholder (required) |
| 4 | Trigger | `- **Trigger:**` line under `## When to use it` | gray placeholder (required) |
| 5 | Not for | `- **Not for:**` line under `## When to use it` | remove the line |
| 6 | Who does it | `## Who does it` table | remove the section |
| 7 | Before you start | `## Before you start` checklist | remove the section |
| 8 | Steps | numbered list under `## Steps` | gray placeholder (required) |
| 9 | Decision points | ⚠️ yellow callout right after the Steps list | remove the callout |
| 10 | Walkthrough video | `## 🎥 Walkthrough video` body | template's blue "Required" callout (the section always stays) |
| 11 | Gotchas | `## Gotchas` bullets | remove the section |
| 12 | Related links | `## Related links` bullets | remove the section |

Gray placeholders are the template's own text wrapped in `<span color="gray">…</span>`.

## Steps

1. **Read the index and template.** `notion-fetch` both. Collect the process pages under `## Processes` (title + URL). If the template's sections differ from the table above, follow the template and tell the user this skill file needs updating.

2. **Pick the page.** If the user named the process (args or conversation), match it against the list and offer it as the first option. Otherwise ask with `AskUserQuestion`:
   - Up to 3 process titles as options (the ones the user most likely means, or the most recent), plus `Cancel`. The question text says: "Not listed? Type the title in Other."
   - If what they type matches nothing, or more than one page, show the closest matches and ask again. Never guess.

3. **Read the page.** `notion-fetch` the chosen page. Record the current value of every field in the table, or "empty" for sections that aren't there. Keep the exact fetched text of each section: you need it as `old_str` later. Note any blocks that aren't part of the template (e.g. a 🧪 dummy banner). They must survive untouched.

4. **Pick the fields to change.** One `AskUserQuestion` call with three **multiSelect** questions:
   - "Basics": Title · Icon · Purpose · Trigger
   - "Who & how": Not for · Who does it · Before you start · Steps
   - "Extras": Decision points · Walkthrough video · Gotchas · Related links

   Each option's description shows the current value, shortened to about 60 characters, or "empty". Selecting nothing in all three means stop: nothing changes.

5. **Ask for the new values.** For the selected fields only, at most 4 questions per call, in template order. The options for each field:
   - `Keep current` (description: the current value). Lets the user back out of that field.
   - `Clear`: the "When cleared" behavior from the table. Not offered for Title.
   - For **list fields** (Before you start, Steps, Gotchas, Related links), the question text says: "Type the full new list in Other, separated by `;`. Start with `+` to add items to the end of the current list instead."
   - For **Who does it**, use the format `Role: responsibility; Role: responsibility`. `+` appends rows.
   - For **Walkthrough video**, type a URL in Other.
   - For **Icon**, type one emoji in Other, or choose `Pick one for me`.
   - Everything else: type the new text in Other.

6. **Check a new video.** YouTube: `curl -s -o /dev/null -w "%{http_code}" "https://www.youtube.com/oembed?url=<url>&format=json"` must return 200. Other hosts: `curl -sI` must return 2xx/3xx. If the check fails, tell the user and ask again (`Keep current` / `Clear` / Other). Don't embed a broken link.

7. **Confirm.** Show a compact table with Field, Before and After for the changed fields only. Then ask with `AskUserQuestion`: `Apply changes` / `Change a field` / `Cancel`. For **Change a field**, re-ask that one field and show the table again.

8. **Apply.**
   - Title and icon: `notion-update-page` with `command: "update_properties"` (title in `properties.title`, icon in `icon`).
   - Content: **one** `notion-update-page` call with `command: "update_content"` and one `content_updates` entry per changed section. `old_str` is the section's exact fetched text, from its heading up to the next heading. `new_str` is the rewritten section. Never use `replace_content`.
   - A field that was **empty and is now filled**: insert its section in template order. Anchor the `old_str` on the next section that does exist (e.g. replace `## Steps` with `## Before you start\n\n- [ ] …\n\n## Steps`).
   - Clearing a section: replace its text with an empty string, or with the placeholder for required fields.
   - **Change log:** append `; {YYYY-MM-DD} — updated {field list} — via /tse-update-process-page` to the existing gray change-log line. If the page has no change-log line, add the template's `---` and change-log line at the end.
   - Use the syntax the page already uses (callouts, `<video source="…">caption</video>`, `<mention url="…">` for links to other process pages). For anything new, read `notion://docs/notion-flavored-markdown-spec` first.
   - If Notion reports an unmatched `old_str`, re-fetch the page and retry once with the fresh text. If it fails again, stop and say which section didn't change.

9. **Verify.** `notion-fetch` the page and check that every changed section shows the new value and that nothing else changed. If the title changed, the index link updates on its own (it's a child page). Fetch the index to confirm.

10. **Report** in 3–5 lines: the page's raw URL, which fields changed, which were cleared, and whether the video is missing. Write raw URLs, not only markdown links.

## Rules

- One page per run.
- Change only the selected fields. Don't reword, reorder or "tidy" anything else on the page.
- Use only what the user gave. Don't invent steps, roles or links.
- Never delete the page, and never edit the template or the index content. Renaming a page through its title is fine.
- If the page isn't under `## Processes` on the index, stop and ask: it may be the template or something else.
