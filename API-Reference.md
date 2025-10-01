# API Reference

Complete reference for all symlinkit flags, options, and commands.

---

## Synopsis

```bash
symlinkit [FLAGS] [SOURCE] [DESTINATION]
```

---

## Operation Flags

**Required** for creation and deletion operations.

### `-c` (Create Mode)

Create a new symlink safely (fails if destination path exists).

**Syntax:**
```bash
symlinkit -c SOURCE DESTINATION
```

**Behavior:**
- Checks if destination path already exists
- Fails with helpful error if destination exists
- Creates symlink only if destination path is free
- Suggests `-o` or `-m` for existing destinations

**Example:**
```bash
symlinkit -c ~/dotfiles/.vimrc ~/.vimrc
# Result: ~/.vimrc → ~/dotfiles/.vimrc
```

**Error case:**
```bash
symlinkit -c ~/dotfiles/.vimrc ~/.vimrc
# If ~/.vimrc exists:
# ❌ Target already exists: /home/user/.vimrc
#    Use -o to overwrite or -m to merge into existing target
```

**See:** [[Symlink Modes#Create Mode]]

---

### `-o` (Overwrite Mode)

Replace existing file or directory at destination path with a symlink.

**Syntax:**
```bash
symlinkit -o SOURCE DESTINATION
```

**Behavior:**
- Removes existing file/directory at destination path
- Creates symlink: `DESTINATION/basename(SOURCE) → SOURCE`
- Single symlink result

**Example:**
```bash
symlinkit -o ~/dotfiles/.vimrc ~/.vimrc
# Result: ~/.vimrc → ~/dotfiles/.vimrc
```

**See:** [[Symlink Modes#Overwrite Mode]]

---

### `-m` (Merge Mode)

Recursively symlink directory contents.

**Syntax:**
```bash
symlinkit -m SOURCE DESTINATION
```

**Behavior:**
- Creates destination directory if needed
- Symlinks each file individually
- Preserves directory structure
- Prompts on conflicts

**Example:**
```bash
symlinkit -m ~/dotfiles/scripts ~/bin
# Result: ~/bin/scripts/* → ~/dotfiles/scripts/*
```

**See:** [[Symlink Modes#Merge Mode]]

---

### `-d` (Delete Mode)

Remove a symlink safely.

**Syntax:**
```bash
symlinkit -d SYMLINK_PATH
```

**Behavior:**
- Validates SYMLINK_PATH is a symlink
- Shows what the symlink points to
- Removes symlink only (not what it points to)
- Errors if not a symlink

**Example:**
```bash
symlinkit -d ~/.vimrc
# Output: ❌ Deleted: /home/user/.vimrc → /home/user/dotfiles/.vimrc
```

**See:** [[Symlink Modes#Delete Mode]]

---

### `-r` / `--recursive` (Recursive Flag)

Combine with operation flags for recursive operations.

**Syntax:**
```bash
symlinkit -r [OPERATION] SOURCE DESTINATION
symlinkit -[c|o|d]r SOURCE DESTINATION  # Flag chaining
```

**Can combine with:**
- `-c` → Create recursive (equivalent to `-m` merge mode)
- `-o` → Overwrite recursive with interactive prompts
- `-d` → Delete recursive (interactively delete all symlinks in directory)

**Example:**
```bash
# Traditional merge mode
symlinkit -m ~/dotfiles/config ~/.config

# Equivalent using recursive flag
symlinkit -c -r ~/dotfiles/config ~/.config
symlinkit -cr ~/dotfiles/config ~/.config  # Flag chaining

# Overwrite recursive
symlinkit -or ~/dotfiles/scripts ~/bin

# Delete recursive
symlinkit -dr ~/.config
```

**See:** [[Symlink Modes#Recursive Operations]]

---

## Flag Chaining Shortcuts

Combine operation flags with recursive mode using intuitive shortcuts.

### `-cr` / `-rc` (Create Recursive)

Equivalent to merge mode (`-m`).

**Syntax:**
```bash
symlinkit -cr SOURCE DESTINATION
symlinkit -rc SOURCE DESTINATION  # Both orders work
```

**Behavior:**
- Links directory contents recursively
- Prompts on conflicts: `[s]kip / [o]verwrite / [a]ll overwrite / [c]ancel`
- Identical to `symlinkit -m SOURCE DESTINATION`

**Example:**
```bash
symlinkit -cr ~/dotfiles/config ~/.config
```

---

### `-or` / `-ro` (Overwrite Recursive)

Recursively create symlinks with interactive conflict handling.

**Syntax:**
```bash
symlinkit -or SOURCE DESTINATION
symlinkit -ro SOURCE DESTINATION  # Both orders work
```

**Behavior:**
- Creates symlinks recursively
- For each conflict, prompts: `[s]kip / [o]verwrite / [a]ll overwrite / [c]ancel`
- Press `[a]` to overwrite all remaining conflicts

**Example:**
```bash
symlinkit -or ~/dotfiles/scripts ~/bin
```

---

### `-dr` / `-rd` (Delete Recursive)

Interactively delete all symlinks in a directory.

**Syntax:**
```bash
symlinkit -dr DIRECTORY
symlinkit -rd DIRECTORY  # Both orders work
```

**Behavior:**
- Finds all symlinks in directory
- For each symlink, prompts: `[d]elete / [a]ll delete / [s]kip / [q]uit`
- Press `[a]` to delete all remaining symlinks
- Only removes symlinks, never what they point to
- Shows summary: deleted/skipped counts

**Example:**
```bash
symlinkit -dr ~/.config

# Output:
# Found 3 symlink(s) in /home/user/.config
# /home/user/.config/nvim → /home/user/dotfiles/nvim
# [d]elete / [a]ll delete / [s]kip / [q]uit >
```

**With dry-run:**
```bash
symlinkit --dry-run -dr ~/test-links
# Shows "Would delete (all)" without removing links
```

**See:** [[Symlink Modes#Recursive Operations]]

---

## Preview Flags

### `--dry-run`

Preview operations without applying changes.

**Syntax:**
```bash
symlinkit --dry-run [OPERATION] SOURCE DESTINATION
```

**Behavior:**
- Shows what would happen
- Conflicts default to "skip"
- No filesystem changes
- Displays summary

**Example:**
```bash
symlinkit --dry-run -m ~/dotfiles ~/.config
# Shows: Would link X, Would skip Y, Would overwrite Z
```

**Compatible with:** All operations

---

### `--dry-run-overwrite`

Preview with conflicts defaulting to overwrite.

**Syntax:**
```bash
symlinkit --dry-run-overwrite -m SOURCE DESTINATION
```

**Behavior:**
- Same as `--dry-run`
- Conflicts default to "overwrite" instead of "skip"

**Example:**
```bash
symlinkit --dry-run-overwrite -m ~/dotfiles ~/.config
```

**Compatible with:** Merge mode

---

## Inspection Flags

**No operation flag required.**

### `--list [DIR]`

List all symlinks in directory.

**Syntax:**
```bash
symlinkit --list [DIRECTORY]
```

**Parameters:**
- `DIRECTORY` (optional) - Directory to scan. If omitted, uses interactive selection.

**Output:**
```
📊 Found 3 symlinks in /home/user/.config
/home/user/.config/nvim → /home/user/dotfiles/nvim
/home/user/.config/tmux → /home/user/dotfiles/tmux
```

**Example:**
```bash
symlinkit --list ~/.config
symlinkit --list  # Interactive
```

**See:** [[Inspection Tools#List Mode]]

---

### `--list-verbose [DIR]`

List symlinks with detailed information (ls -l style).

**Syntax:**
```bash
symlinkit --list-verbose [DIRECTORY]
```

**Output:**
```
lrwxrwxrwx 1 user user 29 Dec 10 10:30 /home/user/.config/nvim → ...
```

**Example:**
```bash
symlinkit --list-verbose ~/.config
```

---

### `--broken [DIR]`

Find broken symlinks (pointing to non-existent paths).

**Syntax:**
```bash
symlinkit --broken [DIRECTORY]
```

**Output:**
```
📊 Found 2 broken symlinks in /home/user/.config
/home/user/.config/old → /home/user/removed/file
```

**Example:**
```bash
symlinkit --broken ~
symlinkit --broken /usr/local/bin
```

**See:** [[Inspection Tools#Broken Symlinks]]

---

### `--fix-broken [DIR]`

Interactively repair broken symlinks.

**Syntax:**
```bash
symlinkit --fix-broken [DIRECTORY]
```

**Interactive prompts:**
- `[d]elete` - Remove broken symlink
- `[u]pdate` - Point to new path
- `[s]kip` - Leave unchanged

**Example:**
```bash
symlinkit --fix-broken ~/.config
```

**See:** [[Inspection Tools#Fix Broken Links]]

---

### `--count-only [DIR]`

Show only symlink count.

**Syntax:**
```bash
symlinkit --count-only [DIRECTORY]
```

**Output:**
```
🔢 5 symlinks in /home/user/.config
```

**Example:**
```bash
symlinkit --count-only ~/.config
```

**See:** [[Inspection Tools#Count Only]]

---

### `--tree [DIR]`

Minimal tree view (symlinks only).

**Syntax:**
```bash
symlinkit --tree [DIRECTORY]
```

**Requires:** `tree` utility

**Example:**
```bash
symlinkit --tree ~/.config
```

**See:** [[Inspection Tools#Tree View]]

---

### `--tree-verbose [DIR]`

Tree view with permissions and details.

**Syntax:**
```bash
symlinkit --tree-verbose [DIRECTORY]
```

**Example:**
```bash
symlinkit --tree-verbose ~/.config
```

---

## Modifier Flags

### `--depth N`

Limit search/tree depth.

**Syntax:**
```bash
symlinkit --depth N [COMMAND]
```

**Parameters:**
- `N` - Integer depth level (default: 3)

**Affects:**
- `--tree` / `--tree-verbose`
- `--fix-broken`
- All inspection commands

**Example:**
```bash
symlinkit --depth 5 --list ~/.config
symlinkit --depth 2 --tree /usr/local
```

**See:** [[Advanced Features#Depth Control]]

---

### `--sort MODE`

Sort results by path or target.

**Syntax:**
```bash
symlinkit --sort [path|target] [COMMAND]
```

**Parameters:**
- `path` - Sort by symlink path (default)
- `target` - Sort by symlink target

**Example:**
```bash
symlinkit --sort path --list ~/.config
symlinkit --sort target --list ~/.config
```

**See:** [[Advanced Features#Sorting Output]]

---

### `--json`

Output in JSON format.

**Syntax:**
```bash
symlinkit --json [COMMAND]
```

**Compatible with:**
- `--list`
- `--broken`
- `--count-only`

**Output format:**
```json
[
  {"path": "/home/user/.config/nvim", "target": "/home/user/dotfiles/nvim"}
]
```

**Example:**
```bash
symlinkit --json --list ~/.config
symlinkit --json --broken ~
```

**Note:** Works with or without `jq` installed.

**See:** [[Inspection Tools#JSON Output]]

---

## Interactive Control Flags

### `--fzf`

Force fzf usage (error if not installed).

**Syntax:**
```bash
symlinkit --fzf [COMMAND]
```

**Behavior:**
- Requires fzf to be installed
- Errors if fzf not found
- Use in scripts requiring consistent UX

**Example:**
```bash
symlinkit --fzf --list
```

**See:** [[Interactive Selection#Force fzf Usage]]

---

### `--no-fzf`

Disable fzf, use manual prompts only.

**Syntax:**
```bash
symlinkit --no-fzf [COMMAND]
```

**Behavior:**
- Forces text input prompts
- Works even if fzf installed
- Use for automation or minimal environments

**Example:**
```bash
symlinkit --no-fzf --list
```

**See:** [[Interactive Selection#Force Manual Prompts]]

---

### `--doctor`

Check dependencies and show diagnostic report.

**Syntax:**
```bash
symlinkit --doctor
```

**Behavior:**
- Shows version and OS information
- Checks for required utilities (realpath, find)
- Checks for optional utilities (jq, fzf, tree)
- Reports what functionality is guaranteed vs. best-effort
- Provides installation instructions for missing dependencies

**Output:**
```
🩺 symlinkit doctor report
Version: 1.8.4
OS: Linux+WSL

Core utilities:
  ✅ realpath found — path resolution working
  ✅ find found — file discovery working

Optional utilities:
  ✅ jq found — JSON output is guaranteed valid
  ✅ fzf found — interactive selection enabled
  ⚠️  tree not found — falling back to flat symlink list

Summary:
  ⚠️  1 optional dependencies missing — core functionality works, some features degraded
```

**Use Cases:**
- Verify installation
- Debug issues
- Check which features are available
- Get installation instructions for missing tools

**Example:**
```bash
symlinkit --doctor
```

---

## Utility Flags

### `-h` / `--help`

Show help message.

**Syntax:**
```bash
symlinkit --help
symlinkit -h
```

**Output:** Complete flag reference and usage examples.

---

### `-v` / `--version`

Show version and platform information.

**Syntax:**
```bash
symlinkit --version
symlinkit -v
```

**Output:**
```
symlinkit 1.8.3 (Linux+WSL)
```

---

## Flag Combinations

Powerful combinations for advanced workflows.

### Preview + Tree

```bash
symlinkit --dry-run -m ~/dotfiles ~/.config --tree
```

### JSON + Sorting

```bash
symlinkit --json --sort target --list ~/.config
```

### Depth + Count

```bash
symlinkit --depth 2 --count-only /usr
```

### All Inspection Features

```bash
symlinkit --json --sort path --depth 5 --list ~/.config > report.json
```

---

## Arguments

### SOURCE

Source file or directory to symlink from.

**Type:** File path (absolute or relative)

**Usage:**
- Required for `-c`, `-o` and `-m` modes
- Not used in `-d` mode

**Examples:**
```bash
~/dotfiles/.vimrc
/etc/configs
./relative/path
```

---

### DESTINATION

Destination directory for symlink creation.

**Type:** Directory path (absolute or relative)

**Usage:**
- Required for `-c`, `-o` and `-m` modes
- Not used in `-d` mode

**Examples:**
```bash
~/.config
/opt/app
.
```

---

### DIRECTORY

Directory to inspect (for inspection commands).

**Type:** Directory path (absolute or relative)

**Usage:**
- Optional for all inspection commands
- If omitted, uses interactive selection

**Examples:**
```bash
symlinkit --list ~/.config
symlinkit --broken /usr/local/bin
symlinkit --tree  # Interactive
```

---

## Exit Codes

| Code | Meaning |
|------|---------|
| `0` | Success |
| `1` | Error (invalid arguments, operation failed, user cancelled) |

**Example usage:**
```bash
if symlinkit -o ~/dotfiles/.vimrc ~/.vimrc; then
  echo "Success"
else
  echo "Failed"
fi
```

---

## Environment Variables

### FZF_DEFAULT_OPTS

Customize fzf behavior globally.

**Example:**
```bash
export FZF_DEFAULT_OPTS="--height 40% --reverse --border"
```

Affects symlinkit's fzf usage.

---

## Platform-Specific Behavior

### Linux

Standard behavior, all features available.

### macOS

- Requires GNU utilities: `grealpath`, `gfind`
- Automatically detected and used
- Install via: `brew install coreutils findutils`

### WSL (Windows Subsystem for Linux)

- Automatic WSL detection
- Windows path conversion via `wslpath`
- Works with `/mnt/c/` paths

---

## Flag Categories

### Required for Operations
- `-c` (create)
- `-o` (overwrite)
- `-m` (merge)
- `-d` (delete)
- `-r` / `--recursive` (recursive modifier)

### Flag Chaining Shortcuts
- `-cr` / `-rc` (create recursive)
- `-or` / `-ro` (overwrite recursive)
- `-dr` / `-rd` (delete recursive)

### Preview/Safety
- `--dry-run`
- `--dry-run-overwrite`

### Inspection
- `--list` / `--list-verbose`
- `--broken`
- `--fix-broken`
- `--count-only`
- `--tree` / `--tree-verbose`

### Modifiers
- `--depth N`
- `--sort [path|target]`
- `--json`

### Interactive Control
- `--fzf`
- `--no-fzf`

### Utility
- `--doctor`
- `-h` / `--help`
- `-v` / `--version`

---

## Common Flag Patterns

### Safe Preview
```bash
symlinkit --dry-run -c SOURCE DEST
symlinkit --dry-run -o SOURCE DEST
symlinkit --dry-run -m SOURCE DEST
symlinkit --dry-run -dr DIR  # Preview recursive delete
```

### Flag Chaining
```bash
symlinkit -cr SOURCE DEST    # Create recursive
symlinkit -or SOURCE DEST    # Overwrite recursive
symlinkit -dr DIR            # Delete recursive
```

### Visual Feedback
```bash
symlinkit -o SOURCE DEST --tree
symlinkit -cr SOURCE DEST --tree  # With flag chaining
```

### Automated Reporting
```bash
symlinkit --json --list DIR > report.json
symlinkit --json --broken DIR > broken.json
```

### Quick Statistics
```bash
symlinkit --count-only DIR
```

### Deep Analysis
```bash
symlinkit --depth 10 --sort target --list DIR
```

---

## Error Messages

### "No operation specified"

**Cause:** No operation flag provided

**Solution:** Add `-c`, `-o`, `-m`, or `-d`

```bash
# Wrong
symlinkit source dest

# Correct (create safely)
symlinkit -c source dest

# Correct (overwrite existing)
symlinkit -o source dest
```

---

### "fzf not found"

**Cause:** Used `--fzf` flag but fzf not installed

**Solutions:**
1. Install fzf
2. Remove `--fzf` flag
3. Use `--no-fzf`

---

### "is not a symlink"

**Cause:** Tried to delete non-symlink with `-d`

**Solution:** Verify path is a symlink

```bash
ls -la PATH  # Check if it's a symlink
```

---

## Quick Reference Table

| Flag | Args | Description | Requires Operation |
|------|------|-------------|--------------------|
| `-c` | src dest | Create mode (safe) | - |
| `-o` | src dest | Overwrite mode | - |
| `-m` | src dest | Merge mode | - |
| `-d` | symlink | Delete mode | - |
| `-r` / `--recursive` | - | Recursive flag (combine with -c, -o, -d) | - |
| `-cr` / `-rc` | src dest | Create recursive (same as -m) | - |
| `-or` / `-ro` | src dest | Overwrite recursive with prompts | - |
| `-dr` / `-rd` | dir | Delete recursive (interactive) | - |
| `--dry-run` | - | Preview changes | No |
| `--list` | [dir] | List symlinks | No |
| `--broken` | [dir] | Find broken links | No |
| `--fix-broken` | [dir] | Repair broken | No |
| `--tree` | [dir] | Tree view | No |
| `--count-only` | [dir] | Count symlinks | No |
| `--depth` | N | Set depth limit | No |
| `--sort` | mode | Sort output | No |
| `--json` | - | JSON output | No |
| `--fzf` | - | Force fzf | No |
| `--no-fzf` | - | Disable fzf | No |
| `--doctor` | - | Check dependencies | No |

---

## Next Steps

- [[Quick Start]] - Get started with practical examples
- [[Usage Examples]] - See API in action
- [[Advanced Features]] - Master complex workflows

---

## Getting Help

```bash
# Built-in help
symlinkit --help

# Manual page
man symlinkit

# Online documentation
https://github.com/ctrl-alt-adrian/symlinkit/wiki
```

**Report issues:** [GitHub Issues](https://github.com/ctrl-alt-adrian/symlinkit/issues)