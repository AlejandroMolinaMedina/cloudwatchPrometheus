# Development and Architecture Guidelines - Qtile Arch Linux

This file is the reference guide and development guideline for the modular Qtile configuration on Arch Linux. It defines the project structure, architecture decisions, style guidelines, and how to interact with the different configuration files.

---

## 📖 Project Overview

This repository contains a highly customized, modularized, and modern **Qtile** configuration on **Arch Linux**. It includes:
- **Smart and interactive status bar**: Features a dynamic rotating system (`BarRotator`) that optimizes display space by showing brightness, volume, clock, and battery information.
- **Automatic desktop assignment**: Dynamic application mapping using their window class (`WM_CLASS`).
- **Composition and Aesthetics**: Picom compositor configuration with transparency, rounded borders, and shadows.
- **Touch Gestures**: Integration with `libinput-gestures`.
- **Automated package installation**: Registry of official dependencies (`pkglist.txt`) and AUR dependencies (`aurlist.txt`).

---

## 📂 Project Structure

The code is modularized to ensure `config.py` stays clean and easy to maintain:

```
/home/al3xmm14/Documents/projects/cloudwatchPrometheus/
├── config.py                 # Qtile entry point and keyboard shortcut definition
├── modules/
│   ├── __init__.py
│   └── functions.py          # Auxiliary widget logic and BarRotator class
├── styles/
│   ├── __init__.py
│   └── barStyle.py           # Status bar styles (margins, borders, opacity, colors)
├── utils/
│   ├── __init__.py
│   └── groups.py             # Virtual desktop definitions (groups) and app rules
├── .scripts/
│   └── scrapingApps.sh       # Bash script to map .desktop file names and WM_CLASS
├── alacritty/
│   └── alacritty.toml        # Alacritty terminal configuration
├── picom/
│   └── picom.conf            # Picom compositor configuration
├── gestures/
│   └── libinput-gestures.conf# Touchpad gesture configuration
└── packageInstall/
    ├── pkglist.txt           # Official packages to install via pacman
    └── aurlist.txt           # AUR repository packages (yay/paru)
```

---

## 📐 Architecture and Extensibility Decisions

### 1. Keyboard Shortcut Control (`config.py`)
- `mod = "mod1"` (`Alt` key) and `windows = "mod4"` (`Super/Windows` key) are defined.
- Key definitions must be grouped in the `keys` list.
- When creating new key combinations, always add the `desc` parameter with a concise English description to document the command.

### 2. Dynamic Bar Rotator (`BarRotator`)
The logic to optimize bar space is in `modules/functions.py` using the `BarRotator` class.
- It is responsible for displaying a Pango-formatted enriched string (`<span foreground='...'>`) that rotates cyclically between different system metrics.
- Currently supported metrics are: Brightness, Volume, Clock, and Battery.
- If you wish to extend or modify metrics, edit the `metrics` array within the `get_display_text(self, qtile_widget)` method.

### 3. Groups and Dynamic Mapping (`utils/groups.py`)
Application mapping to virtual desktops is done using the `Match` class and the `APPS_CONFIG` dictionary:
- If an application is required to always open on a specific desktop (e.g., group "4" for Gemini, group "5" for Spotify), add its key and identifier in `APPS_CONFIG`.
- **Automated Application Scanning**: The `.scripts/scrapingApps.sh` script is provided to facilitate this process:
  ```bash
  # Execution to extract locally installed applications
  ./.scripts/scrapingApps.sh /usr/share/applications
  ```

---

## ✍️ Style and Code Conventions

To maintain codebase harmony, these two language guidelines are strictly defined:

### 1. Comments in English
All comments embedded in source code files, docstrings, function explanations, and supplementary documentation must be written in **English**.
```python
# YES: Clear explanation of the function in English
def init_custom_widgets():
    # Initializes and returns the list of bar widgets
    pass
```

### 2. Code in English
All programming identifiers, including class names, functions, variables, constants, parameters, code file names, and branches must be written in **English** cleanly and idiomatically.
```python
# YES: Variables and functions in English
class SystemStatusMonitor:
    def __init__(self):
        self.battery_level = 100
        
    def get_battery_status(self):
        # Returns the current battery percentage
        return self.battery_level
```

*Note: Never mix languages in variable names (avoid "spanglish", e.g., `list_of_widgets` or `getBattery`). The standard must be strictly code in English and comments in English.*

---

## 🛠️ System Installation and Maintenance

### 1. Package Installation (Arch Linux)
If you are setting up this environment on a new machine, you can quickly install dependencies using the lists provided in `packageInstall/`:

```bash
# Install official packages with pacman
sudo pacman -S --needed - < packageInstall/pkglist.txt

# Install AUR packages using yay
yay -S --needed - < packageInstall/aurlist.txt
```

### 2. Auxiliary Component Configuration
- **Touchpad Gestures**: `libinput-gestures` reads the configuration in `gestures/libinput-gestures.conf`. Ensure you copy or symlink it to `~/.config/libinput-gestures.conf`.
- **Picom**: Symlink `picom/picom.conf` to `~/.config/picom/picom.conf` to apply window transparency and shadows in Qtile.
- **Alacritty**: Symlink `alacritty/alacritty.toml` to `~/.config/alacritty/alacritty.toml`.

---

## 🚀 Git Workflow

To ensure the stability of the `master` branch, the following strict protocol is established:

1. **DIRECT COMMIT PROHIBITED**: It is strictly forbidden to commit directly to the `master` branch.

2. **Branch Verification**:
   - BEFORE making any modifications, the developer MUST create a new work branch: `git checkout -b feature/change-name`.
   - If you are already on a work branch, before committing and pushing changes, you must ensure that the branch is synchronized by performing a `git pull origin master`.

3. **Actions**:
   - **On work branch**: Make commits, keep synchronized (`git pull origin master`), and create a Pull Request to `master`.

---

### How to verify changes before applying or restarting Qtile:

1. **Syntax Testing (Compilation)**:
   Always validate that your configuration has no Python syntax errors by executing:
   ```bash
   python3 -m py_compile config.py
   ```

2. **Using the Qtile Logger**:
   Do not use `print()` for debugging; instead, use the official Qtile logger to capture output in `~/.local/share/qtile/qtile.log`:
   ```python
   from libqtile.log_utils import logger

   # Useful warning log for debugging
   logger.warning("This is a debug message in English")
   ```

3. **Safe Reload**:
   Once you compile the file without errors, reload Qtile using the `Alt + Ctrl + R` shortcut (which internally executes `lazy.reload_config()`) to see your changes instantly and safely.
