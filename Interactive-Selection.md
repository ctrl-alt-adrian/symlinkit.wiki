# Interactive Selection

symlinkit provides intelligent interactive selection that automatically adapts to your environment.

## How It Works

symlinkit uses a **smart fallback system**:

1. **fzf detected** → Uses fuzzy finder with preview
2. **fzf not found** → Falls back to manual text prompts
3. **User override** → `--fzf` or `--no-fzf` flags force behavior

---

## fzf Mode (Enhanced)

When fzf is available, symlinkit provides a rich interactive experience.

### Features

- **Fuzzy search** - Type to filter results instantly
- **File preview** - See directory contents before selecting
- **Keyboard navigation** - Arrow keys, Enter, Esc
- **Visual feedback** - Highlighted selections

### Example

```bash
symlinkit -o
# Opens fzf for source selection
# Opens fzf for destination selection
```

### What You See

```
Select source directory >
  /home/user/dotfiles
  /home/user/projects
  /home/user/configs
> /home/user/scripts
  5/25
```

### Navigation Keys

- **Up/Down arrows** - Navigate list
- **Type** - Fuzzy filter results
- **Enter** - Select highlighted item
- **Esc** - Cancel
- **Ctrl+C** - Abort entirely

---

## Manual Mode (Fallback)

When fzf isn't available, symlinkit uses simple text prompts.

### Features

- **Direct path input** - Type full paths
- **Tilde expansion** - `~/dotfiles` works
- **Validation** - Checks if paths exist
- **Retry on error** - Invalid paths prompt again

### Example

```bash
symlinkit --no-fzf -o
```

Output:
```
Specify source directory: ~/dotfiles/config
Specify destination directory: ~/.config
```

### Tips

- Use tab completion in your shell
- Relative paths work from current directory
- Absolute paths always recommended for clarity

---

## Controlling Interactive Behavior

### Force fzf Usage

Require fzf to be available:

```bash
# Error if fzf not installed
symlinkit --fzf --list
```

**Use case**: Scripts that depend on consistent UX

### Force Manual Prompts

Disable fzf even if available:

```bash
# Always use text prompts
symlinkit --no-fzf --list
```

**Use cases**:
- Minimal environments without fzf
- SSH sessions with limited terminal support
- Scripts requiring non-interactive automation

### Mixed Usage

Combine with other flags:

```bash
# Manual prompts for broken symlink checking
symlinkit --no-fzf --broken

# fzf required for fix-broken workflow
symlinkit --fzf --fix-broken
```

---

## Interactive Commands

### Directory Selection

Commands that trigger interactive directory selection:

```bash
# List symlinks (interactive if no directory provided)
symlinkit --list

# Find broken symlinks
symlinkit --broken

# Fix broken symlinks
symlinkit --fix-broken

# Show tree view
symlinkit --tree

# Count symlinks
symlinkit --count-only
```

### File Selection

Some operations select files interactively:

```bash
# Delete mode without argument
symlinkit -d
# → Prompts for symlink to delete (uses fzf if available)

# Update broken link target
symlinkit --fix-broken
# → For each broken link, option to select new target
```

---

## Comparison: fzf vs Manual

| Feature | fzf Mode | Manual Mode |
|---------|----------|-------------|
| **Search** | Fuzzy, instant | Exact path typing |
| **Preview** | Directory contents | None |
| **Navigation** | Arrow keys | Type only |
| **Speed** | Fast browsing | Direct if you know path |
| **Requirement** | fzf installed | None |
| **Terminal** | Full-featured terminal | Any shell |

---

## Examples by Scenario

### Scenario 1: Dotfiles Setup (fzf available)

```bash
$ symlinkit -m
# fzf opens with directory list
# Type "dot" → filters to dotfiles directories
# Arrow down to ~/dotfiles/config
# Press Enter
# fzf opens again for destination
# Type ".con" → filters to ~/.config
# Press Enter
```

### Scenario 2: Server Without fzf

```bash
$ symlinkit --no-fzf -m
Specify source directory: /etc/configs
Specify destination directory: /opt/app/config
```

### Scenario 3: Automated Script

```bash
#!/bin/bash
# Force fzf to ensure consistent behavior
if symlinkit --fzf --version >/dev/null 2>&1; then
  symlinkit --fzf -m ~/dotfiles ~/.config
else
  echo "Error: fzf required for this script"
  exit 1
fi
```

### Scenario 4: Quick Manual Entry

```bash
# You know the paths, skip interactive selection
symlinkit -o ~/dotfiles/.zshrc ~/.zshrc
```

---

## Installation Check

### Check if fzf is Available

```bash
command -v fzf && echo "fzf: installed" || echo "fzf: not installed"
```

### Test Interactive Mode

```bash
# Try fzf mode
symlinkit --fzf --list

# Try manual mode
symlinkit --no-fzf --list
```

### Install fzf

**Linux:**
```bash
# Ubuntu/Debian
sudo apt install fzf

# Fedora
sudo dnf install fzf

# Arch
sudo pacman -S fzf
```

**macOS:**
```bash
brew install fzf
```

---

## Troubleshooting

### fzf Opens But Looks Wrong

**Issue**: Terminal doesn't support fzf properly

**Solution**: Use manual mode
```bash
symlinkit --no-fzf --list
```

### "fzf not found" Error

**Issue**: Used `--fzf` flag but fzf not installed

**Solutions**:
1. Install fzf (see above)
2. Remove `--fzf` flag (auto-fallback)
3. Use `--no-fzf` explicitly

### Manual Prompts Don't Accept Input

**Issue**: Input redirected or piped

**Solution**: Ensure stdin is connected to terminal
```bash
# BAD: stdin is piped
echo "path" | symlinkit --no-fzf -o

# GOOD: Run interactively
symlinkit --no-fzf -o
```

### fzf Preview Not Working

**Issue**: Preview feature requires `ls` and proper terminal

**Solution**: Preview is optional; selection still works

---

## Advanced fzf Customization

### Custom fzf Options

symlinkit uses sensible defaults, but you can customize fzf globally:

```bash
# In ~/.bashrc or ~/.zshrc
export FZF_DEFAULT_OPTS="--height 40% --reverse --border"
```

These options affect all fzf usage, including symlinkit.

---

## Next Steps

- [[Symlink Modes]] - Understanding overwrite vs merge
- [[Usage Examples]] - See interactive selection in real workflows
- [[Quick Start]] - Get started quickly

---

**Tip**: The best mode is the one you don't think about. symlinkit automatically picks the right approach for your environment.