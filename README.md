# appearance-schedule

Clock-based Light and Dark for macOS. System Settings only offers Light, Dark, and solar Auto. This switches on times you choose and turns Auto off so the system helper cannot override the range.

## Install

```bash
./appearance-schedule install
```

That loads `~/Library/LaunchAgents/com.anton.appearance-schedule.plist`. The agent runs at login, about once a minute, and when the config file changes. It has no menu-bar icon.

## Set the range

The first time is when Dark starts. The second is when Light starts. Times are local, 24-hour `HH:MM`. A range that crosses midnight stays dark overnight.

```bash
appearance-schedule 19:00 07:00
appearance-schedule status
```

The range is stored in `~/.config/appearance-schedule/config`. Change it by running the command again. Nothing is scheduled until you set the times.
