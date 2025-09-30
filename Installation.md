# Installation Guide

This guide covers installing symlinkit on Linux, macOS, and WSL.

## Quick Install

### Automated Install Script (Recommended)

```bash
curl -fsSL https://raw.githubusercontent.com/ctrl-alt-adrian/symlinkit/main/install.sh | bash
```

### Manual Installation

Optionally, you can clone the repository and install manually.

**Local Installation:**

Install symlinkit to your local `~/bin` directory:

```bash
git clone https://github.com/ctrl-alt-adrian/symlinkit.git
cd symlinkit
chmod +x symlinkit
mkdir -p ~/bin
cp symlinkit ~/bin/
```

Add `~/bin` to your PATH if not already included:

```bash
# For bash
echo 'export PATH="$HOME/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc

# For zsh
echo 'export PATH="$HOME/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

**System-Wide Installation:**

Install for all users:

```bash
git clone https://github.com/ctrl-alt-adrian/symlinkit.git
cd symlinkit
chmod +x symlinkit
sudo cp symlinkit /usr/local/bin/
```

### Verify Installation

```bash
symlinkit --version
symlinkit --help
```

---

## Platform-Specific Setup

### Linux

Most Linux distributions include all required utilities by default.

**Optional enhancements:**
```bash
# Debian/Ubuntu
sudo apt install fzf tree jq

# Fedora/RHEL
sudo dnf install fzf tree jq

# Arch Linux
sudo pacman -S fzf tree jq
```

### macOS

macOS requires GNU utilities for full compatibility:

```bash
# Install Homebrew if not already installed
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install GNU utilities and optional tools
brew install coreutils findutils tree jq fzf
```

**Why?** macOS uses BSD utilities by default, which have different behavior. The script automatically detects and uses GNU versions (`grealpath`, `gfind`) when available.

### Windows Subsystem for Linux (WSL)

WSL environments work like Linux with automatic Windows path handling:

```bash
# Same as Linux installation
git clone https://github.com/ctrl-alt-adrian/symlinkit.git
cd symlinkit
chmod +x symlinkit
cp symlinkit ~/bin/

# Install optional tools (Ubuntu/Debian)
sudo apt install fzf tree jq
```

symlinkit automatically detects WSL and uses `wslpath` for Windows-style path conversion.

---

## Installing the Man Page

The man page provides comprehensive documentation:

```bash
cd symlinkit
sudo cp man/symlinkit.1 /usr/local/share/man/man1/
sudo mandb /usr/local/share/man  # Update man database
man symlinkit  # View the manual
```

---

## Dependencies

### Required
- **Bash** - Version 4.0+ (usually pre-installed)
- **realpath** - Path resolution (on macOS use `grealpath` via Homebrew)

### Optional (Enhanced Features)
- **fzf** - Interactive fuzzy selection (graceful fallback if missing)
- **tree** - Visual tree representations
- **jq** - Enhanced JSON formatting (built-in fallback available)

### Checking Dependencies

```bash
# Check if fzf is available
command -v fzf && echo "fzf: installed" || echo "fzf: not found"

# Check if tree is available
command -v tree && echo "tree: installed" || echo "tree: not found"

# Check if jq is available
command -v jq && echo "jq: installed" || echo "jq: not found"

# Check realpath (or grealpath on macOS)
command -v realpath && echo "realpath: installed" || echo "realpath: not found"
command -v grealpath && echo "grealpath: installed" || echo "grealpath: not found"
```

---

## Uninstalling

### Local Installation

```bash
rm ~/bin/symlinkit
```

### System-Wide Installation

```bash
sudo rm /usr/local/bin/symlinkit
sudo rm /usr/local/share/man/man1/symlinkit.1
sudo mandb /usr/local/share/man
```

---

## Updating

### Manual Update

```bash
cd symlinkit
git pull origin main
chmod +x symlinkit
cp symlinkit ~/bin/  # or sudo cp symlinkit /usr/local/bin/
```

### Update Man Page

```bash
sudo cp man/symlinkit.1 /usr/local/share/man/man1/
sudo mandb /usr/local/share/man
```

---

## Troubleshooting

### "command not found: symlinkit"

**Issue**: Shell can't find the symlinkit executable.

**Solution**:
```bash
# Check if ~/bin is in your PATH
echo $PATH | grep "$HOME/bin"

# If not, add it
echo 'export PATH="$HOME/bin:$PATH"' >> ~/.bashrc  # or ~/.zshrc
source ~/.bashrc  # or source ~/.zshrc
```

### macOS: "realpath: command not found"

**Issue**: macOS doesn't have `realpath` by default.

**Solution**:
```bash
brew install coreutils
# This installs grealpath, which symlinkit auto-detects
```

### Permission Denied

**Issue**: Script isn't executable.

**Solution**:
```bash
chmod +x ~/bin/symlinkit
```

### fzf Not Working

**Issue**: fzf commands fail.

**Solution**: Either install fzf or use `--no-fzf` flag:
```bash
# Install fzf
# Linux: sudo apt install fzf (or equivalent)
# macOS: brew install fzf

# Or disable fzf
symlinkit --no-fzf --list
```

---

## Next Steps

- [[Quick Start]] - Get started with symlinkit in 5 minutes
- [[Usage Examples]] - See common workflows and use cases
- [[Interactive Selection]] - Learn about fzf integration

---

**Need help?** [Report an issue](https://github.com/ctrl-alt-adrian/symlinkit/issues) or check the [[Home]] page.