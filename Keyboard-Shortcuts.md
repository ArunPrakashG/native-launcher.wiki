# Keyboard Shortcuts Reference

Complete keyboard shortcut reference for Native Launcher.

## Table of Contents

- [Global Shortcuts](#global-shortcuts)
- [Navigation](#navigation)
- [Search & Launch](#search--launch)
- [Plugin Shortcuts](#plugin-shortcuts)
- [Custom Shortcuts](#custom-shortcuts)

## Global Shortcuts

These are configured in your Wayland compositor, not in Native Launcher itself.

| Shortcut      | Action        | Configuration                                                      |
| ------------- | ------------- | ------------------------------------------------------------------ |
| `Super+Space` | Open launcher | Recommended (see [Compositor Integration](Compositor-Integration)) |
| `Alt+Space`   | Open launcher | Alternative option                                                 |
| `Ctrl+Space`  | Open launcher | Alternative option                                                 |

**Note**: You can configure any key combination in your compositor.

## Navigation

Keyboard shortcuts while Native Launcher is open:

| Shortcut     | Action                             |
| ------------ | ---------------------------------- |
| `↑` / `↓`    | Navigate through results           |
| `Enter`      | Launch selected application/action |
| `Escape`     | Close launcher                     |
| `Ctrl+Enter` | Search the web with current query  |

## Search & Launch

### Basic Search

| Action              | How To                             |
| ------------------- | ---------------------------------- |
| Search applications | Just start typing                  |
| Clear query         | `Ctrl+U` or `Ctrl+A` + `Backspace` |
| Select all text     | `Ctrl+A`                           |

### Launch Modes

| Shortcut     | Action                                    |
| ------------ | ----------------------------------------- |
| `Enter`      | Launch selected item                      |
| `Ctrl+Enter` | **Web search** - Opens browser with query |

Example workflow:

```
1. Type: "rust wayland"
2. Press Ctrl+Enter
3. Browser opens Google search for "rust wayland"
```

## Plugin Shortcuts

Different plugins respond to specific keyboard combinations.

### Web Search Plugin

| Shortcut     | Action              | Example                                    |
| ------------ | ------------------- | ------------------------------------------ |
| `Ctrl+Enter` | Search with Google  | Any query → Google search                  |
| Prefix query | Use specific engine | `google rust`, `ddg privacy`, `wiki linux` |

**Supported search engines**:

- `google <query>` - Google Search
- `ddg <query>` - DuckDuckGo
- `wiki <query>` - Wikipedia
- `github <query>` - GitHub
- `youtube <query>` - YouTube

**Examples**:

```
google rust wayland      → Ctrl+Enter → Google search
ddg privacy tools        → Ctrl+Enter → DuckDuckGo search
wiki operating system    → Ctrl+Enter → Wikipedia search
firefox                  → Ctrl+Enter → Google search for "firefox"
```

### Calculator Plugin

| Shortcut        | Action      | Example                    |
| --------------- | ----------- | -------------------------- |
| Type expression | Calculate   | `2+2`, `sqrt(16)`, `5*9`   |
| `Enter`         | Copy result | Result copied to clipboard |

### Shell Plugin

| Prefix   | Action          | Example         |
| -------- | --------------- | --------------- |
| `@shell` | Execute command | `@shell ls -la` |
| `$`      | Execute command | `$ pwd`         |

### SSH Plugin

| Prefix      | Action              | Example                       |
| ----------- | ------------------- | ----------------------------- |
| `@ssh`      | Connect to host     | `@ssh server.com`             |
| `Enter`     | Connect in terminal | Opens SSH session             |
| `Alt+Enter` | New terminal window | Opens in new alacritty window |

### File Browser Plugin

| Prefix  | Action       | Example                |
| ------- | ------------ | ---------------------- |
| `@file` | Search files | `@file document.pdf`   |
| `/`     | Browse path  | `/home/user/Downloads` |
| `~`     | Browse home  | `~/Documents`          |

### Workspace Plugin

| Prefix       | Action            | Example               |
| ------------ | ----------------- | --------------------- |
| `@ws`        | Search workspaces | `@ws myproject`       |
| `@workspace` | Search workspaces | `@workspace launcher` |

## Custom Shortcuts

You can create custom shortcuts in your plugins. See [Plugin Development](Plugin-Development#keyboard-event-handling) for details.

### Example: Custom Calculator Shortcut

```rust
// Plugin can handle "=" key to evaluate expression
if event.key == Key::equal && !event.has_ctrl() {
    return KeyboardAction::Execute { /* copy result */ };
}
```

### Example: Custom Alt+Enter Behavior

```rust
// Plugin can handle Alt+Enter for alternative action
if event.key == Key::Return && event.has_alt() {
    return KeyboardAction::OpenUrl(custom_url);
}
```

## Modifier Keys Reference

| Modifier | Linux Name                | Common Key      |
| -------- | ------------------------- | --------------- |
| Ctrl     | `Control_L` / `Control_R` | Ctrl            |
| Shift    | `Shift_L` / `Shift_R`     | Shift           |
| Alt      | `Alt_L` / `Alt_R`         | Alt             |
| Super    | `Super_L` / `Super_R`     | Windows/Cmd key |

## Advanced Usage

### Chaining Commands

Some plugins support command chaining:

```
@shell cd ~/projects && ls     # Change directory and list
$ git status && git log -1     # Multiple git commands
```

### Search Modifiers

| Pattern    | Behavior                                 |
| ---------- | ---------------------------------------- |
| `^keyword` | Starts with (some plugins)               |
| `keyword$` | Ends with (some plugins)                 |
| `@prefix`  | Command prefix (targets specific plugin) |

### Fuzzy Search

Native Launcher uses intelligent fuzzy matching:

```
fir     → Matches "Firefox"
vsc     → Matches "VS Code"
gim     → Matches "GIMP"
```

No need for exact matches!

## Tips & Tricks

### Speed Up Searches

1. **Use prefixes** - `@ws` only searches workspaces, faster than global search
2. **Learn abbreviations** - Common apps have short triggers: `ff` → Firefox
3. **Use Ctrl+Enter** - Quick web search without waiting for results

### Keyboard-Only Workflow

```
1. Super+Space          → Open launcher
2. Type query           → Search
3. ↓↓ (if needed)       → Navigate to result
4. Enter                → Launch
```

No mouse needed!

### Web Search Workflow

```
1. Super+Space          → Open launcher
2. Type "rust tutorial" → See results
3. Ctrl+Enter           → Search web immediately
```

Skip waiting for app results!

### Multi-Step Launch

```
1. Super+Space          → Open launcher
2. Type "code"          → Find VS Code
3. ↓↓                   → Navigate to workspace
4. Enter                → Open workspace
```

## Customization

### Changing Global Hotkey

Edit your compositor config:

**Sway** (`~/.config/sway/config`):

```
# Change from Super+Space to Alt+D
bindsym $mod+d exec native-launcher
```

**Hyprland** (`~/.config/hypr/hyprland.conf`):

```
# Change to Ctrl+Alt+Space
bind = CTRL ALT, SPACE, exec, native-launcher
```

See [Compositor Integration](Compositor-Integration) for more examples.

### Plugin-Specific Shortcuts

Configure in `~/.config/native-launcher/config.toml`:

```toml
[plugins.web_search]
default_engine = "ddg"  # Use DuckDuckGo by default

[plugins.ssh]
default_terminal = "kitty"  # Use kitty for Alt+Enter
```

See [Configuration](Configuration) for all options.

## Keyboard Event System

Native Launcher uses a **plugin-driven keyboard event system**:

1. Key press is captured
2. Event is created with context (key, modifiers, query, selection state)
3. Event is dispatched to plugins **in priority order**
4. First plugin to handle the event wins

This means:

- ✅ Plugins own their shortcuts
- ✅ No conflicts (priority-based)
- ✅ Easy to add new shortcuts
- ✅ Context-aware (plugins see current state)

See [Architecture](Architecture#keyboard-event-system) for technical details.

## Next Steps

- [Quick Start](Quick-Start) - Learn basic usage
- [Configuration](Configuration) - Customize behavior
- [Plugin Development](Plugin-Development) - Create custom shortcuts
- [Compositor Integration](Compositor-Integration) - Set up global hotkey
