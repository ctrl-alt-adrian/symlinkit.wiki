# Installation Guide

This guide covers installing symlinkit 2.0 on Linux, macOS, and WSL.

---

## Quick Install

### Automated Install Script (Recommended)

```bash
curl -fsSL https://raw.githubusercontent.com/ctrl-alt-adrian/symlinkit/main/install.sh | bash
```

This script:
- Downloads the latest version
- Installs to `/usr/local/bin/`
- Sets execute permissions
- Verifies the installation

---

## Manual Installation

### Linux / WSL

```bash
# Download symlinkit
curl -o symlinkit https://raw.githubusercontent.com/ctrl-alt-adrian/symlinkit/main/symlinkit

# Make executable
chmod +x symlinkit

# Move to system PATH
sudo mv symlinkit /usr/local/bin/
```

### macOS

macOS requires GNU coreutils for `grealpath`:

```bash
# Install coreutils (provides grealpath)
brew install coreutils

# Download symlinkit
curl -o symlinkit https://raw.githubusercontent.com/ctrl-alt-adrian/symlinkit/main/symlinkit

# Make executable
chmod +x symlinkit

# Move to system PATH
sudo mv symlinkit /usr/local/bin/
```

---

## Verify Installation

```bash
symlinkit --version
```

Expected output:
```
symlinkit 2.0.0 (Linux)
symlinkit 2.0.0 (Darwin)
symlinkit 2.0.0 (Linux+WSL)
```

---

## Requirements

### Required

**All Platforms:**
- Bash 3.2 or higher (already included on Linux/macOS/WSL)
- `realpath` utility (pre-installed on most Linux distributions)

**macOS Only:**
- GNU `coreutils` via Homebrew (provides `grealpath`)
  ```bash
  brew install coreutils
  ```

### No Optional Dependencies

symlinkit 2.0 has **zero optional dependencies**. Everything works out-of-the-box after installing the required tools above.

---

## Platform-Specific Notes

### Linux

Most Linux distributions include all required tools by default. Just download and run.

```bash
# Verify realpath is available
which realpath
# Output: /usr/bin/realpath
```

### macOS

macOS uses BSD utilities by default, so you need GNU coreutils:

```bash
# Install coreutils
brew install coreutils

# Verify grealpath is available
which grealpath
# Output: /opt/homebrew/bin/grealpath (Apple Silicon)
# Output: /usr/local/bin/grealpath (Intel)
```

### WSL (Windows Subsystem for Linux)

WSL behaves like Linux and includes all required tools:

```bash
# WSL detection is automatic
symlinkit --version
# Output: symlinkit 2.0.0 (Linux+WSL)
```

---

## Alternative Installation Locations

### User-Local Installation (No sudo)

```bash
# Install to ~/bin
mkdir -p ~/bin
curl -o ~/bin/symlinkit https://raw.githubusercontent.com/ctrl-alt-adrian/symlinkit/main/symlinkit
chmod +x ~/bin/symlinkit

# Add to PATH (if not already)
echo 'export PATH="$HOME/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

### System-Wide Installation

```bash
# Install to /usr/local/bin (recommended)
sudo curl -o /usr/local/bin/symlinkit https://raw.githubusercontent.com/ctrl-alt-adrian/symlinkit/main/symlinkit
sudo chmod +x /usr/local/bin/symlinkit
```

---

## Updating symlinkit

To update to the latest version:

```bash
# Using install script (easiest)
curl -fsSL https://raw.githubusercontent.com/ctrl-alt-adrian/symlinkit/main/install.sh | bash

# Or manually
sudo curl -o /usr/local/bin/symlinkit https://raw.githubusercontent.com/ctrl-alt-adrian/symlinkit/main/symlinkit
sudo chmod +x /usr/local/bin/symlinkit
```

---

## Uninstallation

```bash
# Remove symlinkit
sudo rm /usr/local/bin/symlinkit

# macOS: Optional - remove coreutils if not needed
brew uninstall coreutils
```

---

## Troubleshooting

### "realpath: command not found" (Linux)

Install `coreutils`:

```bash
# Debian/Ubuntu
sudo apt install coreutils

# RHEL/CentOS/Fedora
sudo yum install coreutils

# Arch
sudo pacman -S coreutils
```

### "grealpath: command not found" (macOS)

Install GNU coreutils:

```bash
brew install coreutils
```

### Permission Denied

Ensure symlinkit is executable:

```bash
chmod +x /usr/local/bin/symlinkit
```

---

## Next Steps

- **[[Quick Start]]** - Create your first symlinks
- **[[Usage Examples]]** - Common use cases
- **[[Symlink Modes]]** - Understand CRUD operations
