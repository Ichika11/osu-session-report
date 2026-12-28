# Screenshots

[← back to README](../README.md)

## The dashboard

Your pp, what changed, and every play of the session as a hit circle. Press
**Replay session** to watch it back in order.

![The dashboard](dashboard.jpg)

## The session

The best play gets its own banner. Retries of the same map are grouped, so you
can see whether they got you anywhere, next to your record on that map.

![Best play and retries](composition.jpg)

## Top plays

All 100, with search, sorting and grade filters. Open a row for the full stats.

![Top plays](top-plays.jpg)

## Growth and consistency

Performance, rank, accuracy and play count over 7 days, 30 days or everything
recorded. Unstable rate is compared before and after on maps of similar star
rating, so playing harder maps doesn't skew it.

![Growth and consistency](charts.jpg)

## In the terminal

```bash
osu-report --term
```

![Terminal report](terminal.jpg)

Charts are drawn in braille — 2×4 dots per character cell, eight times the
resolution of block sparklines.

Works in any terminal with 24-bit colour and a font carrying braille: kitty,
alacritty, ghostty, foot, wezterm, Windows Terminal.

`--image` draws the full graphical report inline instead. chafa picks whatever
image protocol your terminal speaks — the kitty protocol in kitty and ghostty,
sixels in foot and wezterm — and falls back to block art where there's none.

![Terminal charts](terminal-charts.jpg)
