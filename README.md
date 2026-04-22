<div align="center">

# 👻 Ghostty Config

### A clean, opinionated [Ghostty](https://ghostty.org) setup for macOS

*Cobalt darkness · JetBrains Mono · native splits · global quick-drop terminal*

<br />

[![Platform](https://img.shields.io/badge/platform-macOS-000?style=flat-square&logo=apple&logoColor=white)](https://ghostty.org/download)
[![Ghostty](https://img.shields.io/badge/Ghostty-1.0%2B-8A2BE2?style=flat-square)](https://ghostty.org)
[![Font](https://img.shields.io/badge/font-JetBrainsMono_Nerd-06B6D4?style=flat-square)](https://www.nerdfonts.com/)
[![License](https://img.shields.io/badge/license-MIT-22c55e?style=flat-square)](#-license)

</div>

---

## ✨ Highlights

<table>
  <tr>
    <td width="25%" valign="top">

**🎨 Theme**
Cobalt Next Dark

    </td>
    <td width="25%" valign="top">

**🔤 Font**
JetBrainsMono Nerd · 14pt

    </td>
    <td width="25%" valign="top">

**🪟 Window**
Padded · 96% opacity · native tabs

    </td>
    <td width="25%" valign="top">

**⚡ Quick Term**
Drops from top on <kbd>⌘</kbd> <kbd>`</kbd>

    </td>
  </tr>
</table>

---

## 📦 Requirements

| Tool | Why |
| ---- | --- |
| [Ghostty](https://ghostty.org/download) `1.0+` | The terminal itself |
| [JetBrainsMono Nerd Font](https://www.nerdfonts.com/font-downloads) | Icons + ligatures in status lines |

<details>
<summary><b>Install the font with Homebrew</b></summary>

```bash
brew install --cask font-jetbrains-mono-nerd-font
```

</details>

---

## 🚀 Install

> Ghostty loads its config from
> `~/Library/Application Support/com.mitchellh.ghostty/config`

### Option 1 — Symlink *(recommended)*

The repo stays the source of truth; edits sync automatically.

```bash
git clone https://github.com/Misoto22/ghostty-config.git \
  ~/local-projects/personal-projects/ghostty-config

mkdir -p "$HOME/Library/Application Support/com.mitchellh.ghostty"

ln -sf "$HOME/local-projects/personal-projects/ghostty-config/config" \
       "$HOME/Library/Application Support/com.mitchellh.ghostty/config"
```

### Option 2 — Copy

```bash
cp config "$HOME/Library/Application Support/com.mitchellh.ghostty/config"
```

Then reload with <kbd>⌘</kbd> <kbd>⇧</kbd> <kbd>,</kbd> — or just restart Ghostty.

---

## ⌨️ Keybinds

### Window & Screen

| Shortcut | Action |
| :--- | :--- |
| <kbd>⌘</kbd> <kbd>⇧</kbd> <kbd>↵</kbd> | Toggle fullscreen |
| <kbd>⌘</kbd> <kbd>K</kbd> | Clear screen |
| <kbd>⌘</kbd> <kbd>`</kbd> | Global quick terminal |

### Tabs

| Shortcut | Action |
| :--- | :--- |
| <kbd>⌘</kbd> <kbd>T</kbd> | New tab |
| <kbd>⌘</kbd> <kbd>W</kbd> | Close surface |

### Splits

> Native splits — complements tmux, doesn't replace it.

| Shortcut | Action |
| :--- | :--- |
| <kbd>⌘</kbd> <kbd>D</kbd> | Split right |
| <kbd>⌘</kbd> <kbd>⇧</kbd> <kbd>D</kbd> | Split down |
| <kbd>⌘</kbd> <kbd>⌥</kbd> <kbd>←</kbd> | Focus split left |
| <kbd>⌘</kbd> <kbd>⌥</kbd> <kbd>→</kbd> | Focus split right |
| <kbd>⌘</kbd> <kbd>⌥</kbd> <kbd>↑</kbd> | Focus split up |
| <kbd>⌘</kbd> <kbd>⌥</kbd> <kbd>↓</kbd> | Focus split down |

---

## 🧠 Why these settings

<details>
<summary><b><code>macos-option-as-alt = true</code></b></summary>

Lets terminal apps (vim, tmux, zsh) receive real <kbd>Alt</kbd> keys instead of macOS typography characters.

</details>

<details>
<summary><b><code>copy-on-select = clipboard</code></b></summary>

Highlight → it's on the system clipboard. No <kbd>⌘</kbd> <kbd>C</kbd> needed.

</details>

<details>
<summary><b><code>scrollback-limit = 100000</code></b></summary>

Long enough to scroll through a noisy build log without losing the start.

</details>

<details>
<summary><b><code>confirm-close-surface = false</code></b></summary>

Skip the "Are you sure?" dialog. If a command matters, I'll tmux it.

</details>

---

## 📁 Repo Layout

```
ghostty-config/
├── config       # ← Ghostty configuration
└── README.md
```

---

## 📄 License

<div align="center">

**[MIT](./LICENSE)** — use it, fork it, tweak it.

<sub>Made with ☕ by <a href="https://github.com/Misoto22">@Misoto22</a></sub>

</div>
