# symlinkit Wiki

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
![GitHub tag (latest by date)](https://img.shields.io/github/v/tag/ctrl-alt-adrian/symlinkit)
![Linux](https://img.shields.io/badge/OS-Linux-green?logo=linux)
![macOS](https://img.shields.io/badge/OS-macOS-lightgrey?logo=apple)
![WSL](https://img.shields.io/badge/OS-WSL-blue?logo=windows)

Welcome to the **symlinkit** wiki! This is your comprehensive guide to using, understanding, and contributing to symlinkit - a focused CRUD tool for managing symlinks.

## What is symlinkit?

**symlinkit 2.0** is a command-line tool designed to make working with symbolic links straightforward and reliable. It provides:

- **CRUD Operations** - Create, overwrite, merge, and delete symlinks with explicit operation flags
- **Safety First** - Dry-run mode and operation flag requirements prevent accidents
- **Inspection Tools** - List, find broken links, and interactively fix them
- **Cross-Platform** - Works seamlessly on Linux, macOS, and WSL

Originally designed for dotfiles management, symlinkit excels at any scenario requiring organized symbolic link management.

---

## Wiki Navigation

### Getting Started

- **[[Installation]]** - Installation methods and requirements
- **[[Quick Start]]** - Get up and running in 5 minutes
- **[[Usage Examples]]** - Common workflows and use cases

### Features & Functionality

- **[[Symlink Modes]]** - CRUD operations explained (create, overwrite, merge, delete)
- **[[Inspection Tools]]** - List, broken detection, and interactive repair

### Development & Contributing

- **[[Testing Framework]]** - Understanding and adding tests
- **[[Contributing]]** - Guidelines for contributing with mandatory test requirements
- **[[API Reference]]** - Flag reference and command documentation

---

## Key Features Highlighted

### Explicit CRUD Operations

```bash
# Create a symlink (fails if destination exists)
symlinkit -c ~/dotfiles/.zshrc ~/.zshrc

# Overwrite existing file with symlink
symlinkit -o ~/dotfiles/nvim ~/.config/nvim

# Merge directory contents recursively
symlinkit -m ~/dotfiles/scripts ~/bin

# Delete a symlink safely
symlinkit -d ~/.config/nvim

# Preview changes first
symlinkit --dry-run -m ~/dotfiles/scripts ~/bin
```

### Inspection Tools

```bash
# List all symlinks in a directory
symlinkit --list ~/

# Find broken symlinks
symlinkit --broken ~/

# Interactively fix broken symlinks
symlinkit --fix-broken ~/
```

---

## Requirements & Compatibility

### Required

- **Bash 3.2+** (macOS compatible)
- `realpath` (usually pre-installed; use `grealpath` on macOS via Homebrew coreutils)

### Supported Platforms

- ✅ **Linux** (all major distributions)
- ✅ **macOS** (with Homebrew coreutils for `grealpath`)
- ✅ **WSL** (Windows Subsystem for Linux)
- ❌ **Windows native** (not supported)

---

## Quick Examples

### Dotfiles Management

```bash
# Link config file
symlinkit -o ~/dotfiles/.zshrc ~/.zshrc

# Merge entire config directory
symlinkit -m ~/dotfiles/.config ~/.config

# Preview changes first
symlinkit --dry-run -m ~/dotfiles ~/.config
```

### System Administration

```bash
# Find all broken symlinks
symlinkit --broken /usr/local/bin

# Interactively fix broken links
symlinkit --fix-broken /usr/local/bin

# List all symlinks in a directory
symlinkit --list ~/bin
```

### Development Workflows

```bash
# Link project scripts
symlinkit -m ~/project/bin ~/bin

# Delete symlinks recursively in directory
symlinkit -dr ~/bin
```

---

## Learning Path

New to symlinkit? Follow this learning path:

1. **[[Installation]]** - Get symlinkit installed
2. **[[Quick Start]]** - Create your first symlinks
3. **[[Usage Examples]]** - Explore common scenarios
4. **[[Symlink Modes]]** - Understand CRUD operations
5. **[[Inspection Tools]]** - Learn to analyze existing symlinks
6. **[[Testing Framework]]** - Understand quality assurance (for contributors)

---

## Community & Support

- **Report Issues**: [GitHub Issues](https://github.com/ctrl-alt-adrian/symlinkit/issues)
- **Feature Requests**: [GitHub Issues](https://github.com/ctrl-alt-adrian/symlinkit/issues/new?labels=enhancement)
- **Questions**: [GitHub Discussions](https://github.com/ctrl-alt-adrian/symlinkit/discussions)
- **Contribute**: See [[Contributing]] (tests required!)

---

## License

symlinkit is released under the [MIT License](https://github.com/ctrl-alt-adrian/symlinkit/blob/main/LICENSE), making it free for personal and commercial use.

---

_This wiki is actively maintained. Last updated: October 2025 for symlinkit v2.0.3_
