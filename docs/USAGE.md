# Usage

[← back to README](../README.md)

## Commands

```bash
osu-report                  # full dashboard, opens in your browser
osu-report --term           # draw it in the terminal instead
osu-report --brief          # Markdown digest to stdout
osu-report --brief --copy   # ...and straight onto your clipboard
osu-report --hours 3        # narrow the session window (default 6; osu! only shares about the last 24 hours, up to 100 plays)
osu-report --fast           # skip replay downloads, use what's cached
osu-report --offline        # no network at all; render from local logs
osu-report --image          # draw the report inline in the terminal
```

`osu-stats` is the older text-only summary. It still works if you prefer it.

### Less common options

| Flag | Does |
|---|---|
| `--top N` | how many all-time best plays to list (default 10) |
| `--session-top N` | how many of the session's best to list (default 5 in the browser, 10 in the terminal) |
| `--out PATH` | write the report somewhere specific |
| `--no-open` | build the report but don't launch a browser |
| `--notify` | send a desktop notification too (Linux) |
| `--no-save` | don't append a snapshot to your history |
| `--no-color` | plain terminal output, no ANSI colour |

---

## Keyboard shortcuts

If you chose the Hyprland option during install:

| Key | Does |
|---|---|
| `Super+Shift+O` | build and open a report now |
| `Super+Shift+B` | copy the AI digest to your clipboard |

---

## The automatic report

A small watcher runs in the background:

1. polls every 20 seconds for an osu! process
2. waits 60 seconds after it exits, so the last score can submit
3. builds the report and opens it

It holds a lock, so it can't accidentally start twice.

### Changing how it appears

| Mode | Result |
|---|---|
| `browser` | HTML dashboard in a new browser window (default) |
| `term` | the ANSI dashboard in a terminal window |
| `image` | the report drawn inline in the terminal (Linux only) |

**Linux** — edit `MODE` at the top of `~/.local/bin/osu-session-watch.sh`, or
set `OSU_REPORT_MODE`.

**Windows** — set `OSU_REPORT_MODE` as a user environment variable, or edit
`$Mode` at the top of `osu-session-watch.ps1`.

### Which terminal it opens

For `term` and `image` mode the watcher opens a terminal window. It uses
`$TERMINAL` if you've set it, otherwise the first of these that's installed:

```
foot  kitty  ghostty  wezterm  alacritty  konsole
gnome-terminal  xfce4-terminal  tilix  urxvt  xterm
```

If none are found it falls back to opening the report in your browser.

### Restart the watcher after changing it

Bash reads a script as it runs, so an edit doesn't reach the running process:

```bash
pkill -f osu-session-watch.sh; setsid ~/.local/bin/osu-session-watch.sh &>/dev/null &
```

On Windows, end the `powershell` process running the watcher in Task Manager,
then run the shortcut in your Startup folder again.

---

## Inside the report

| | |
|---|---|
| **Replay session** | plays your session back in order, one hit circle per play. Arrow keys step through it |
| **Sound** | off until you turn it on |
| **Hear it** | streams the map's preview from `b.ppy.sh`, only when you press it |
| **Share card** | makes a 1200×630 PNG on your machine. Nothing is uploaded |

Animations switch off if your system asks for reduced motion.

---

## The AI digest

```bash
osu-report --brief --copy
```

Puts a Markdown report on your clipboard. Paste it into Claude or ChatGPT and
ask where to focus.

It breaks your performance down by star rating, BPM, approach rate, overall
difficulty and circle size — plus the caveats needed to read those numbers
correctly, so the model doesn't draw the wrong conclusion.

---

## Where things live

### Linux

```
~/.local/bin/osu-report              the dashboard generator
~/.local/bin/osu-report-ui.html      the page it fills in
~/.local/bin/osu-stats               text summary (also the shared API layer)
~/.local/bin/osu-session-watch.sh    the background watcher
~/.config/osu-tracker/config.json    your credentials (chmod 600)
~/.local/share/osu-tracker/
├── history.jsonl                    profile snapshots over time
├── score-ur.jsonl                   computed unstable rates, cached
├── beatmaps/                        beatmap cache used for UR
├── images/                          avatar and cover, cached
└── reports/                         generated reports
    ├── latest.html                  most recent dashboard
    └── latest-brief.md              most recent AI digest
```

### Windows

| | |
|---|---|
| Programs | `%LOCALAPPDATA%\Programs\osu-session-report\` |
| Config | `%APPDATA%\osu-tracker\` |
| Data & reports | `%LOCALAPPDATA%\osu-tracker\` |

Reports rotate automatically — the last 5 HTML files and 40 digests are kept.
Each report is about 1.2 to 1.5 MB, because its font and artwork are built in, so
total disk use settles around 9 MB plus 1 MB of cached beatmap art.

Every report is one file. You can send it to someone and it still works.

---

## Uninstall

```bash
./uninstall.sh                  # Linux
```
```powershell
.\uninstall.ps1                 # Windows
```

Removes the scripts and the autostart entry. Your data and config are left
alone unless you pass `--purge`.
