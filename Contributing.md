# Contributing Guidelines

Welcome to symlinkit 2.0! We're excited that you want to contribute. This guide outlines our contribution process, requirements, and how to ensure your contributions meet our quality standards.

## MANDATORY REQUIREMENT: ALL CONTRIBUTIONS MUST INCLUDE TESTS

**NO PULL REQUESTS WILL BE APPROVED WITHOUT APPROPRIATE TESTS.**

This policy ensures symlinkit remains reliable, prevents regressions, and maintains high code quality.

---

## Quick Start for Contributors

1. **Fork the repository**
2. **Clone your fork**: `git clone https://github.com/your-username/symlinkit.git`
3. **Create a feature branch**: `git checkout -b feature/your-feature`
4. **Make your changes** (include tests!)
5. **Run tests**: `./tests/simple_test.sh`
6. **Run shellcheck**: `shellcheck symlinkit`
7. **Run CI/CD mock**: See [Testing Requirements](#testing-requirements)
8. **Commit and push**
9. **Open a pull request**

---

## Testing Requirements

**CRITICAL: All changes must include tests and pass CI/CD validation.**

### Before Submitting a PR

Run the following commands locally:

```bash
# 1. Run shellcheck
shellcheck symlinkit

# 2. Run test suite
./tests/simple_test.sh

# 3. Mock CI/CD runners
echo "=== Mock CI/CD Runner: Ubuntu ===" && \
shellcheck symlinkit && \
./tests/simple_test.sh && \
echo "✅ Ubuntu runner would PASS"
```

**All three must pass before submitting your PR.**

### Platform Compatibility

**symlinkit 2.0 must work on**:
- Linux (Bash 4+)
- macOS (Bash 3.2)
- WSL

**Bash 3.2 Compatibility Rules**:
- ❌ NO `mapfile` / `readarray` (Bash 4+ only)
- ❌ NO associative arrays (Bash 4+ only)
- ❌ NO `&>>` redirect operator (Bash 4+ only)
- ✅ USE `while read` loops instead of `mapfile`
- ✅ USE `[[` for conditionals
- ✅ USE `>> file 2>&1` for redirects

---

## Types of Contributions

### Bug Fixes

**Requirements**:
1. Add a test that reproduces the bug
2. Fix the bug
3. Verify the test now passes
4. Ensure all existing tests still pass

**Example**:
```bash
# 1. Add test for bug
print_test "Fix: operation flag required error"
output=$("$SYMLINKIT" ~/source 2>&1 || true)
assert_contains "$output" "No operation specified"

# 2. Fix the bug in symlinkit script
# 3. Verify test passes
./tests/simple_test.sh
```

### New Features

**Requirements**:
1. Tests for the new feature
2. Tests for edge cases
3. Tests for error conditions
4. Update documentation (README, wiki, man page)
5. All existing tests must still pass

**Example workflow**:
```bash
# Add new flag --your-flag
# 1. Implement feature
# 2. Add tests
# 3. Update docs
# 4. Run tests
./tests/simple_test.sh
```

### Refactoring

**Requirements**:
1. All existing tests must pass unchanged
2. If behavior changes, update tests
3. Verify no regressions

---

## Writing Tests

### Test Structure

Tests live in `tests/simple_test.sh`:

```bash
print_test "Your test description"
output=$("$SYMLINKIT" [flags] 2>&1)
assert_contains "$output" "expected string"
```

### Test Examples

**Testing flag behavior**:
```bash
print_test "Create mode dry-run"
output=$("$SYMLINKIT" --dry-run -c "$TEST_DIR/source" "$TEST_DIR/dest" 2>&1)
assert_contains "$output" "Would create"
```

**Testing file operations**:
```bash
print_test "Create mode creates symlink"
"$SYMLINKIT" -c "$TEST_DIR/source/file.txt" "$TEST_DIR/dest/link" >/dev/null 2>&1
[[ -L "$TEST_DIR/dest/link" ]] && pass || fail "Link not created"
```

**Testing error conditions**:
```bash
print_test "Create fails if destination exists"
output=$("$SYMLINKIT" -c "$TEST_DIR/source" "$TEST_DIR/existing" 2>&1 || true)
assert_contains "$output" "exists"
```

### Test Guidelines

1. **One test, one behavior**
2. **Clear test names**: Describe what is being tested
3. **Clean up temp files**: Use `trap cleanup_test_env EXIT`
4. **Test edge cases**: Empty directories, permission errors, etc.
5. **Cross-platform**: Avoid platform-specific commands

---

## Code Style

### Follow Existing Patterns

symlinkit uses a natural, human-like coding style:

**Good practices**:
- Minimal comments (only explain "why", not "what")
- Mix of verbose and terse naming
- Pragmatic over perfect
- Copy-paste and adapt existing patterns

**Avoid**:
- Over-commenting obvious code
- Perfect consistency everywhere
- Excessive abstractions
- Maximum descriptiveness

### Examples

**Good**:
```bash
validate_dir() {
  [[ -d "$1" ]] && return 0
  echo "Not a directory: $1" >&2
  return 1
}
```

**Too formal** (avoid):
```bash
# === INPUT VALIDATION ===
# Validates that the provided path is a valid directory
# Args:
#   $1 - The directory path to validate
# Returns:
#   0 if valid, 1 if invalid
validate_directory_path() {
  local directory_path="$1"
  if [[ -d "$directory_path" ]]; then
    return 0
  else
    return 1
  fi
}
```

---

## Commit Messages

Use clear, concise commit messages:

**Format**:
```
type: brief description

Longer explanation if needed.
```

**Types**:
- `feat:` New feature
- `fix:` Bug fix
- `test:` Add or update tests
- `docs:` Documentation changes
- `refactor:` Code refactoring

**Examples**:
```
feat: add operation flag requirement validation

test: add test for missing operation flag error

fix: resolve broken symlink detection edge case

docs: update wiki for 2.0 features
```

---

## Pull Request Process

### PR Checklist

Before submitting:

- [ ] Tests added for new functionality
- [ ] All tests pass locally (`./tests/simple_test.sh`)
- [ ] `shellcheck symlinkit` passes
- [ ] CI/CD mock passes
- [ ] Documentation updated (if needed)
- [ ] Commit messages are clear
- [ ] Branch is up to date with `main`

### PR Template

```markdown
## Description
Brief description of what this PR does.

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Refactoring
- [ ] Documentation update

## Testing
- [ ] Added tests for new functionality
- [ ] All tests pass locally
- [ ] shellcheck passes
- [ ] CI/CD mock passes

## Documentation
- [ ] README updated (if needed)
- [ ] Wiki updated (if needed)
- [ ] Man page updated (if needed)

## Screenshots (if applicable)
```

### Review Process

1. **Automated checks**: CI/CD runs on all PRs
2. **Code review**: Maintainer reviews code and tests
3. **Feedback**: Address any requested changes
4. **Approval**: PR is approved
5. **Merge**: Maintainer merges PR

---

## Development Environment Setup

### Prerequisites

**Linux/WSL**:
```bash
# Install shellcheck
sudo apt install shellcheck  # Debian/Ubuntu
sudo yum install shellcheck  # RHEL/CentOS
```

**macOS**:
```bash
# Install dependencies
brew install shellcheck coreutils
```

### Testing Your Changes

```bash
# 1. Make changes to symlinkit
vim symlinkit

# 2. Run shellcheck
shellcheck symlinkit

# 3. Add/update tests
vim tests/simple_test.sh

# 4. Run tests
./tests/simple_test.sh

# 5. Mock CI/CD (critical step!)
echo "=== Mock CI/CD Runner: Ubuntu ===" && \
shellcheck symlinkit && \
./tests/simple_test.sh && \
echo "✅ Ubuntu runner would PASS"
```

---

## Common Pitfalls

### 1. Forgetting Tests

❌ **Wrong**:
```bash
# Make code changes
# Submit PR without tests
```

✅ **Right**:
```bash
# Make code changes
# Add tests
# Verify tests pass
# Submit PR
```

### 2. Using Bash 4+ Features

❌ **Wrong** (breaks macOS):
```bash
mapfile -t items < <(find . -type l)
```

✅ **Right** (works on all platforms):
```bash
items=()
while IFS= read -r line; do
  [[ -n "$line" ]] && items+=("$line")
done < <(find . -type l)
```

### 3. Skipping CI/CD Mock

❌ **Wrong**:
```bash
# Tests pass locally
# Push without running CI/CD mock
# CI fails on macOS
```

✅ **Right**:
```bash
# Run CI/CD mock
echo "=== Mock CI/CD Runner: Ubuntu ===" && \
shellcheck symlinkit && \
./tests/simple_test.sh && \
echo "✅ Ubuntu runner would PASS"

# Only push if mock passes
```

---

## Questions or Issues?

- **Bug reports**: [GitHub Issues](https://github.com/ctrl-alt-adrian/symlinkit/issues)
- **Feature requests**: [GitHub Issues](https://github.com/ctrl-alt-adrian/symlinkit/issues/new?labels=enhancement)
- **Questions**: [GitHub Discussions](https://github.com/ctrl-alt-adrian/symlinkit/discussions)

---

## License

By contributing, you agree that your contributions will be licensed under the MIT License.

---

## Thank You!

Thank you for contributing to symlinkit 2.0! Your contributions help make symlink management better for everyone.

For more information, see:
- **[[Testing Framework]]** - Detailed testing guide
- **[[API Reference]]** - Complete flag documentation
- **[[Symlink Modes]]** - Understanding CRUD operations
