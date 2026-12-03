# TSE Process Skills

Claude Code skills for the **TSE Process Library** in Notion. The library is a single index page that links to one page per TSE process, and every process page follows the same baseline template.

| Skill | Command | What it does |
|---|---|---|
| [tse-create-process-page](tse-create-process-page/SKILL.md) | `/tse-create-process-page` | Asks for each template field through interactive questions (any field except the title can be left empty), shows a draft, then creates the process page under the index. Creating the page also adds its link to the index's **Processes** section. |
| [tse-update-process-page](tse-update-process-page/SKILL.md) | `/tse-update-process-page` | Lists the process pages, lets you pick one and the fields to change, asks for each new value interactively, shows a before → after table, then rewrites only those sections and adds a change-log entry. |

## Install

Run the commands on the system **where Claude Code runs**. If you use Claude Code inside WSL, use the WSL commands. If you use it in PowerShell or the Claude desktop app on Windows, use the Windows commands.

You need Git first (check with `git --version`):

- **macOS:** `xcode-select --install`
- **Linux / WSL (Ubuntu):** `sudo apt install git`
- **Windows:** `winget install --id Git.Git -e` (Claude Code on Windows needs Git for Windows anyway)

### macOS, Linux and WSL (Terminal)

```bash
git clone https://github.com/kylerequez-doss/tse-process-skills.git ~/tse-process-skills
mkdir -p ~/.claude/skills
ln -sfn ~/tse-process-skills/tse-create-process-page ~/.claude/skills/tse-create-process-page
ln -sfn ~/tse-process-skills/tse-update-process-page ~/.claude/skills/tse-update-process-page
```

### Windows (PowerShell)

```powershell
git clone https://github.com/kylerequez-doss/tse-process-skills.git "$HOME\tse-process-skills"
New-Item -ItemType Directory -Force -Path "$HOME\.claude\skills" | Out-Null
foreach ($s in "tse-create-process-page", "tse-update-process-page") {
  New-Item -ItemType Junction -Path "$HOME\.claude\skills\$s" -Target "$HOME\tse-process-skills\$s"
}
```

This uses directory junctions, which need no admin rights or Developer Mode.

### Then

Restart Claude Code (or open a new session) and type `/tse-` to check that both skills show up.

### Getting updates

The skills folder links to the clone, so pulling updates the skills:

- macOS / Linux / WSL: `git -C ~/tse-process-skills pull`
- Windows: `git -C "$HOME\tse-process-skills" pull`

## Requirements

- The **Notion** connector enabled in Claude, with access to the TSE Process Library pages.
- `curl` (used to check walkthrough video links before embedding them).

## Process page layout

Document info (team, created, last updated, video status) → Purpose → Scope (applies when / does not apply to) → Roles and responsibilities → Prerequisites → Procedure (+ decision points) → Walkthrough video → Known issues → References → Revision history (date, change, and who made it).

The live layout comes from the **Process Template (Baseline)** page in Notion. If the template changes, the skill follows the template and tells you that the skill file needs updating.
