# Inspection Tools

symlinkit provides comprehensive tools for analyzing, visualizing, and maintaining symbolic links.

---

## List Mode (`--list`)

Display all symlinks in a directory.

### Basic Usage

```bash
# List symlinks in home directory
symlinkit --list ~

# List symlinks in specific directory
symlinkit --list ~/.config

# Interactive (uses fzf or manual prompt)
symlinkit --list
```

### Output Format

```
📊 Found 3 symlinks in /home/user/.config
/home/user/.config/nvim → /home/user/dotfiles/nvim
/home/user/.config/tmux → /home/user/dotfiles/tmux
/home/user/.config/zsh → /home/user/dotfiles/zsh
```

### Features

- **Color-coded** - Cyan paths, magenta targets
- **Count display** - Shows total number found
- **Path resolution** - Shows absolute paths
- **Sorted output** - Alphabetical by default

---

## Broken Symlinks (`--broken`)

Find symlinks pointing to non-existent targets.

### Basic Usage

```bash
# Check home directory
symlinkit --broken ~

# Check specific directory
symlinkit --broken /usr/local/bin

# Interactive selection
symlinkit --broken
```

### Output Format

```
📊 Found 2 broken symlinks in /home/user/.config
/home/user/.config/old-plugin → /home/user/plugins/removed
/home/user/.config/deprecated → /home/user/.old/config
```

### No Broken Links

```
✅ You're good, no broken symlinks found in /home/user
```

### Why Broken Links Occur

- Target file/directory deleted
- Target moved to different location
- Incorrect symlink creation
- External drive unmounted

---

## Fix Broken Links (`--fix-broken`)

Interactively repair broken symlinks.

### Basic Usage

```bash
# Fix broken links in home
symlinkit --fix-broken ~

# Fix in specific directory
symlinkit --fix-broken ~/.config

# Interactive selection
symlinkit --fix-broken
```

### Interactive Workflow

For each broken link, you're prompted:

```
/home/user/.config/old-plugin → /home/user/plugins/removed
[d]elete / [a]ll delete / [u]pdate / [s]kip >
```

#### Options

**[d]elete** - Remove the broken symlink
```
❌ Deleted: /home/user/.config/old-plugin
```

**[a]ll delete** - Delete this and all remaining broken symlinks
```
❌ Deleted (all): /home/user/.config/old-plugin
❌ Deleted (all): /home/user/.config/another-broken-link
```

**[u]pdate** - Point to new target
```
Enter new target path (blank for interactive selection):
/home/user/plugins/new-location
✅ Updated: /home/user/.config/old-plugin → /home/user/plugins/new-location
```

**[s]kip** - Leave unchanged
```
⏭️ Skipped: /home/user/.config/old-plugin
```

### Summary Report

After processing all broken links:

```
📊 Summary: 2 deleted, 1 updated, 1 skipped
```

### With Dry Run

Preview fixes without applying:

```bash
symlinkit --dry-run --fix-broken ~
```

---

## Count Only (`--count-only`)

Quick symlink count without listing.

### Basic Usage

```bash
# Count in home directory
symlinkit --count-only ~

# Count in specific directory
symlinkit --count-only /usr/local/bin
```

### Output Format

```
🔢 5 symlinks in /home/user/.config
```

### Use Cases

- Quick statistics
- Scripting and monitoring
- Before/after comparisons

### Example Script

```bash
#!/bin/bash
before=$(symlinkit --count-only ~ | grep -oE '[0-9]+')
# ... perform operations ...
after=$(symlinkit --count-only ~ | grep -oE '[0-9]+')
echo "Added $((after - before)) symlinks"
```

---

## Tree View (`--tree`)

Visualize symlinks in tree structure.

### Basic Usage

```bash
# Minimal tree view
symlinkit --tree ~/.config

# Verbose with permissions
symlinkit --tree-verbose ~/.config
```

### Minimal Tree (`--tree`)

Shows directory structure with symlink arrows:

```
📂 Tree view of /home/user/.config, depth=3):
/home/user/.config/
├── nvim → /home/user/dotfiles/nvim/
├── tmux → /home/user/dotfiles/tmux/
└── zsh → /home/user/dotfiles/zsh/
```

### Verbose Tree (`--tree-verbose`)

Includes permissions and detailed info:

```
📂 Tree view of /home/user/.config (verbose, depth=3):
/home/user/.config/
├── [drwxr-xr-x]  nvim → /home/user/dotfiles/nvim/
├── [drwxr-xr-x]  tmux → /home/user/dotfiles/tmux/
└── [drwxr-xr-x]  zsh → /home/user/dotfiles/zsh/
```

### Tree Requirements

- **tree utility** - Install with package manager
- **Fallback** - Uses flat list if tree not available

### Depth Control

```bash
# Shallow tree (faster)
symlinkit --tree --depth 2 ~/.config

# Deep tree
symlinkit --tree --depth 5 ~/.config
```

---

## JSON Output (`--json`)

Machine-readable output for scripting.

### Basic Usage

Works with any inspection command:

```bash
# List as JSON
symlinkit --json --list ~/.config

# Broken links as JSON
symlinkit --json --broken ~

# Count as JSON
symlinkit --json --count-only /usr/local/bin
```

### JSON Formats

#### List/Broken Output

```json
[
  {
    "path": "/home/user/.config/nvim",
    "target": "/home/user/dotfiles/nvim"
  },
  {
    "path": "/home/user/.config/tmux",
    "target": "/home/user/dotfiles/tmux"
  }
]
```

#### Count Output

```json
{
  "directory": "/home/user/.config",
  "count": 5
}
```

### jq Integration

Process JSON with jq:

```bash
# Extract just paths
symlinkit --json --list ~ | jq -r '.[].path'

# Filter by target
symlinkit --json --list ~ | jq '.[] | select(.target | contains("dotfiles"))'

# Count by target directory
symlinkit --json --list ~ | jq 'group_by(.target | split("/")[0:3] | join("/")) | map({dir: .[0].target | split("/")[0:3] | join("/"), count: length})'
```

### Without jq

symlinkit provides fallback JSON formatting:

```bash
# Works even without jq installed
symlinkit --json --list ~/.config
```

---

## Verbose List (`--list-verbose`)

Detailed file information like `ls -l`.

### Basic Usage

```bash
symlinkit --list-verbose ~/.config
```

### Output Format

```
📊 Found 3 symlinks in /home/user/.config
lrwxrwxrwx 1 user user 29 Dec 10 10:30 /home/user/.config/nvim → /home/user/dotfiles/nvim
lrwxrwxrwx 1 user user 29 Dec 10 10:31 /home/user/.config/tmux → /home/user/dotfiles/tmux
```

Shows:
- Permissions
- Owner/group
- Size
- Modification date
- Path and target

---

## Combining Inspection Tools

### Chain Commands

```bash
# Find broken, then fix
symlinkit --broken ~ && symlinkit --fix-broken ~

# Count before and after
symlinkit --count-only ~ > before.txt
symlinkit -m ~/dotfiles ~/.config
symlinkit --count-only ~ > after.txt
```

### Inspection Workflow

```bash
# 1. Count total symlinks
symlinkit --count-only ~

# 2. List all to review
symlinkit --list ~

# 3. Check for broken
symlinkit --broken ~

# 4. Fix any issues
symlinkit --fix-broken ~

# 5. Visualize structure
symlinkit --tree ~/.config
```

---

## Practical Examples

### System Audit

```bash
#!/bin/bash
echo "=== Symlink Audit ==="
echo "Home directory:"
symlinkit --count-only ~

echo -e "\n/usr/local/bin:"
symlinkit --count-only /usr/local/bin

echo -e "\nBroken links:"
symlinkit --broken ~
```

### Weekly Health Check

```bash
#!/bin/bash
# Cron job: Check weekly for broken links
BROKEN=$(symlinkit --json --broken ~ | jq '. | length')
if [ "$BROKEN" -gt 0 ]; then
  echo "⚠️ Found $BROKEN broken symlinks"
  symlinkit --broken ~ | mail -s "Broken Symlinks Report" admin@example.com
fi
```

### Migration Report

```bash
#!/bin/bash
# Before migration
echo "Before:" > migration-report.txt
symlinkit --json --list /old/path >> migration-report.txt

# ... perform migration ...

# After migration
echo -e "\nAfter:" >> migration-report.txt
symlinkit --json --list /new/path >> migration-report.txt
```

### Directory Comparison

```bash
# Compare symlinks between two directories
diff <(symlinkit --list ~/.config | sort) \
     <(symlinkit --list ~/.config.backup | sort)
```

---

## Sorting Results

Sort output by path or target:

```bash
# Sort by path (default)
symlinkit --sort path --list ~/.config

# Sort by target location
symlinkit --sort target --list ~/.config
```

### When to Sort

- **By path**: Logical directory order
- **By target**: Group by source location

---

## Performance Considerations

### Depth Limits

For large directories, limit depth:

```bash
# Faster: shallow scan
symlinkit --depth 2 --list /

# Slower: deep scan
symlinkit --depth 10 --list /
```

### Target Specific Directories

```bash
# Fast: specific directory
symlinkit --list ~/.config

# Slow: entire filesystem
symlinkit --list /
```

### Permission Warnings

symlinkit warns about inaccessible directories:

```
⚠️ Warning: Some directories could not be scanned due to permissions. Results may be incomplete.
```

---

## Troubleshooting

### "No symlinks found"

**Cause**: Directory has no symlinks or wrong directory

**Solution**: Check directory path

```bash
# Verify directory exists
ls -la ~/.config

# Try parent directory
symlinkit --list ~
```

### Slow Performance

**Cause**: Deep recursion in large directories

**Solution**: Limit depth

```bash
symlinkit --depth 2 --list /usr
```

### JSON Parse Errors

**Cause**: Piping JSON to incompatible tool

**Solution**: Use jq or check JSON validity

```bash
# Validate JSON
symlinkit --json --list ~ | jq .

# Check for errors
symlinkit --json --list ~ 2>&1 | grep -i error
```

### Tree Not Available

**Cause**: tree utility not installed

**Solution**: Install tree or use flat list

```bash
# Install tree
# Ubuntu/Debian: sudo apt install tree
# macOS: brew install tree

# Or use list instead
symlinkit --list ~/.config
```

---

## Next Steps

- [[Usage Examples]] - See inspection tools in action
- [[Advanced Features]] - Combine with sorting, depth, JSON
- [[API Reference]] - Complete flag reference

---

**Pro Tip**: Run `symlinkit --broken ~` regularly to catch issues early. Add it to your weekly maintenance routine.