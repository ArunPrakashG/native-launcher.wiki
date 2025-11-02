# Quick Start

Get up and running with Native Launcher in minutes.

## Installation

### Prerequisites

**Runtime dependencies:**

- `wl-clipboard` - For clipboard support (advanced calculator, copy to clipboard)

```bash
# Ubuntu/Debian
sudo apt install wl-clipboard

# Arch Linux
sudo pacman -S wl-clipboard

# Fedora
sudo dnf install wl-clipboard
```

**Build dependencies:**

- Rust 1.75+ (install via [rustup](https://rustup.rs/))
- GTK4 development libraries
- gtk4-layer-shell

See [Installation](Installation) for complete setup guide.

### Building from Source

```bash
# Clone repository
git clone https://github.com/ArunPrakashG/native-launcher.git
cd native-launcher

# Build release version
cargo build --release

# Install to system
sudo install -Dm755 target/release/native-launcher /usr/local/bin/
```

## First Run

### 1. Configure Compositor Hotkey

Native Launcher needs a global hotkey to appear. Configure in your compositor:

**Sway** (`~/.config/sway/config`):

```
bindsym $mod+Space exec native-launcher
```

**Hyprland** (`~/.config/hypr/hyprland.conf`):

```
bind = SUPER, Space, exec, native-launcher
```

**Other compositors**: See [Compositor Integration](Compositor-Integration)

### 2. Launch Native Launcher

Press your configured hotkey (e.g., `Super+Space`)

**What happens on first run:**

1. Configuration directory created: `~/.config/native-launcher/`
2. Default config written: `~/.config/native-launcher/config.toml`
3. Desktop entries scanned from:
   - `/usr/share/applications/`
   - `~/.local/share/applications/`
4. Icon cache built
5. Entry cache saved to `~/.cache/native-launcher/`

**Startup time**: 45-60ms (cold start), 30-40ms (warm start)

## Basic Usage

### Searching Applications

1. **Press hotkey** - Native Launcher appears
2. **Start typing** - Results appear instantly
3. **Navigate** - Use `↑`/`↓` arrow keys or `Ctrl+J`/`Ctrl+K`
4. **Launch** - Press `Enter`

**Example**:

```
Type: fire
Results: Firefox, Firewall Configuration, ...
Press Enter: Firefox launches
```

### Smart Search Features

**Substring matching**:

```
Type: code
Matches: VS Code, VSCodium, Code Editor, ...
```

**Smart triggering** - File search only runs when needed:

```
Type: firefox   → App matches, file search skipped ⚡
Type: config    → No strong app match, file search runs 📁
Type: @files    → Explicit file search, always runs 🔍
```

**Debouncing** - No lag during rapid typing:

```
Type: f-i-r-e-f-o-x (rapid)
Search runs: Once, 150ms after last keystroke
```

### Using Plugins

Plugins add functionality beyond app launching. Use `@` prefixes to target specific plugins:

#### Applications Plugin

```
@app firefox     → Search applications only
```

**Triggers**: `@app `, default (no prefix)

#### Calculator Plugin

**Basic math**:

```
2 + 2            → 4
sqrt(144)        → 12
sin(pi/2)        → 1
```

**Time calculations**:

```
1 hour ago       → Past time (local, UTC, unix timestamp)
in 5 days        → Future time calculation
350 days ago     → Historical date
```

**Unit conversions**:

```
100 miles to km  → 160.934 kilometers
5 km to miles    → 3.107 miles
32 f to celsius  → 0 degrees Celsius
```

**Currency exchange**:

```
100 USD to EUR   → ~92 EUR (live rates)
50 GBP to JPY    → ~9,500 JPY
```

**Timezone info**:

```
now in UTC       → Current time in UTC, EST, PST, etc.
```

**Press `Enter`** to copy result to clipboard with notification!

**Triggers**: `@cal `, `@convert `, `@time `, `@currency `

#### File Search Plugin

**Recent files**:

```
@files config    → Search recent files matching "config"
```

**System-wide search** (uses native Linux tools):

```
config           → If no strong app match, searches system files
@files test      → Explicit file search
```

**Backend priority**:

1. `plocate` - 20-50ms (fastest)
2. `mlocate` - 30-80ms
3. `locate` - 30-80ms
4. `fd` - 100-300ms
5. `find` - 500ms+ (slowest, always available)

**Triggers**: `@files `

#### Browser History Plugin

**Search across 6 browsers** (Chrome, Brave, Firefox, Edge, Vivaldi, Opera):

```
github           → Finds "GitHub" pages from your history (4+ chars)
@tabs react      → Search browser tabs/history explicitly
@history docs    → Search full history with bookmarks
```

**Features**:

- Persistent SQLite index (<5ms queries)
- Favicons displayed in results
- Bookmarks included in search
- Hourly background refresh (daemon mode)

**Triggers**: Type 4+ characters (global), `@tabs `, `@history `

#### Clipboard History Plugin

**Requires**: `cliphist` and `wl-copy` installed

```
@clip            → List recent clipboard items
@clip password   → Search clipboard for "password"
```

Press `Enter` to copy item back to clipboard.

**Setup**:

```bash
# Install dependencies
sudo pacman -S cliphist wl-clipboard  # Arch
sudo apt install cliphist wl-clipboard  # Ubuntu
```

**Triggers**: `@clip `

#### Emoji Picker Plugin

```
@emoji smile     → 😀 😊 😁
@emoji heart     → ❤️ 💙 💚
@emoji fire      → 🔥
```

Press `Enter` to copy emoji to clipboard!

**Triggers**: `@emoji `

#### Web Search Plugin

```
rust programming  (press Ctrl+Enter)  → Search Google
@web rust docs                        → Explicit web search
```

**Triggers**: `Ctrl+Enter`, `@web `

#### SSH Plugin

```
@ssh myserver    → List SSH connections matching "myserver"
```

**Triggers**: `@ssh `

#### Shell Command Plugin

```
$ ls -la         → Execute shell command
@shell pwd       → Alternative syntax
```

**Triggers**: `$ `, `@shell `

#### Workspace Detection Plugin

**Find code editor workspaces**:

```
@code myproject  → Search VS Code workspaces
@zed project     → Search Zed workspaces
```

**Triggers**: `@code `, `@zed `, `@editor `

## Keyboard Shortcuts

### Navigation

| Key                     | Action                       |
| ----------------------- | ---------------------------- |
| `↑` / `↓`               | Navigate results             |
| `Ctrl+J` / `Ctrl+K`     | Navigate results (Vim-style) |
| `Home` / `End`          | First / Last result          |
| `Page Up` / `Page Down` | Scroll results               |

### Actions

| Key          | Action                               |
| ------------ | ------------------------------------ |
| `Enter`      | Launch selected app / Execute action |
| `Ctrl+Enter` | Web search for current query         |
| `Ctrl+P`     | Pin/Unpin selected app               |
| `Esc`        | Close launcher                       |
| `Ctrl+C`     | Close launcher                       |

### Input

| Key         | Action                            |
| ----------- | --------------------------------- |
| `Ctrl+A`    | Select all text                   |
| `Ctrl+U`    | Clear input                       |
| `Backspace` | Delete character / Clear on empty |

**Full reference**: [Keyboard Shortcuts](Keyboard-Shortcuts)

### Pins/Favorites

- Press `Ctrl+P` on an application to toggle a pin.
- Pinned apps are surfaced first when the query is empty (default view).
- Pinned apps display a coral star overlay on their icon.
- Pins are saved to `~/.local/share/native-launcher/pins.json`.

## Configuration

### Default Configuration Location

```
~/.config/native-launcher/config.toml
```

### Basic Settings

```toml
[ui]
max_results = 10               # Maximum results to display
window_width = 800             # Window width in pixels
window_height = 600            # Window height in pixels

[search]
debounce_ms = 150              # Debounce delay (prevent lag)
min_score = 100                # Minimum score to display result

[plugins]
enabled = [                    # Enabled plugins
  "Applications",
  "Calculator",
  "Files",
  "WebSearch",
  "SSH",
  "Shell"
]
warn_threshold_ms = 100        # Warn if plugin search takes longer
```

**Full guide**: [Configuration](Configuration)

### File Index Configuration

```toml
[plugins.files]
cache_ttl_seconds = 120        # Cache results for 2 minutes
max_results = 50               # Max file search results
backend = "auto"               # auto, plocate, mlocate, locate, fd, find
```

## Directory Structure

### Configuration

```
~/.config/native-launcher/
├── config.toml              # Main configuration
├── plugins/                 # Script plugins directory
│   ├── weather/
│   ├── emoji/
│   └── my-plugin/
└── custom.css               # Custom theme (optional)
```

### Cache

```
~/.cache/native-launcher/
├── entries.cache            # Parsed desktop entries
└── icons.cache              # Resolved icon paths
```

### Data

```
~/.local/share/native-launcher/
└── usage.bin                # Application usage statistics
```

## Resetting Configuration

### Reset to Defaults

```bash
# Remove configuration
rm -rf ~/.config/native-launcher/

# Remove cache
rm -rf ~/.cache/native-launcher/

# Keep usage statistics (optional)
# rm -rf ~/.local/share/native-launcher/
```

Next launch will regenerate defaults.

### Reset Only Cache

```bash
# Force rebuild of desktop entry cache
rm ~/.cache/native-launcher/entries.cache

# Force rebuild of icon cache
rm ~/.cache/native-launcher/icons.cache
```

## Troubleshooting

### Launcher Doesn't Appear

**Check compositor configuration**:

```bash
# Test if binary works
/usr/local/bin/native-launcher

# Check compositor hotkey config
# Sway: ~/.config/sway/config
# Hyprland: ~/.config/hypr/hyprland.conf
```

### Slow Performance

**Enable debug logging**:

```bash
RUST_LOG=debug native-launcher
```

**Check for plugin warnings**:

```
WARN: Plugin 'Files' search took 125ms (threshold: 100ms)
```

**Solutions**:

- Update system file index: `sudo updatedb`
- Install faster backend: `sudo apt install plocate`
- Increase warn threshold in config.toml

### File Search Not Working

**Check available backends**:

```bash
# Check which tools are installed
which plocate mlocate locate fd find

# Update file index
sudo updatedb

# Test search manually
plocate test
fd test
```

**Force specific backend** in `config.toml`:

```toml
[plugins.files]
backend = "fd"  # Use fd instead of locate
```

### Applications Not Found

**Rebuild cache**:

```bash
rm ~/.cache/native-launcher/entries.cache
native-launcher  # Will rebuild on next launch
```

**Check desktop file locations**:

```bash
ls /usr/share/applications/
ls ~/.local/share/applications/
```

## Next Steps

### Learn More

- **[Keyboard Shortcuts](Keyboard-Shortcuts)** - Master all shortcuts
- **[Plugin System](Plugin-System)** - Explore built-in plugins
- **[Configuration](Configuration)** - Deep customization
- **[UI Design](UI-Design)** - Understand the design system

### Create Custom Plugins

- **[Script Plugin Development](../docs/PLUGIN_DEVELOPMENT.md)** - Create plugins in any language
- **[Plugin Development](Plugin-Development)** - Advanced Rust plugins
- **[Dynamic Plugins](Dynamic-Plugins)** - Runtime-loaded binary plugins

### Contribute

- **[Contributing](Contributing)** - Help improve Native Launcher
- **[Architecture](Architecture)** - Understand the internals
- **[GitHub Discussions](https://github.com/ArunPrakashG/native-launcher/discussions)** - Join the community

## Updating & Maintenance

Native Launcher includes built-in commands for updating and maintaining itself.

### Self-Update

Update Native Launcher from within the launcher itself:

1. **Open launcher** - Press your hotkey (`Super+Space`)
2. **Type** - `@launcher update` or just `@launcher`
3. **Select** - "Update native-launcher"
4. **Press Enter** - Terminal opens with installation script
5. **Follow prompts** - Interactive update process

**Available Commands:**

| Command               | Action                    |
| --------------------- | ------------------------- |
| `@launcher update`    | Update to latest version  |
| `@launcher restore`   | Restore from backup       |
| `@launcher uninstall` | Uninstall Native Launcher |
| `@updater` (alias)    | Same as @launcher         |

**What happens during update:**

- ✅ Current installation is backed up
- ✅ Latest version downloaded
- ✅ Binary updated in `~/.local/bin/`
- ✅ Config preserved (not overwritten)
- ✅ Themes preserved
- ✅ Cache rebuilt if needed

**Manual update:**

If you prefer manual updates, you can also run:

```bash
cd /path/to/native-launcher
git pull
./install.sh --upgrade
```

### Backup & Restore

Native Launcher automatically creates backups before updates.

**Restore from backup:**

```bash
@launcher restore → Enter → Select backup → Restore
```

**Manual restore:**

```bash
./restore.sh
```

Backups are stored in: `~/.local/share/native-launcher/backups/`

Each backup includes:

- Binary
- Configuration files
- Custom themes
- Plugin data
- Cache

## Tips & Tricks

### Speed Tips

1. **Use plugin prefixes** - Skip irrelevant plugins: `@app firefox`
2. **Learn shortcuts** - `Ctrl+J`/`Ctrl+K` are faster than arrow keys
3. **Update file index regularly** - `sudo updatedb` (cron job recommended)
4. **Install plocate** - 10x faster than mlocate/locate

### Workflow Tips

1. **Calculator clipboard** - Type math, press Enter to copy result
2. **Web search fallback** - Type anything, `Ctrl+Enter` to search web
3. **Recent files** - `@files` shows recent files first
4. **Desktop actions** - Some apps (Firefox, Chrome) show inline actions

### Customization Tips

1. **Custom CSS** - Create `~/.config/native-launcher/custom.css`
2. **Adjust max results** - Set `max_results` in config.toml
3. **Plugin priority** - Reorder `enabled` list in config.toml
4. **Debounce tuning** - Increase `debounce_ms` for slower systems

## Getting Help

- **[Troubleshooting](Troubleshooting)** - Common issues and fixes
- **[FAQ](FAQ)** - Frequently asked questions
- **[GitHub Issues](https://github.com/ArunPrakashG/native-launcher/issues)** - Report bugs
- **[GitHub Discussions](https://github.com/ArunPrakashG/native-launcher/discussions)** - Ask questions

---

**Ready to go!** Press your hotkey and start launching. 🚀
