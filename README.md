# gh-notify

A terminal-based GitHub PR notification bot that polls for PRs you care about. Uses only the `gh` CLI and tools built into macOS — no additional installations required.

## What It Watches

- **PRs you created** — track review status, comments, and updates
- **PRs where you're requested as a reviewer** — never miss a review request
- **PRs you've commented on** — stay in the loop on discussions

## Requirements

- **macOS Tahoe 26.2+** (or any Unix with bash & python3)
- **[gh CLI](https://cli.github.com)** — authenticated via `gh auth login`
- That's it. No brew installs, no pip packages, no node modules.

## Quick Start

```bash
# Clone the repo
git clone https://github.com/joshzhang5/gh-notify-bot.git
cd gh-notify-bot

# Make sure gh is authenticated
gh auth status

# Run it
./gh-notify
```

## Usage

```
gh-notify [command] [options]

COMMANDS
    watch       Start the polling watcher (default)
    once        Run a single poll and exit
    clear       Clear all seen-PR state
    status      Show current config and state info
    help        Show this help message

OPTIONS
    -i, --interval SEC    Polling interval in seconds (default: 60)
    -c, --compact         Compact single-line output
    -q, --quiet           No desktop notifications or sounds
    --no-color            Disable colored output
    --max-age DAYS        Ignore PRs older than DAYS (default: 30)
```

### Examples

```bash
# Default: poll every 60s with desktop notifications
./gh-notify

# Single check, then exit
./gh-notify once

# Poll every 2 minutes, compact output
./gh-notify -i 120 --compact

# Quiet mode (no sounds or notifications), just terminal output
./gh-notify -q

# Reset tracked state (everything shows as [NEW] again)
./gh-notify clear
```

## Output

PRs are categorized and color-coded:

- `[NEW]` — PR seen for the first time (green, triggers macOS notification)
- `[UPD]` — PR has been updated since last poll (yellow, triggers macOS notification)
- `[---]` — No changes since last poll (dimmed)

Each PR shows: repo, number, title, review status badge, URL, comment/review counts, and age.

## Desktop Notifications

On macOS, new and updated PRs trigger native Notification Center alerts via `osascript`. Disable with `-q` or `GH_NOTIFY_DESKTOP=false`.

## Environment Variables

| Variable | Default | Description |
|---|---|---|
| `GH_NOTIFY_INTERVAL` | `60` | Polling interval in seconds |
| `GH_NOTIFY_SOUND` | `true` | Play sound on new notifications |
| `GH_NOTIFY_DESKTOP` | `true` | Show macOS Notification Center alerts |
| `GH_NOTIFY_COLOR` | `true` | Colorized terminal output |
| `GH_NOTIFY_COMPACT` | `false` | Single-line per PR |
| `GH_NOTIFY_MAX_AGE` | `30` | Ignore PRs older than N days |
| `GH_NOTIFY_STATE_DIR` | `~/.gh-notify` | Where state/config is stored |

## Auto-Start with launchd (Optional)

To run gh-notify automatically on login:

```bash
# Copy the LaunchAgent plist
cp com.gh-notify.plist ~/Library/LaunchAgents/

# Edit the plist to set the correct path to gh-notify
# (update /path/to/gh-notify-bot/gh-notify to your actual path)

# Load it
launchctl load ~/Library/LaunchAgents/com.gh-notify.plist

# To stop it
launchctl unload ~/Library/LaunchAgents/com.gh-notify.plist
```

## State

Seen-PR state is stored in `~/.gh-notify/seen.json`. This tracks the last `updatedAt` timestamp for each PR so only genuinely new/updated PRs trigger notifications.

Run `./gh-notify clear` to reset.

## License

MIT
