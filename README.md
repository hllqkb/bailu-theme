# Bailu 白鹭

A warm terminal palette: ink on rice paper with a vermilion seal accent, plus a night-ink dark variant. MIT licensed.

| Role | Paper (light) | Ink (dark) |
| --- | --- | --- |
| Background | `#f6f1e7` | `#1b1a17` |
| Foreground | `#22201c` | `#ece5d6` |
| Vermilion 朱 (accent) | `#b5432f` | `#d9654e` |
| Deep vermilion 深朱 | `#8f3322` | |
| Indigo 黛 | `#2f5d7c` | `#7fa8c4` |
| Ochre 赭 | `#8a6414` | `#d4a94a` |
| Olive 橄榄 | `#4f6b2a` | `#93b267` |
| Plum 紫 | `#6b4a6e` | `#b393b6` |
| Crimson 绛 | `#a3263a` | `#e0707f` |
| Muted 灰 | `#6b665c` | `#a39d90` |
| Border | `#ddd3c2` | `#3a3730` |

Every Paper text color reads at WCAG AA (4.5:1) or better on the Paper background, except the subtle gray `#8f897d` (3.1:1) meant for comments and rules.

The canonical values are in [`palette.json`](palette.json).

## Files

- `iterm2/bailu-paper.itermcolors`, `iterm2/bailu-ink.itermcolors`: iTerm2 color presets (Profiles, Colors, Color Presets, Import).
- `claude-code/bailu.json`, `claude-code/bailu-night.json`: Claude Code custom themes. Copy to `~/.claude/themes/` and pick them in `/theme`.

## Screenshots

Claude Code with the prismantis `bailu-light` theme in iTerm2 (`bailu-paper`, LXGW WenKai Mono):

![Code block](screenshots/prismantis-code.png)
![Tables](screenshots/prismantis-tables.png)
![Task list and prose](screenshots/prismantis-lists.png)

## License

[MIT](LICENSE)
