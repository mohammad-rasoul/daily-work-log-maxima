---
name: daily-work-log
description: Build the user's daily work log from Outlook and Teams, estimate hours for an 8h day, suggest ClickUp lists/tasks, and log time after approval. Use for "daily log" or logging a day's work.
---

# Daily Work Log

Target date: today, unless the user gives a date (or a date range: repeat per day). Workweek is Sunday–Thursday, 8h per day. User email: mohamad.rasoul@maximagroup.ae. Use the user's timezone from ClickUp `clickup_get_user` for dates.

## 1. Gather the day's work
- Outlook (Microsoft 365 connector, `outlook_email_search`):
  - `folderName: "Sent Items"` + `afterDateTime`/`beforeDateTime` for the day.
  - `folderName: "Inbox"` + same dates. Page through all results (`nextOffset`).
  - Read a full email with `read_resource` only when the summary isn't enough.
- Teams (`chat_message_search`): `query: "*"`, `sender: mohamad.rasoul@maximagroup.ae`, same date range; page through. Then search without sender for replies when context is unclear.
  - Skip greetings, small talk, personal or off-topic chats, and anything sensitive. Voice notes can't be read — mention if a day relies on them.
- From this, list only the USER's own tasks, grouped by high-level task (project/client), short English bullets.

## 2. Estimate hours
- Give each task realistic hours from the evidence.
- Never fill gaps automatically (no auto study/course time). If the total is under 8h, state how many hours are missing and ask the user what they worked on.

## 3. Suggest where to log — do not log yet
- Call `clickup_get_time_entries` for the day (no task_id) and flag anything already logged.
- For each task, find the right ClickUp list (search the workspace / `clickup_filter_tasks` on candidate lists, `include_closed: true`) and look for an existing task with the same meaning.
- Show one table: Task | Hours | Suggested list (name + ID) | Existing task (name + link) or "new task: <name>"
- Wait for the user's approval or corrections.

## 4. After approval
- Log exactly what was approved with `clickup_add_time_entry`; never duplicate an entry that already exists.
- Create new tasks only where approved (`clickup_create_task`, assignee "me").
- Start times from 09:00, back-to-back, so entries don't overlap within the day; don't overlap entries already logged that day.
- To move an entry to another task, use `clickup_execute_operator` with `time_entry.update` and body `task_id` (call `clickup_get_operators` first).

## 5. Finish
- Reply briefly: what was logged (task links + hours), what's still pending for tomorrow, upcoming deadlines.
- Write ClickUp tasks as inline markdown links with the task name as text.
