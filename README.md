# Ghostty Config

My personal [Ghostty](https://ghostty.org) terminal configuration for macOS — tuned for a clean look, comfortable splits, and a global quick-drop terminal.

## Preview

- **Theme:** Cobalt Next Dark
- **Font:** JetBrainsMono Nerd Font, 14pt
- **Window:** padded, 96% opacity, native macOS tabs
- **Quick Terminal:** drops from the top on `⌘ + \``

## Requirements

- [Ghostty](https://ghostty.org/download) 1.0+ (macOS)
- [JetBrainsMono Nerd Font](https://www.nerdfonts.com/font-downloads)

Install the font quickly with Homebrew:

```bash
brew install --cask font-jetbrains-mono-nerd-font
```

## Install

Ghostty reads its config from `~/Library/Application Support/com.mitchellh.ghostty/config` on macOS.

### Option 1 — symlink (recommended)

Keeps the repo as the source of truth; edits sync automatically.

```bash
git clone https://github.com/Misoto22/ghostty-config.git ~/local-projects/personal-projects/ghostty-config

mkdir -p "$HOME/Library/Application Support/com.mitchellh.ghostty"
ln -sf "$HOME/local-projects/personal-projects/ghostty-config/config" \
       "$HOME/Library/Application Support/com.mitchellh.ghostty/config"
```

### Option 2 — copy

```bash
cp config "$HOME/Library/Application Support/com.mitchellh.ghostty/config"
```

Reload Ghostty (`⌘ + Shift + ,`) or restart the app to apply.

## Keybinds

### Window & screen

| Shortcut          | Action              |
| ----------------- | ------------------- |
| `⌘ + Shift + ↵`   | Toggle fullscreen   |
| `⌘ + K`           | Clear screen        |
| `⌘ + \``          | Quick terminal (global drop-down) |

### Tabs

| Shortcut | Action       |
| -------- | ------------ |
| `⌘ + T`  | New tab      |
| `⌘ + W`  | Close surface |

### Splits

Native splits — complements tmux, not replacing it.

| Shortcut            | Action                 |
| ------------------- | ---------------------- |
| `⌘ + D`             | Split right            |
| `⌘ + Shift + D`     | Split down             |
| `⌘ + ⌥ + ← / → / ↑ / ↓` | Focus split in direction |

## Notes

- `macos-option-as-alt = true` — lets terminal apps (vim, tmux, zsh) receive proper Alt keys.
- `copy-on-select = clipboard` — highlighted text goes straight to the system clipboard.
- `scrollback-limit = 100000` — long scrollback for debugging long builds/logs.
- `confirm-close-surface = false` — skip the confirm dialog on close.

## License

MIT — use freely, tweak to taste.
