# Pomodoro Timer

## Overview

DevBuddy includes a built-in Pomodoro timer to help you focus with structured work and break intervals. It supports presets, desktop notifications, auto-start of the next phase, a menu bar (tray) indicator on macOS, and a global shortcut to start/pause.

## Getting Started

1. Open the Pomodoro page from the sidebar.
2. Click "Start" to begin a work session. Use "Pause" or "Reset" as needed.
3. At the end of each phase, a desktop notification will alert you to switch phases.

## Controls

- Start / Pause / Reset controls
- Phase badge shows current phase: Work, Short Break, Long Break
- Session counter increments after each completed Work phase

## Presets

Use the quick preset buttons to apply common schedules:

- 25 / 5 / 15 (Work / Short Break / Long Break)
- 50 / 10 / 20
- 90 / 15 / 30

You can also manually edit minutes for each phase. Changes are saved automatically.

## Menu Bar (Tray) Indicator

On macOS, the remaining time is displayed in the menu bar (tray). It updates every second during a running session and clears when paused or reset. The tooltip is also updated on all platforms.

## Notifications

- Desktop notifications are shown at the end of every phase (Work or Break).
- Clicking the notification brings DevBuddy to the foreground.
- Ensure App Settings → Notifications is enabled for notifications to appear.

## Global Shortcut

- Cmd/Ctrl + Shift + P toggles Start/Pause from anywhere. If the window is hidden, it is brought to the foreground.

## Configuration (persisted)

Pomodoro preferences are stored in the application configuration and persist across restarts:

- Work minutes
- Short break minutes
- Long break minutes
- Sessions before long break
- Auto-start next phase

## Tips

- Pair Pomodoro with Tasks: pick a task to focus on during a session and mark progress when the session completes.
- Use longer breaks after several sessions to avoid fatigue.

## Troubleshooting

- If notifications do not appear, enable App Settings → Notifications.
- On macOS, if the tray text is not visible, the tooltip still shows remaining time. You can keep the main window open to see the large countdown.


