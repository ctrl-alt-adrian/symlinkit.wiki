# Quick Start Guide

Get up and running with symlinkit in 5 minutes.

## Prerequisites

- symlinkit installed (see [[Installation]])
- Basic familiarity with symbolic links

## Your First Symlink

### Basic Overwrite Mode

Create a simple symlink by replacing a target with a link to your source:

```bash
# Create a symlink: ~/.vimrc → ~/dotfiles/.vimrc
symlinkit -o ~/dotfiles/.vimrc ~/.vimrc
```

**What happened?**
- If `~/.vimrc` existed, it was removed
- A new symlink was created pointing to `~/dotfiles/.vimrc`

### Basic Merge Mode

Link all contents of a directory into another:

```bash
# Link all scripts from ~/dotfiles/scripts into ~/bin
symlinkit -m ~/dotfiles/scripts ~/bin
```

**What happened?**
- Each file in `~/dotfiles/scripts` becomes a symlink in `~/bin/scripts/`
- Directory structure is preserved
- Existing files prompt for action (skip/overwrite/all)

---

## Safe Exploration with Dry Run

Always preview changes before applying them:

```bash
# Preview what would happen
symlinkit --dry-run -o ~/dotfiles/.zshrc ~/.zshrc

# Preview merge operation
symlinkit --dry-run -m ~/dotfiles/config ~/.config
```

Dry run shows:
- What would be linked
- What would be overwritten
- What would be skipped

---

## Common Use Cases

### 1. Dotfiles Management

Link your entire dotfiles directory:

```bash
# Preview first
symlinkit --dry-run -m ~/dotfiles/config ~/.config

# Apply if it looks good
symlinkit -m ~/dotfiles/config ~/.config
```

### 2. Single Config File

Link a specific configuration file:

```bash
symlinkit -o ~/dotfiles/.zshrc ~/.zshrc
symlinkit -o ~/dotfiles/.vimrc ~/.vimrc
```

### 3. Development Scripts

Link project scripts to your local bin:

```bash
symlinkit -m ~/project/bin ~/bin
```

---

## Finding and Fixing Issues

### List All Symlinks

See what symlinks exist:

```bash
# List symlinks in home directory
symlinkit --list ~

# List symlinks in a specific directory
symlinkit --list ~/.config
```

### Find Broken Symlinks

Identify broken links:

```bash
# Check home directory
symlinkit --broken ~

# Check specific directory
symlinkit --broken /usr/local/bin
```

### Fix Broken Symlinks

Interactively repair broken links:

```bash
symlinkit --fix-broken ~
```

For each broken link, you can:
- **[d]elete** - Remove the broken symlink
- **[u]pdate** - Point to a new target
- **[s]kip** - Leave unchanged

---

## Essential Flags

### Operation Flags (Required for Creation/Deletion)
- `-o` - Overwrite mode (replace target with symlink)
- `-m` - Merge mode (recursively link contents)
- `-d` - Delete mode (remove a symlink)

### Safety Flags
- `--dry-run` - Preview changes without applying
- `--tree` - Show tree view after linking

### Inspection Flags (No operation required)
- `--list [DIR]` - List all symlinks
- `--broken [DIR]` - Find broken symlinks
- `--fix-broken [DIR]` - Interactively fix broken links

---

## Quick Examples

```bash
# Create a single symlink
symlinkit -o ~/source/file ~/.file

# Preview merge before applying
symlinkit --dry-run -m ~/dotfiles ~/.config
symlinkit -m ~/dotfiles ~/.config

# List and inspect
symlinkit --list ~/.config
symlinkit --broken ~/.config

# Delete a symlink
symlinkit -d ~/.config/old-link

# View as tree
symlinkit --tree ~/.config
```

---

## What's Next?

Now that you know the basics:

1. **Learn about modes**: [[Symlink Modes]] - Deep dive into overwrite vs merge
2. **Master inspection**: [[Inspection Tools]] - Advanced symlink analysis
3. **See more examples**: [[Usage Examples]] - Real-world workflows
4. **Interactive features**: [[Interactive Selection]] - Using fzf integration

---

## Common Pitfalls

### Forgetting Operation Flag

```bash
# ERROR: This won't work
symlinkit ~/source ~/dest
# ❌ No operation specified

# CORRECT: Specify -o or -m
symlinkit -o ~/source ~/dest
```

### Wrong Mode Selection

**Use `-o` when:**
- Replacing a single file/directory
- You want `dest/filename` → `source/filename`

**Use `-m` when:**
- Linking directory contents
- You want `dest/contents/*` → `source/contents/*`

### Not Using Dry Run

Always preview significant changes:

```bash
# RISKY: Directly modifying system configs
symlinkit -m ~/configs /etc

# SAFER: Preview first
symlinkit --dry-run -m ~/configs /etc
# Review output, then apply if correct
```

---

## Getting Help

```bash
# Show all available flags
symlinkit --help

# Check version
symlinkit --version

# View manual page
man symlinkit
```

**Need more help?**
- [[Usage Examples]] - Comprehensive examples
- [[API Reference]] - Complete flag reference
- [GitHub Issues](https://github.com/ctrl-alt-adrian/symlinkit/issues) - Report bugs or ask questions

---

**You're ready!** Start creating symlinks with confidence.