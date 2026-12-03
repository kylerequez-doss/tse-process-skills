# TSE Process Skills

Claude Code skills for the **TSE Process Library** in Notion. The library is a single index page that links to one page per TSE process, and every process page follows the same baseline template.

| Skill | Command | What it does |
|---|---|---|
| [tse-create-process-page](tse-create-process-page/SKILL.md) | `/tse-create-process-page` | Asks for each template field through interactive questions (any field except the title can be left empty), shows a draft, then creates the process page under the index. Creating the page also adds its link to the index's **Processes** section. |
| [tse-update-process-page](tse-update-process-page/SKILL.md) | `/tse-update-process-page` | Lists the process pages, lets you pick one and the fields to change, asks for each new value interactively, shows a before → after table, then rewrites only those sections and adds a change-log entry. |

## Install

```bash
git clone git@github.com:kylerequez-doss/tse-process-skills.git ~/tse-process-skills
ln -s ~/tse-process-skills/tse-create-process-page ~/.claude/skills/tse-create-process-page
ln -s ~/tse-process-skills/tse-update-process-page ~/.claude/skills/tse-update-process-page
```

Restart Claude Code (or open a new session), then run `/tse-create-process-page`.

## Requirements

- The **Notion** connector enabled in Claude, with access to the TSE Process Library pages.
- `curl` (used to check walkthrough video links before embedding them).

## Process page layout

Document info (team, last updated, video status) → Purpose → Scope (applies when / does not apply to) → Roles and responsibilities → Prerequisites → Procedure (+ decision points) → Walkthrough video → Known issues → References → Revision history.

The live layout comes from the **Process Template (Baseline)** page in Notion. If the template changes, the skill follows the template and tells you that the skill file needs updating.
