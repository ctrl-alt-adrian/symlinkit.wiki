# Symlink Modes

symlinkit supports four operation modes: **Create**, **Overwrite**, **Merge**, and **Delete**. Understanding when to use each mode is key to effective symlink management.

---

## Create Mode (`-c`)

Create a new symlink safely without overwriting existing files.

### How It Works

```
Before:              After:
(nothing exists)  →  ~/.vimrc (symlink → ~/dotfiles/.vimrc)
```

### Syntax

```bash
symlinkit -c SOURCE DESTINATION
```

### Behavior

1. Checks if destination path already exists
2. Fails with helpful error if destination exists
3. Creates symlink only if destination path is free
4. Suggests `-o` or `-m` for existing destinations

### When to Use

- **Initial setup**: First-time symlink creation
- **Safe operations**: When you need to ensure nothing gets overwritten
- **Validation**: Scripts that should fail on conflicts
- **Prevention**: Avoid accidental overwrites

### Examples

#### Create New Config

```bash
# First time setup - safe creation
symlinkit -c ~/dotfiles/.vimrc ~/.vimrc
```

Output:
```
✅ Successfully created symlink: /home/user/.vimrc → /home/user/dotfiles/.vimrc
```

#### Dry Run Preview

```bash
symlinkit --dry-run -c ~/dotfiles/nvim ~/.config
```

Output:
```
✅ Would create symlink: /home/user/.config/nvim → /home/user/dotfiles/nvim
```

### Error Handling

If destination path already exists:

```bash
$ symlinkit -c ~/dotfiles/.vimrc ~/.vimrc
❌ Target already exists: /home/user/.vimrc
   Use -o to overwrite or -m to merge into existing target
```

Note: The error message says "Target" but refers to the destination path where the symlink would be created.

### Safety Features

- **No overwriting**: Never replaces existing files
- **Clear errors**: Tells you exactly what's blocking creation
- **Helpful guidance**: Suggests correct flag for your situation
- **Dry run support**: Preview without risk

### Use Cases

#### Script Automation

```bash
#!/bin/bash
# Safe setup script that fails on conflicts
symlinkit -c ~/dotfiles/.zshrc ~/.zshrc || exit 1
symlinkit -c ~/dotfiles/.vimrc ~/.vimrc || exit 1
echo "All symlinks created successfully"
```

#### Conditional Creation

```bash
# Only create if doesn't exist
if ! [ -e ~/.vimrc ]; then
  symlinkit -c ~/dotfiles/.vimrc ~/.vimrc
fi
```

---

## Overwrite Mode (`-o`)

Replace an existing file or directory at the destination path with a symlink.

### How It Works

```
Before:              After:
~/.vimrc (file)  →  ~/.vimrc (symlink → ~/dotfiles/.vimrc)
```

### Syntax

```bash
symlinkit -o SOURCE DESTINATION
```

### Behavior

1. Removes existing file/directory at destination path if it exists
2. Creates a symlink at that location pointing to source
3. Result: `DESTINATION/basename(SOURCE) → SOURCE`

### When to Use

- **Single files**: Config files like `.vimrc`, `.zshrc`
- **Whole directories**: Replace entire directory with symlink
- **Clean replacement**: You want exact 1:1 mapping

### Examples

#### Single File

```bash
# Before: ~/.vimrc is a regular file
# After: ~/.vimrc is a symlink to ~/dotfiles/.vimrc
symlinkit -o ~/dotfiles/.vimrc ~/.vimrc
```

#### Whole Directory

```bash
# Before: ~/.config/nvim is a directory
# After: ~/.config/nvim is a symlink to ~/dotfiles/nvim
symlinkit -o ~/dotfiles/nvim ~/.config
```

Result:
```
~/.config/nvim → ~/dotfiles/nvim
```

### Conflict Handling

If destination path exists and no mode was specified:
```
⚠️  /home/user/.vimrc exists.
[o]verwrite / [m]erge / [c]ancel >
```

---

## Merge Mode (`-m`)

Recursively symlink directory contents into destination.

### How It Works

```
Before:
~/bin/ (directory)
  script1.sh
  script2.sh

After:
~/bin/scripts/ (directory)
  script1.sh → ~/dotfiles/scripts/script1.sh
  script2.sh → ~/dotfiles/scripts/script2.sh
```

### Syntax

```bash
symlinkit -m SOURCE DESTINATION
```

### Behavior

1. Creates destination directory if needed
2. Walks through source directory recursively
3. Creates symlinks for each file
4. Preserves directory structure
5. Prompts on conflicts (unless dry-run)

### When to Use

- **Dotfiles management**: Keep originals, link individual files
- **Partial directory**: Only symlink some files, keep others local
- **Flexible updates**: Add/remove links without affecting directory

### Examples

#### Basic Merge

```bash
symlinkit -m ~/dotfiles/scripts ~/bin
```

Result:
```
~/bin/
  scripts/                    (directory)
    backup.sh → ~/dotfiles/scripts/backup.sh
    deploy.sh → ~/dotfiles/scripts/deploy.sh
```

#### Config Directory Merge

```bash
symlinkit -m ~/dotfiles/config ~/.config
```

Result:
```
~/.config/
  config/                     (directory)
    settings.json → ~/dotfiles/config/settings.json
    keys.yaml → ~/dotfiles/config/keys.yaml
```

### Conflict Handling

If file exists during merge:
```
⚠️  Conflict: /home/user/bin/scripts/deploy.sh exists.
[s]kip / [o]verwrite / [a]ll overwrite / [c]ancel >
```

Options:
- **[s]kip** - Leave existing file, don't create symlink
- **[o]verwrite** - Replace this file with symlink
- **[a]ll** - Replace all conflicts with symlinks
- **[c]ancel** - Abort operation

---

## Delete Mode (`-d`)

Remove a symlink safely.

### How It Works

```
Before:              After:
~/.vimrc (symlink)  →  (removed)
```

### Syntax

```bash
symlinkit -d TARGET
```

### Behavior

1. Validates target is a symlink
2. Shows what it points to
3. Removes the symlink (not the target)
4. Target file remains untouched

### When to Use

- **Cleanup**: Remove deprecated symlinks
- **Reorganization**: Change symlink structure
- **Testing**: Quick removal during experimentation

### Examples

#### Delete Single Symlink

```bash
symlinkit -d ~/.vimrc
```

Output:
```
❌ Deleted: /home/user/.vimrc → /home/user/dotfiles/.vimrc
```

#### Delete with Dry Run

```bash
symlinkit --dry-run -d ~/.config/old-config
```

Output:
```
❌ Would delete: /home/user/.config/old-config → /home/user/dotfiles/old
```

### Safety Features

- **Validation**: Only deletes if path is actually a symlink
- **Feedback**: Shows what the symlink pointed to before deletion
- **Dry run**: Preview deletion before applying
- **Target preservation**: Never deletes what the symlink points to, only the symlink itself

### Error Cases

```bash
# Try to delete regular file
$ symlinkit -d ~/regular-file.txt
❌ /home/user/regular-file.txt is not a symlink

# Try to delete non-existent path
$ symlinkit -d ~/nonexistent
❌ No target selected.
```

---

## Recursive Operations (`-r`)

The recursive flag can be combined with create, overwrite, and delete modes for more powerful operations.

### Flag Chaining Shortcuts

For convenience, you can chain flags instead of using them separately:

```bash
-cr  # Create recursive (same as -m)
-or  # Overwrite recursive
-dr  # Delete recursive
```

### Create Recursive (`-cr`)

Equivalent to merge mode (`-m`). Links directory contents recursively.

```bash
# These are identical:
symlinkit -m ~/dotfiles/config ~/.config
symlinkit -cr ~/dotfiles/config ~/.config
```

Result:
```
~/.config/config/* → ~/dotfiles/config/*
```

### Overwrite Recursive (`-or`)

Recursively overwrites files with symlinks. Works like merge mode but automatically handles conflicts with interactive prompts.

```bash
symlinkit -or ~/dotfiles/scripts ~/bin
```

**Interactive prompts:**
```
⚠️  Conflict: /home/user/bin/scripts/deploy.sh exists.
[s]kip / [o]verwrite / [a]ll overwrite / [c]ancel >
```

Options:
- **[s]kip** - Leave existing file unchanged
- **[o]verwrite** - Replace this one file with symlink
- **[a]ll overwrite** - Replace ALL remaining files with symlinks (no more prompts)
- **[c]ancel** - Abort operation

### Delete Recursive (`-dr`)

Interactively delete all symlinks in a directory. Perfect for cleanup operations.

#### Syntax

```bash
symlinkit -dr DIRECTORY
```

#### How It Works

1. Finds all symlinks in the directory
2. For each symlink, prompts: `[d]elete / [a]ll delete / [s]kip / [q]uit`
3. Only removes symlinks (source files stay safe)
4. Shows summary of deleted/skipped counts

#### Examples

##### Basic Recursive Delete

```bash
symlinkit -dr ~/.config
```

Output:
```
Found 3 symlink(s) in /home/user/.config
/home/user/.config/nvim → /home/user/dotfiles/nvim
[d]elete / [a]ll delete / [s]kip / [q]uit > d
❌ Deleted: /home/user/.config/nvim

/home/user/.config/fish → /home/user/dotfiles/fish
[d]elete / [a]ll delete / [s]kip / [q]uit > d
❌ Deleted: /home/user/.config/fish

/home/user/.config/alacritty → /home/user/dotfiles/alacritty
[d]elete / [a]ll delete / [s]kip / [q]uit > d
❌ Deleted: /home/user/.config/alacritty

📊 Summary: 3 deleted, 0 skipped
```

##### Using `[a]ll` Option

Press `[a]` on the first prompt to delete all remaining symlinks without further prompts:

```bash
symlinkit -dr ~/test-links
```

```
Found 10 symlink(s) in /home/user/test-links
/home/user/test-links/link1 → /home/user/source/file1
[d]elete / [a]ll delete / [s]kip / [q]uit > a
❌ Deleted (all): /home/user/test-links/link1
❌ Deleted (all): /home/user/test-links/link2
❌ Deleted (all): /home/user/test-links/link3
...
📊 Summary: 10 deleted, 0 skipped
```

##### Dry Run Preview

Always safe to preview first:

```bash
symlinkit --dry-run -dr ~/.local/share
```

Output:
```
Found 5 symlink(s) in /home/user/.local/share
/home/user/.local/share/nvim → /home/user/.config/nvim
[d]elete / [a]ll delete / [s]kip / [q]uit > a
❌ Would delete (all): /home/user/.local/share/nvim
❌ Would delete (all): /home/user/.local/share/fish
...
📊 Summary: 5 deleted, 0 skipped
```

All symlinks remain after dry-run.

##### Quit Early

Use `[q]uit` to exit immediately:

```bash
symlinkit -dr ~/.config
```

```
[d]elete / [a]ll delete / [s]kip / [q]uit > q
Exiting...
📊 Summary: 0 deleted, 0 skipped
```

#### Safety Features

- **Source files protected**: Only symlinks are deleted, never source files
- **Validation**: Only processes actual symlinks
- **Interactive control**: Confirm each deletion or use `[a]ll`
- **Dry run support**: Test with `--dry-run` first
- **Early exit**: Use `[q]uit` to stop anytime

#### When to Use Recursive Delete

- **Test cleanup**: Remove all test symlinks quickly
- **Reorganization**: Clear out old symlink structure
- **Directory migration**: Delete links before recreating elsewhere
- **Selective removal**: Skip some, delete others interactively

---

## Mode Comparison

| Feature | Create (`-c`) | Overwrite (`-o`) | Merge (`-m`) | Delete (`-d`) |
|---------|---------------|------------------|--------------|---------------|
| **Target type** | File or directory | File or directory | Directory contents | Symlink only |
| **Result** | Single symlink | Single symlink | Multiple symlinks | Removal |
| **Structure** | Flat (one link) | Flat (one link) | Recursive | N/A |
| **Conflicts** | Fails with error | Prompt or replace | Prompt per file | N/A |
| **Use case** | Safe first-time setup | Whole replacement | Granular control | Cleanup |
| **Safety** | Maximum (fails if exists) | Medium (prompts) | Medium (per-file prompts) | High (validates) |

---

## Decision Guide

### Use Create (`-c`) When:

- ✅ Setting up symlinks for the first time
- ✅ You want to ensure nothing gets overwritten accidentally
- ✅ Writing scripts that should fail on conflicts
- ✅ Validating paths are free before linking
- ✅ Maximum safety is required

### Use Overwrite (`-o`) When:

- ✅ Replacing a single config file
- ✅ Symlinking an entire directory as one unit
- ✅ You want `dest/name → source/name`
- ✅ Simple, direct mapping

### Use Merge (`-m`) When:

- ✅ Symlinking directory contents individually
- ✅ You want flexibility to add local files alongside symlinks
- ✅ Managing complex dotfiles setups
- ✅ You want `dest/contents/* → source/contents/*`

### Use Delete (`-d`) When:

- ✅ Removing existing symlinks
- ✅ Cleaning up old configurations
- ✅ Reorganizing symlink structure
- ✅ Testing and experimentation

---

## Common Patterns

### Pattern 1: Safe Initial Setup

```bash
# First-time setup - use create mode for safety
symlinkit -c ~/dotfiles/.zshrc ~/.zshrc
symlinkit -c ~/dotfiles/.vimrc ~/.vimrc
symlinkit -c ~/dotfiles/.tmux.conf ~/.tmux.conf
```

### Pattern 2: Single Config Files (Replacement)

```bash
# Replace existing files - use overwrite
symlinkit -o ~/dotfiles/.zshrc ~/.zshrc
symlinkit -o ~/dotfiles/.vimrc ~/.vimrc
symlinkit -o ~/dotfiles/.tmux.conf ~/.tmux.conf
```

### Pattern 3: Entire Config Directory

```bash
# Whole directory - use overwrite
symlinkit -o ~/dotfiles/nvim ~/.config
# Result: ~/.config/nvim → ~/dotfiles/nvim
```

### Pattern 4: Granular Dotfiles

```bash
# Individual files within directory - use merge
symlinkit -m ~/dotfiles/config ~/.config
# Result: ~/.config/config/* → ~/dotfiles/config/*
```

### Pattern 5: Scripts Directory

```bash
# Scripts - use merge to preserve directory
symlinkit -m ~/dotfiles/scripts ~/bin
# Result: ~/bin/scripts/* → ~/dotfiles/scripts/*
```

### Pattern 6: Cleanup

```bash
# Find and remove old symlinks
symlinkit --broken ~/.config
symlinkit -d ~/.config/old-plugin
symlinkit -d ~/.config/deprecated
```

---

## Dry Run Modes

Test any operation safely:

### Preview Overwrite

```bash
symlinkit --dry-run -o ~/dotfiles/nvim ~/.config
```

### Preview Merge

```bash
# Skip conflicts
symlinkit --dry-run -m ~/dotfiles/config ~/.config

# Show overwrite behavior
symlinkit --dry-run-overwrite -m ~/dotfiles/config ~/.config
```

### Preview Delete

```bash
symlinkit --dry-run -d ~/.config/old-symlink
```

---

## Advanced: Combining with Other Flags

### Overwrite with Tree View

```bash
symlinkit -o ~/dotfiles/nvim ~/.config --tree
```

### Merge with Dry Run and Tree

```bash
symlinkit --dry-run -m ~/dotfiles/config ~/.config --tree
```

### Delete Multiple (Script)

```bash
#!/bin/bash
for link in ~/.config/deprecated-*; do
  [[ -L "$link" ]] && symlinkit -d "$link"
done
```

---

## Troubleshooting

### Wrong Mode Used

**Problem**: Used `-o` when you meant `-m`

```bash
# Wrong: Creates single symlink
symlinkit -o ~/dotfiles/scripts ~/bin
# Result: ~/bin/scripts → ~/dotfiles/scripts

# Correct: Links individual scripts
symlinkit -m ~/dotfiles/scripts ~/bin
# Result: ~/bin/scripts/* → ~/dotfiles/scripts/*
```

**Solution**: Delete and redo with correct mode

```bash
symlinkit -d ~/bin/scripts
symlinkit -m ~/dotfiles/scripts ~/bin
```

### Can't Delete Regular File

**Problem**: Trying to delete non-symlink

```bash
$ symlinkit -d ~/regular-file
❌ /home/user/regular-file is not a symlink
```

**Solution**: Use `rm` for regular files, `symlinkit -d` only for symlinks

### Merge Conflicts

**Problem**: Merge mode prompts for every conflict

**Solution**: Use dry run to preview, then decide on approach

```bash
# See what conflicts exist
symlinkit --dry-run -m ~/dotfiles/config ~/.config

# Either: Skip conflicts manually
symlinkit -m ~/dotfiles/config ~/.config

# Or: Overwrite all
# (Choose [a]ll when first prompted)
```

---

## Next Steps

- [[Quick Start]] - Try these modes hands-on
- [[Usage Examples]] - Real-world scenarios
- [[Advanced Features]] - Depth control, sorting, JSON output

---

**Remember**: Operation flags (`-c`, `-o`, `-m`, `-d`) are required. Running `symlinkit` without one shows a helpful error with all available options.