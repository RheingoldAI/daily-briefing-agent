# Claude Daily Briefing

A [Claude Code](https://docs.anthropic.com/en/docs/claude-code) skill that acts as your **Chief of Staff** — it gathers your calendar, emails, and Teams messages from Microsoft 365, synthesizes them into a prioritized daily briefing, and sends it as a polished HTML email to your inbox every morning.

![Daily Briefing Example](docs/email-example.png)

## What It Does

Every morning (or on-demand via `/briefing`), Claude Code:

1. **Pulls your calendar** for the day — meetings, conflicts, focus time blocks, cancellations
2. **Scans your email** for unread messages with action items, requests, or follow-ups (last 3 days)
3. **Searches Teams** for messages mentioning you or containing action items (last 3 days)
4. **Finds flagged emails** from the last 30 days (drops anything older than 90 days)
5. **Prioritizes action items** across all sources:
   - 🔴 **Critical** — explicit deadlines
   - 🟠 **High** — requests from leadership, multi-channel items
   - 🟡 **Medium** — recent unresolved items
   - ⚪ **Low** — everything else
6. **Sends a formatted HTML email** to your inbox with:
   - 📅 Today's schedule with conflict detection and color-coded badges
   - 🎯 Prioritized action items with colored borders
   - 🚩 Recently flagged emails
   - 📊 Summary stats (meetings, action items, conflicts, flagged)

The HTML template is **Outlook-compatible** — uses table-based layout, inline styles, and VML for the gradient header. No modern CSS that Outlook strips.

## Prerequisites

### 1. Claude Code CLI

Install [Claude Code](https://docs.anthropic.com/en/docs/claude-code):

```bash
npm install -g @anthropic-ai/claude-code
```

### 2. Microsoft 365 MCP Servers

This skill requires **three M365 MCP servers** connected to Claude Code. These provide access to your calendar, email, and Teams via the Microsoft Graph API.

| MCP Server | Purpose | Tools Used |
|---|---|---|
| **m365-calendar** | Read calendar events | `ListCalendarView` |
| **m365-mail** | Search email, send email | `SearchMessages`, `SendEmailWithAttachments` |
| **m365-teams** | Search Teams messages | `SearchTeamsMessages` |

To set up the M365 MCP servers, follow the instructions in the [Microsoft 365 Agents SDK documentation](https://github.com/nicholasgriffintn/mcp-m365) or your organization's MCP server setup guide. The exact configuration depends on your MCP server provider.

Add the MCP server configurations to your Claude Code settings file (`~/.claude/settings.json` or project-level `.claude/settings.json`). The MCP server entries go in the `"mcpServers"` section.

### 3. Tool Permissions

For the briefing to run **hands-free** (no approval prompts), add these tools to your Claude Code allowlist. Merge the following into `~/.claude/settings.json`:

```json
{
  "permissions": {
    "allow": [
      "Bash",
      "mcp__m365-calendar__*",
      "mcp__m365-mail__*",
      "mcp__m365-teams__*"
    ]
  }
}
```

See [`settings-example.json`](settings-example.json) for the full example.

## Installation

### 1. Install the Skill

Copy the `SKILL.md` file into your Claude Code skills directory:

```bash
# Create the skill directory
mkdir -p ~/.claude/skills/briefing

# Copy the skill file
cp SKILL.md ~/.claude/skills/briefing/SKILL.md
```

### 2. Personalize It

Open `~/.claude/skills/briefing/SKILL.md` and replace the placeholders:

| Placeholder | Replace With | Example |
|---|---|---|
| `{{YOUR_EMAIL}}` | Your work email address | `jdoe@company.com` |
| `{{YOUR_FIRST_NAME}}` | Your first name | `Jane` |

### 3. Run It

In Claude Code, type:

```
/briefing
```

Your briefing email will arrive in your inbox within about 30 seconds.

## Automated Daily Schedule (Optional)

Want the briefing waiting in your inbox every morning? Use the included Windows Task Scheduler template.

### Setup

1. Open `daily-briefing-task.xml` and replace the placeholders:

   | Placeholder | Replace With | How to Find It |
   |---|---|---|
   | `{{YOUR_USERNAME}}` | Your Windows username | Run `whoami` in terminal |
   | `{{CLAUDE_CLI_PATH}}` | Full path to `claude.exe` | Run `where claude` in terminal |
   | `{{WORKING_DIR}}` | Any directory on your machine | e.g., `C:\Users\jdoe\dev` |

2. Register the task via PowerShell (run as your user):

   ```powershell
   Register-ScheduledTask -TaskName "Claude Daily Briefing" -Xml (Get-Content "daily-briefing-task.xml" -Raw) -Force
   ```

3. Verify it's registered:

   ```powershell
   Get-ScheduledTask -TaskName "Claude Daily Briefing"
   ```

### Task Behavior

| Setting | Value |
|---|---|
| **Schedule** | Monday–Friday at 8:30 AM |
| **Wake from sleep** | Yes — wakes your laptop to run |
| **Missed trigger** | Runs immediately when you log in |
| **Network required** | Yes — waits for connectivity |
| **Battery** | Runs on battery power |
| **Timeout** | 10 minutes |

To change the time, edit the `<StartBoundary>` value in the XML (e.g., `T07:00:00` for 7 AM) or edit it in Task Scheduler after importing.

### macOS / Linux

Use `cron` instead of Task Scheduler:

```bash
# Edit crontab
crontab -e

# Add this line (runs at 8:30 AM weekdays)
30 8 * * 1-5 /usr/local/bin/claude -p "/briefing" --allowedTools "Bash,mcp__m365-calendar__*,mcp__m365-mail__*,mcp__m365-teams__*"
```

## Customization

### Change the Email Design

The full HTML template is in `SKILL.md`. It uses:
- **Table-based layout** (Outlook-compatible, no `<div>`)
- **Inline styles only** (no `<style>` blocks or CSS classes)
- **VML conditional comments** for the gradient header in Outlook desktop
- **Color-coded priority borders** (red/orange/yellow/gray)

### Change Priority Rules

Edit the "Step 3: Synthesize and prioritize action items" section in `SKILL.md` to adjust what counts as critical, high, medium, or low.

### Change Data Sources

Edit the "Step 1: Gather data" section in `SKILL.md` to adjust search queries, time ranges, or add additional data sources.

## Project Structure

```
claude-daily-briefing/
├── SKILL.md                  # The Claude Code skill (copy to ~/.claude/skills/briefing/)
├── daily-briefing-task.xml   # Windows Task Scheduler template for automation
├── settings-example.json     # Example Claude Code permissions config
└── README.md                 # This file
```

## Troubleshooting

| Issue | Solution |
|---|---|
| Tool approval prompts | Add tools to allowlist in `~/.claude/settings.json` (see Prerequisites) |
| Stale flagged emails | The skill auto-drops items > 90 days; adjust the search query in Step 1 if needed |
| Email renders poorly in Outlook | The template is already Outlook-optimized; if you customize, stick to tables + inline styles |
| Scheduled task doesn't run | Check Task Scheduler history; ensure Claude Code auth tokens are valid |
| Calendar times are wrong | The skill converts UTC to your local timezone; verify your timezone in the parsing step |

## License

MIT
