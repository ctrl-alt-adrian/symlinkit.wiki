# Advanced Features

Unlock the full power of symlinkit with these advanced features and techniques.

---

## Depth Control

Limit how deep symlinkit searches directories.

### Basic Usage

```bash
# Set custom depth
symlinkit --depth 5 --list ~/.config

# Shallow scan (faster)
symlinkit --depth 2 --broken /

# Deep scan (thorough)
symlinkit --depth 10 --tree ~/projects
```

### Default Depth

- **Default**: 3 levels
- **Minimum**: 1 level
- **Recommended**: 3-5 for most use cases

### What Uses Depth

- `--tree` / `--tree-verbose` - Tree display depth
- `--fix-broken` - Interactive picker search depth
- `--list` - Directory traversal depth
- `--broken` - Broken link search depth

### Performance Impact

```bash
# Fast: depth=1 (immediate children only)
time symlinkit --depth 1 --list /usr/local

# Medium: depth=3 (default)
time symlinkit --depth 3 --list /usr/local

# Slow: depth=10 (very deep)
time symlinkit --depth 10 --list /usr/local
```

### When to Adjust Depth

**Use shallow depth (1-2) when:**
- Large directories (/, /usr)
- Quick checks
- Performance matters

**Use medium depth (3-5) when:**
- Normal operations
- Balanced thoroughness
- Home directory scans

**Use deep depth (6-10) when:**
- Comprehensive audits
- Finding all symlinks
- Small directory trees

---

## Sorting Output

Control output order by path or target.

### Sort by Path

```bash
symlinkit --sort path --list ~/.config
```

Output:
```
/home/user/.config/app1 → /home/user/dotfiles/app1
/home/user/.config/app2 → /home/user/dotfiles/app2
/home/user/.config/app3 → /home/user/dotfiles/app3
```

### Sort by Target

```bash
symlinkit --sort target --list ~/.config
```

Output:
```
/home/user/.config/app1 → /home/user/dotfiles/app1
/home/user/.config/app3 → /home/user/dotfiles/app3
/home/user/.config/app2 → /home/user/other/app2
```

### Use Cases

**Sort by path:**
- Logical directory order
- Finding specific locations
- Directory-based analysis

**Sort by target:**
- Grouping by source repository
- Identifying dotfile origins
- Migration planning

---

## Dry Run Modes

Preview operations without making changes.

### Standard Dry Run

Conflicts default to "skip":

```bash
symlinkit --dry-run -m ~/dotfiles ~/.config
```

Output:
```
✅ Would link: /home/user/.config/file1
⏭️ Would skip: /home/user/.config/exists.conf (conflict)
✅ Would link: /home/user/.config/file2

(Dry run: no changes applied)
📊 Summary: 2 would link, 0 would overwrite, 1 would skip
```

### Dry Run with Overwrite

Conflicts default to "overwrite":

```bash
symlinkit --dry-run-overwrite -m ~/dotfiles ~/.config
```

Output:
```
✅ Would link: /home/user/.config/file1
🔄 Would overwrite: /home/user/.config/exists.conf
✅ Would link: /home/user/.config/file2

(Dry run: no changes applied)
📊 Summary: 2 would link, 1 would overwrite, 0 would skip
```

### With Delete Mode

```bash
symlinkit --dry-run -d ~/.config/old-link
```

Output:
```
❌ Would delete: /home/user/.config/old-link → /home/user/old/target
```

### Best Practices

1. **Always dry-run first** for significant changes
2. **Review output carefully** before applying
3. **Use --dry-run-overwrite** to simulate aggressive mode
4. **Combine with --tree** for visual feedback

---

## Interactive Operations

All interactive modes in symlinkit support the universal `[a]ll` option for bulk actions, making it easy to apply decisions to all remaining items without repeated prompts.

### Merge Mode Interactive Prompts

When conflicts are detected during merge operations:

```bash
symlinkit -m ~/dotfiles ~/.config
```

Prompt:
```
⚠️ Conflict: /home/user/.config/settings.json exists.
[s]kip / [o]verwrite / [a]ll overwrite / [c]ancel >
```

**Options:**
- **`[s]kip`** - Leave this file unchanged, don't create symlink
- **`[o]verwrite`** - Replace this one file with symlink
- **`[a]ll overwrite`** - Replace ALL remaining conflicts with symlinks (no more prompts)
- **`[c]ancel`** - Abort the entire operation

**Using `[a]ll overwrite`:**
```bash
# First conflict
⚠️ Conflict: /home/user/.config/file1.conf exists.
[s]kip / [o]verwrite / [a]ll overwrite / [c]ancel > a

# Remaining conflicts automatically overwritten
🔄 Overwriting (all): /home/user/.config/file1.conf
🔄 Overwriting (all): /home/user/.config/file2.conf
🔄 Overwriting (all): /home/user/.config/file3.conf
```

### Recursive Delete Interactive Prompts

When deleting multiple symlinks in a directory:

```bash
symlinkit -dr ~/.config
```

Prompt:
```
Found 5 symlink(s) in /home/user/.config
/home/user/.config/nvim → /home/user/dotfiles/nvim
[d]elete / [a]ll delete / [s]kip / [q]uit >
```

**Options:**
- **`[d]elete`** - Delete this one symlink, prompt for next
- **`[a]ll delete`** - Delete ALL remaining symlinks (no more prompts)
- **`[s]kip`** - Skip this symlink, keep it, prompt for next
- **`[q]uit`** - Exit immediately, stop processing

**Using `[a]ll delete`:**
```bash
# First symlink
/home/user/.config/nvim → /home/user/dotfiles/nvim
[d]elete / [a]ll delete / [s]kip / [q]uit > a

# Remaining symlinks automatically deleted
❌ Deleted (all): /home/user/.config/nvim
❌ Deleted (all): /home/user/.config/fish
❌ Deleted (all): /home/user/.config/alacritty
📊 Summary: 3 deleted, 0 skipped
```

### Fix-Broken Interactive Prompts

When repairing broken symlinks:

```bash
symlinkit --fix-broken ~/.config
```

Prompt:
```
⚠️ Broken: /home/user/.config/old-plugin → /home/user/removed/old-plugin (missing)
[d]elete / [a]ll delete / [u]pdate / [s]kip >
```

**Options:**
- **`[d]elete`** - Delete this broken symlink, prompt for next
- **`[a]ll delete`** - Delete ALL remaining broken symlinks (no more prompts)
- **`[u]pdate`** - Update this symlink to point to a new target (fzf picker)
- **`[s]kip`** - Leave this broken symlink as-is, prompt for next

**Using `[a]ll delete`:**
```bash
# First broken symlink
⚠️ Broken: /home/user/.config/old-plugin → /home/user/removed/old-plugin
[d]elete / [a]ll delete / [u]pdate / [s]kip > a

# Remaining broken symlinks automatically deleted
❌ Deleted (all): /home/user/.config/old-plugin
❌ Deleted (all): /home/user/.config/deprecated
❌ Deleted (all): /home/user/.config/old-config
📊 Summary: 3 deleted, 0 updated, 0 skipped
```

### Dry-Run with Interactive Operations

All interactive modes work with `--dry-run` to preview actions:

```bash
# Preview recursive delete
symlinkit --dry-run -dr ~/.config
```

Output:
```
/home/user/.config/nvim → /home/user/dotfiles/nvim
[d]elete / [a]ll delete / [s]kip / [q]uit > a
❌ Would delete (all): /home/user/.config/nvim
❌ Would delete (all): /home/user/.config/fish
📊 Summary: 2 deleted, 0 skipped
```

All symlinks remain intact after dry-run completion.

### When to Use `[a]ll` Options

**Use `[a]ll` when:**
- ✅ You're confident about the action
- ✅ Applying the same decision to many items
- ✅ You've previewed with dry-run first
- ✅ Cleaning up test environments
- ✅ Bulk operations on known-good data

**Don't use `[a]ll` when:**
- ❌ First time running the command
- ❌ Mixed content that needs individual review
- ❌ Production environments without testing
- ❌ Uncertain about consequences
- ❌ Haven't run dry-run first

### Best Practices

1. **Always dry-run first** - Use `--dry-run` to preview before using `[a]ll`
2. **Review the first few items** - Check 2-3 items manually before committing to `[a]ll`
3. **Use `[q]uit` to exit early** - Available in recursive delete mode
4. **Check summaries** - Review the final count after operations complete
5. **Combine with backups** - Especially when using `[a]ll overwrite`

---

## Combining Flags

Powerful combinations for advanced workflows.

### Dry Run + Tree View

Preview and visualize:

```bash
symlinkit --dry-run -m ~/dotfiles ~/.config --tree
```

### JSON + Broken Links + Sort

Generate sorted broken link report:

```bash
symlinkit --json --broken --sort target ~ > broken-report.json
```

### Depth + Count Only

Quick statistics on large directories:

```bash
symlinkit --depth 2 --count-only /usr
```

### No-fzf + Fix Broken

Manual repair workflow:

```bash
symlinkit --no-fzf --fix-broken ~/.config
```

### All the Flags

```bash
symlinkit --dry-run --depth 5 --sort path --json --list ~/.config > audit.json
```

---

## Scripting and Automation

Integrate symlinkit into your scripts and workflows.

### Exit Codes

```bash
# Check exit code
symlinkit --list ~/.config
if [ $? -eq 0 ]; then
  echo "Success"
else
  echo "Failed"
fi
```

### Capture Output

```bash
# Save list to variable
SYMLINKS=$(symlinkit --list ~/.config)

# Save to file
symlinkit --list ~/.config > symlinks.txt

# JSON to file
symlinkit --json --list ~/.config > symlinks.json
```

### Parse JSON in Scripts

```bash
#!/bin/bash
# Count broken symlinks
BROKEN_COUNT=$(symlinkit --json --broken ~ | jq '. | length')

if [ "$BROKEN_COUNT" -gt 0 ]; then
  echo "⚠️ Found $BROKEN_COUNT broken symlinks"
  symlinkit --fix-broken ~
else
  echo "✅ All symlinks healthy"
fi
```

### Conditional Operations

```bash
#!/bin/bash
# Only create if target doesn't exist
if [ ! -L ~/.vimrc ]; then
  symlinkit -o ~/dotfiles/.vimrc ~/.vimrc
else
  echo "Symlink already exists"
fi
```

### Batch Operations

```bash
#!/bin/bash
# Link multiple config files
CONFIGS=(".zshrc" ".vimrc" ".tmux.conf" ".gitconfig")

for config in "${CONFIGS[@]}"; do
  if [ -f ~/dotfiles/"$config" ]; then
    symlinkit -o ~/dotfiles/"$config" ~/
  fi
done
```

### Cron Jobs

```bash
# Add to crontab
# Weekly broken symlink check
0 9 * * 1 symlinkit --broken ~ | mail -s "Weekly Symlink Report" user@example.com

# Daily count monitoring
0 0 * * * symlinkit --json --count-only ~ >> ~/logs/symlink-count.log
```

---

## Environment-Specific Usage

### SSH Sessions

Force manual prompts for better SSH compatibility:

```bash
ssh user@server 'symlinkit --no-fzf --list ~/.config'
```

### Minimal Environments

Disable optional features:

```bash
# No fzf, no tree, JSON only
symlinkit --no-fzf --json --list ~/.config
```

### CI/CD Pipelines

Non-interactive automation:

```bash
#!/bin/bash
# CI/CD deployment script
set -e

# Validate symlinks exist
if symlinkit --count-only ~/.config >/dev/null 2>&1; then
  echo "✅ Symlinks validated"
else
  echo "❌ Symlink validation failed"
  exit 1
fi
```

---

## Cross-Platform Considerations

### Linux

Standard behavior, all features available:

```bash
symlinkit -m ~/dotfiles ~/.config
```

### macOS

Requires GNU utilities:

```bash
# Install prerequisites
brew install coreutils findutils

# Use normally
symlinkit -m ~/dotfiles ~/.config
```

symlinkit automatically detects and uses `grealpath` and `gfind`.

### WSL (Windows Subsystem for Linux)

Automatic Windows path handling:

```bash
# Works with Windows paths
symlinkit -o ~/dotfiles/.vimrc ~/.vimrc

# WSL path conversion automatic
symlinkit -o /mnt/c/Users/name/dotfiles ~/.config
```

---

## Performance Optimization

### Target Specific Directories

```bash
# Fast: specific directory
symlinkit --list ~/.config

# Slow: entire home
symlinkit --list ~

# Very slow: entire filesystem
symlinkit --list /
```

### Use Count-Only

For quick statistics:

```bash
# Fast count
symlinkit --count-only ~/.config

# Slower full list
symlinkit --list ~/.config
```

### Limit Depth

```bash
# Fast: depth=2
time symlinkit --depth 2 --list /usr

# Slow: depth=10
time symlinkit --depth 10 --list /usr
```

### Parallel Operations

Run multiple inspections in parallel:

```bash
# Sequential (slow)
symlinkit --list ~/.config
symlinkit --list ~/bin
symlinkit --list ~/.local

# Parallel (fast)
symlinkit --list ~/.config &
symlinkit --list ~/bin &
symlinkit --list ~/.local &
wait
```

---

## Advanced JSON Usage

### Custom jq Filters

Extract specific information:

```bash
# Get all symlinks in dotfiles
symlinkit --json --list ~ | jq '.[] | select(.target | contains("dotfiles"))'

# Count by target directory
symlinkit --json --list ~ | jq 'group_by(.target | split("/")[0:4] | join("/")) | map({target: .[0].target | split("/")[0:4] | join("/"), count: length})'

# Find symlinks by pattern
symlinkit --json --list ~/.config | jq '.[] | select(.path | test("nvim"))'
```

### Generate Reports

```bash
#!/bin/bash
# Comprehensive symlink report

cat > symlink-report.json <<EOF
{
  "timestamp": "$(date -Iseconds)",
  "hostname": "$(hostname)",
  "home_symlinks": $(symlinkit --json --list ~),
  "broken_symlinks": $(symlinkit --json --broken ~),
  "config_count": $(symlinkit --json --count-only ~/.config)
}
EOF
```

### Export to CSV

```bash
# Convert JSON to CSV
symlinkit --json --list ~ | jq -r '.[] | [.path, .target] | @csv' > symlinks.csv
```

---

## Troubleshooting Advanced Usage

### Permission Denied

```bash
# Ignore permission errors
symlinkit --list / 2>/dev/null

# Or run with appropriate permissions
sudo symlinkit --list /etc
```

### Large Directory Timeouts

```bash
# Reduce depth
symlinkit --depth 2 --list /

# Or target specific subdirectories
symlinkit --list /usr/local/bin
```

### JSON Parse Errors

```bash
# Validate JSON output
symlinkit --json --list ~ | jq empty

# Check for specific errors
symlinkit --json --list ~ 2>&1 | grep -i error
```

---

## Expert Tips

1. **Combine dry-run with tree** - Best way to visualize changes
2. **Use JSON for automation** - Machine-readable, parseable
3. **Limit depth on large dirs** - 10x faster for shallow scans
4. **Sort by target** - Identify all links from one source
5. **Regular broken checks** - Weekly cron job recommended
6. **Count-only for quick stats** - Much faster than full list
7. **No-fzf for scripts** - Predictable behavior in automation

---

## Next Steps

- [[API Reference]] - Complete flag and option reference
- [[Usage Examples]] - See advanced features in action
- [[Inspection Tools]] - Master symlink analysis

---

**Power User Tip**: Create shell aliases for common advanced operations:

```bash
# In ~/.bashrc or ~/.zshrc
alias slcheck='symlinkit --broken ~ && symlinkit --count-only ~'
alias slfix='symlinkit --fix-broken ~'
alias sltree='symlinkit --tree --depth 4 ~/.config'
```