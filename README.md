# Daily Work Log — Claude Skill

A Claude skill that builds your daily work log from **Outlook** and **Microsoft Teams**, estimates hours for an 8-hour workday, suggests the right **ClickUp** list and task for each item, and logs time only after you approve.

## What it does

1. Reads your Outlook (Inbox + Sent Items) and Teams chats for the day.
2. Lists only your own tasks, grouped by project/client.
3. Estimates hours per task (8h day, Sunday–Thursday).
4. If there's a gap under 8h, it **asks** what you worked on — it never fills time automatically.
5. Suggests a ClickUp list (name + ID) and an existing task, or a new task name — then waits for your approval.
6. Logs approved time to ClickUp without duplicates or overlapping entries.
7. Summarizes what was logged, what's pending, and upcoming deadlines.

## Requirements

- Claude with skills enabled (claude.ai, Claude desktop app, or Claude Code).
- Connectors enabled:
  - **Microsoft 365** (Outlook mail + Teams chat search)
  - **ClickUp**

## Repository structure

```
daily-work-log-skill/
├── README.md
└── daily-work-log/
    └── SKILL.md
```

## Installation

### Option 1 — Claude app (claude.ai / desktop)

1. Zip the `daily-work-log` folder (the folder that contains `SKILL.md`):
   ```bash
   cd daily-work-log-skill
   zip -r daily-work-log.zip daily-work-log
   ```
2. In Claude, open **Settings → Capabilities → Skills** (location may vary).
3. Click **Upload skill** and select `daily-work-log.zip`.
4. Make sure the Microsoft 365 and ClickUp connectors are connected.

### Option 2 — Claude Code (personal, all projects)

```bash
git clone <your-repo-url> daily-work-log-skill
mkdir -p ~/.claude/skills
cp -r daily-work-log-skill/daily-work-log ~/.claude/skills/
```

### Option 3 — Claude Code (one project only)

```bash
mkdir -p .claude/skills
cp -r daily-work-log-skill/daily-work-log .claude/skills/
```

Restart Claude Code after installing.

## Usage

Type one of:

- `daily log` — logs today
- `daily log for Dec 9` — logs a specific day
- `daily log from Dec 7 to Dec 9` — logs each day in the range

Claude will show a table like:

| Task | Hours | Suggested list (name + ID) | Existing task or new |
|---|---|---|---|
| Reem Bank – deployment support | 3 | Dev (901810492123) | Support Client in Deployment |
| … | … | … | … |

Reply with approval or corrections, and Claude logs the time.

## Customizing

Edit `daily-work-log/SKILL.md`:

- **Email address** — change `mohamad.rasoul@maximagroup.ae` to yours.
- **Workweek / hours** — change "Sunday–Thursday, 8h per day".
- **Start time** — change "Start times from 09:00".

## Push to GitHub

```bash
cd daily-work-log-skill
git init
git add .
git commit -m "Add daily-work-log Claude skill"
git branch -M main
git remote add origin https://github.com/<your-user>/daily-work-log-skill.git
git push -u origin main
```
