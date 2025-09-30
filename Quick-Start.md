# Quick Start Guide

Get up and running with symlinkit in 5 minutes.

## Prerequisites

- symlinkit installed (see [[Installation]])
- Basic familiarity with symbolic links

## Your First Symlink

### Basic Create Mode

Create a new symlink safely without overwriting existing files:

```bash
# Create a symlink: ~/.vimrc → ~/dotfiles/.vimrc
symlinkit -c ~/dotfiles/.vimrc ~/.vimrc
```

**What happened?**
- If `~/.vimrc` already exists, the operation fails with a helpful error
- If the path is free, a new symlink is created pointing to `~/dotfiles/.vimrc`
- This is the safest way to create your first symlinks

### Basic Overwrite Mode

Replace an existing target with a symlink to your source:

```bash
# Replace existing file with symlink: ~/.vimrc → ~/dotfiles/.vimrc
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

### Basic Delete Mode

Remove a symlink safely:

```bash
# Delete an existing symlink
symlinkit -d ~/.vimrc
```

**What happened?**
- The symlink `~/.vimrc` is removed
- The original file (`~/dotfiles/.vimrc`) remains untouched
- Only works on symlinks (fails if target is a regular file)

---

## Flag Chaining Shortcuts

symlinkit supports convenient flag chaining for recursive operations.

### Create Recursive (`-cr`)

Equivalent to merge mode - links directory contents recursively:

```bash
# These are identical
symlinkit -m ~/dotfiles/config ~/.config
symlinkit -cr ~/dotfiles/config ~/.config
```

**What happened?**
- Each file in `~/dotfiles/config` becomes a symlink in `~/.config/config/`
- More intuitive syntax for recursive creation

### Overwrite Recursive (`-or`)

Recursively overwrite with interactive prompts:

```bash
# Replace existing files with symlinks, prompt on conflicts
symlinkit -or ~/dotfiles/scripts ~/bin
```

**What happened?**
- Creates symlinks recursively like merge mode
- For conflicts, prompts: `[s]kip / [o]verwrite / [a]ll overwrite / [c]ancel`
- Press `[a]` to overwrite all remaining conflicts without more prompts

### Delete Recursive (`-dr`)

Interactively delete all symlinks in a directory:

```bash
# Delete multiple symlinks with prompts
symlinkit -dr ~/.config
```

**What happened?**
- Finds all symlinks in the directory
- For each symlink, prompts: `[d]elete / [a]ll delete / [s]kip / [q]uit`
- Press `[a]` to delete all remaining symlinks without more prompts
- Source files are never deleted, only symlinks

### Using the `[a]ll` Option

All interactive modes support `[a]ll` for bulk actions:

```bash
# Recursive delete example
symlinkit -dr ~/test-links

# First prompt
/home/user/test-links/link1 → /home/user/source/file1
[d]elete / [a]ll delete / [s]kip / [q]uit > a

# Remaining symlinks deleted automatically
❌ Deleted (all): /home/user/test-links/link1
❌ Deleted (all): /home/user/test-links/link2
❌ Deleted (all): /home/user/test-links/link3
📊 Summary: 3 deleted, 0 skipped
```

**Tip**: Always preview with `--dry-run` before using `[a]ll` options!

---

## Safe Exploration with Dry Run

Always preview changes before applying them:

```bash
# Preview create operation
symlinkit --dry-run -c ~/dotfiles/.zshrc ~/.zshrc

# Preview overwrite operation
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
# First time setup (safe)
symlinkit -c ~/dotfiles/.zshrc ~/.zshrc
symlinkit -c ~/dotfiles/.vimrc ~/.vimrc

# Replace existing files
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
- `-c` - Create mode (safely create new symlink)
- `-o` - Overwrite mode (replace target with symlink)
- `-m` - Merge mode (recursively link contents)
- `-d` - Delete mode (remove a symlink)
- `-r` - Recursive flag (combine with other operations)

### Flag Chaining Shortcuts
- `-cr` / `-rc` - Create recursive (same as `-m`)
- `-or` / `-ro` - Overwrite recursive with prompts
- `-dr` / `-rd` - Delete recursive (interactive)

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
# Create a new symlink safely
symlinkit -c ~/source/file ~/.file

# Replace with a symlink
symlinkit -o ~/source/file ~/.file

# Preview merge before applying
symlinkit --dry-run -m ~/dotfiles ~/.config
symlinkit -m ~/dotfiles ~/.config

# Flag chaining shortcuts
symlinkit -cr ~/dotfiles/config ~/.config    # Create recursive
symlinkit -or ~/dotfiles/scripts ~/bin       # Overwrite recursive
symlinkit -dr ~/.config                      # Delete recursive

# Preview recursive operations
symlinkit --dry-run -dr ~/test-links

# List and inspect
symlinkit --list ~/.config
symlinkit --broken ~/.config

# Delete a single symlink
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

# CORRECT: Specify -c, -o, or -m
symlinkit -c ~/source ~/dest  # Safe first-time creation
symlinkit -o ~/source ~/dest  # Replace existing target
```

### Wrong Mode Selection

**Use `-c` when:**
- Creating symlinks for the first time
- You want to ensure nothing gets overwritten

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