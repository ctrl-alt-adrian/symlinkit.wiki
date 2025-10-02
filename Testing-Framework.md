# Testing Framework Guide

This guide explains symlinkit 2.0's testing system, how to run tests, add new tests, and ensure your contributions meet quality standards.

---

## Overview

symlinkit 2.0 includes a comprehensive test suite located in `tests/simple_test.sh` that ensures all functionality works correctly across different platforms.

### Key Principles
- **Comprehensive Coverage** - Tests cover all CRUD operations, inspection tools, and edge cases
- **Cross-platform Support** - Tests work on Linux, macOS (Bash 3.2+), and WSL
- **No Optional Dependencies** - All tests run with only required dependencies
- **Clear Reporting** - Colored output with detailed pass/fail information
- **CI/CD Integration** - All tests run automatically on GitHub Actions

---

## Getting Started with Tests

### Quick Start
```bash
# Run the complete test suite
./tests/simple_test.sh
```

### Test Requirements

**Required** (same as symlinkit runtime):
- Bash 3.2+
- `realpath` (Linux/WSL) or `grealpath` (macOS via coreutils)

**No optional dependencies**: All tests run with core tools only.

**Supported platforms**:
- ✅ Linux (all distributions)
- ✅ macOS (via Homebrew coreutils)
- ✅ WSL

---

## Test Architecture

### Test Suite Structure

```
tests/
└── simple_test.sh    # Complete test suite with all tests
```

### Test File Format

The test file uses a simple Bash framework:

```bash
#!/usr/bin/env bash

# Test counters
TESTS_RUN=0
TESTS_PASSED=0
TESTS_FAILED=0

# Print test description
print_test() {
    CURRENT_TEST="$1"
    echo -e "${YELLOW}Testing: $1${RESET}"
    TESTS_RUN=$((TESTS_RUN + 1))
}

# Assert functions
pass() {
    echo -e "${GREEN}✓ PASS${RESET}"
    TESTS_PASSED=$((TESTS_PASSED + 1))
}

fail() {
    echo -e "${RED}✗ FAIL: $1${RESET}"
    TESTS_FAILED=$((TESTS_FAILED + 1))
}

# Test function
test_something() {
    print_test "Description of test"
    # Test code
    [[ condition ]] && pass || fail "Reason"
}
```

---

## Running Tests

### Local Testing

```bash
# Run full test suite
./tests/simple_test.sh

# Check exit code
echo $?  # 0 = all passed, 1 = some failed
```

### CI/CD Mock (Pre-Push Validation)

Before pushing changes, run the CI/CD mock to ensure tests will pass on GitHub Actions:

```bash
# Mock CI/CD runner (Ubuntu + macOS)
echo "=== Mock CI/CD Runner: Ubuntu ===" && \
shellcheck symlinkit && \
./tests/simple_test.sh && \
echo "✅ Ubuntu runner would PASS"
```

**This validates**:
- Bash syntax (shellcheck)
- All tests pass
- CI/CD will succeed

### GitHub Actions

Tests run automatically on:
- Pull requests to `main`
- Pushes to `main`

**Workflow**: `.github/workflows/test.yml`

**Test matrix**:
- `ubuntu-latest`
- `macos-latest`

---

## Test Coverage

### Current Tests (v2.0)

The test suite includes 26+ comprehensive tests:

**Basic Commands**:
- Version flag
- Help flag

**CRUD Operations**:
- Create mode (dry-run and actual)
- Create mode (fail if exists)
- Overwrite mode (dry-run and actual)
- Merge mode (dry-run and actual)
- Delete mode (dry-run and actual)
- Delete preserves source file

**Recursive Operations**:
- Recursive delete (dry-run)
- Recursive delete (skip all)
- Recursive delete (delete all)
- Recursive delete preserves source
- Recursive delete with [a]ll option

**Flag Chaining**:
- `-cr` (create recursive)
- `-or` (overwrite recursive)
- `-dr` (delete recursive)

**Inspection Tools**:
- List mode
- Broken mode
- Fix-broken mode with [a]ll delete option
- Fix-broken dry-run with [a]ll delete
- List with no symlinks (no false positive)

---

## Adding New Tests

### Test Development Workflow

1. **Identify the feature** to test
2. **Write the test** following existing patterns
3. **Run locally** to verify it works
4. **Run CI/CD mock** to ensure cross-platform compatibility
5. **Submit PR** with test included

### Example: Adding a New Test

```bash
# In tests/simple_test.sh

print_test "New feature description"
output=$("$SYMLINKIT" --new-feature 2>&1)
assert_contains "$output" "expected output"
```

### Test Naming

Use clear, descriptive test names:

```bash
print_test "Create mode dry-run"                    # Good
print_test "Test 1"                                  # Bad

print_test "Delete preserves source file"           # Good
print_test "Check delete"                            # Bad
```

---

## Best Practices

### 1. Test One Thing

Each test should verify a single behavior:

```bash
# GOOD: One test per behavior
print_test "Create mode succeeds with valid paths"
print_test "Create mode fails if destination exists"

# BAD: Multiple behaviors in one test
print_test "Create mode works"
```

### 2. Clean Up Temp Files

Always clean up temporary test files:

```bash
setup_test_env() {
    rm -rf "$TEST_DIR"
    mkdir -p "$TEST_DIR"/{source,dest}
}

cleanup_test_env() {
    rm -rf "$TEST_DIR"
}

# Ensure cleanup runs
trap cleanup_test_env EXIT
```

### 3. Use Descriptive Assertions

```bash
# GOOD: Clear failure message
[[ -L "$link" ]] && pass || fail "Link not created"

# BAD: Vague message
[[ -L "$link" ]] && pass || fail "Failed"
```

### 4. Test Edge Cases

Include tests for edge cases and error conditions:

```bash
print_test "Create mode (fail if exists)"
output=$("$SYMLINKIT" -c source dest 2>&1 || true)
assert_contains "$output" "exists"
```

### 5. Platform Compatibility

Ensure tests work on macOS (Bash 3.2):

```bash
# ❌ BAD: Uses mapfile (Bash 4+)
mapfile -t items < <(command)

# ✅ GOOD: Uses while read (Bash 3.2+)
items=()
while IFS= read -r line; do
  items+=("$line")
done < <(command)
```

---

## Troubleshooting

### Test Failures

**Local tests pass, CI fails**:
- Run CI/CD mock locally
- Check for Bash 4+ features (macOS uses 3.2)
- Verify shellcheck passes

**Intermittent failures**:
- Check for race conditions
- Ensure proper cleanup between tests
- Verify temp directory uniqueness

### Debugging Tests

```bash
# Run with verbose output
bash -x ./tests/simple_test.sh

# Run specific section
bash -c 'source tests/simple_test.sh && test_symlink_operations'

# Check test environment
echo "TEST_DIR: $TEST_DIR"
ls -la "$TEST_DIR"
```

---

## Continuous Integration

### GitHub Actions Workflow

```yaml
name: Tests
on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

jobs:
  test:
    name: Test on ${{ matrix.os }}
    runs-on: ${{ matrix.os }}
    strategy:
      matrix:
        os: [ubuntu-latest, macos-latest]
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Install dependencies (Ubuntu)
        if: runner.os == 'Linux'
        run: |
          sudo apt-get update
          sudo apt-get install -y shellcheck

      - name: Install dependencies (macOS)
        if: runner.os == 'macOS'
        run: |
          brew install shellcheck coreutils

      - name: Run shellcheck
        run: shellcheck symlinkit

      - name: Run test suite
        run: ./tests/simple_test.sh
```

---

## Test Guidelines Summary

**Required for all contributions**:
1. ✅ Run shellcheck: `shellcheck symlinkit`
2. ✅ Run test suite: `./tests/simple_test.sh`
3. ✅ Run CI/CD mock (validates cross-platform)
4. ✅ Add tests for new features
5. ✅ Update tests if behavior changes

**Bash compatibility**:
- ✅ Use Bash 3.2+ compatible features only
- ❌ No `mapfile`, associative arrays, or Bash 4+ features

---

## Next Steps

- **[[Contributing]]** - Guidelines for contributing with test requirements
- **[[API Reference]]** - Understanding what to test
- **[[Symlink Modes]]** - Features that need test coverage
