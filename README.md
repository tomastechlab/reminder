# Reminder

A simple CLI tool for desktop notification reminders.

## Features

- Add one-time or recurring reminders (daily, weekly, monthly)
- Edit and delete reminders
- List upcoming or past reminders
- Test notifications
- Trigger notifications via cron or systemd timer

## Commands

```
reminder add <text> <time> [--recurring daily|weekly|monthly]
reminder list [--past]
reminder edit <id> [options]
reminder delete <id>
reminder test
reminder check
```

### add
Add a new reminder.

```
reminder add "Meeting" "14:30"
reminder add "Meeting" "2026-03-10 14:30"
reminder add "Standup" "next monday 9:00" --recurring weekly
```

### list
List upcoming reminders. Use `--past` to show all reminders including past ones.

```
reminder list
reminder list --past
```

### edit
Edit an existing reminder. Requires the reminder ID from `reminder list`.

```
reminder edit 1 --text "New text"
reminder edit 1 --time "15:00"
reminder edit 1 --recurring daily
reminder edit 1 --enable
reminder edit 1 --disable
```

### delete
Delete a reminder by ID.

```
reminder delete 1
```

### test
Send a test notification to verify notifications are working.

```
reminder test
```

### check
Check for due reminders and send notifications. This is the command to run from cron(check below) or a systemd-timer.

```
reminder check
```

## Time Formats

The script uses the `date` command for parsing, so it supports many formats:

- `14:30` - Today at 14:30
- `2026-03-10 14:30` - Specific date and time
- `tomorrow 9am` - Tomorrow at 9:00
- `next monday 10:00` - Next Monday at 10:00

## Automation

Run `reminder check` periodically to trigger notifications. Two common methods:

### Cron

Add to your crontab (`crontab -e`):

```
* * * * * /path/to/reminder check
```

This runs every minute.

## Storage

Database location: `~/.local/share/reminder/reminder.db`
