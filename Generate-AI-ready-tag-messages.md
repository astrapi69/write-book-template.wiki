# 🏷️ make_tag_message.py — Generate AI‑ready tag messages from git history

**Enhanced version** with improved reliability, built-in templates, preflight checks, and streamlined workflow.

This tool helps you:

1. **Export curated git history** with reliable filtering
2. **Generate AI prompts** using built-in or custom templates
3. **Create and push annotated git tags** with comprehensive safety checks
4. **Categorize commits** into JSON summaries for analysis

Works **non‑interactively** (perfect for CI) and **interactively** (guided questions with smart defaults).

---

## ✅ Prerequisites

- Git repository with the history you want to tag
- Python 3.10+ (managed by Poetry)
- Optional (for nicer prompts): `questionary`

**Install optional dependency:**

```bash
poetry add questionary
```

**Run with Poetry:**

```bash
poetry run make-tag-message --help
```

---

## 📦 Options to run the Script

The `make_tag_message.py` script is part of the [write-book-template](https://github.com/astrapi69/write-book-template)
repository and offers two convenient ways to run it:

**Option 1: Poetry Command (Recommended)**

```bash
# After installation, use the clean command
poetry run make-tag-message --interactive
```

**Option 2: Direct Script Execution**

```bash
# Traditional Python script approach
poetry run make-tag-message --interactive
```

**Both methods work identically** - choose whichever fits your preference!

---

## 🚀 Quick Start

### Interactive Flow (Recommended)

```bash
poetry run make-tag-message --interactive
```

The improved interactive mode asks intelligent questions with smart defaults:

- Branch (default: `develop-de`)
- Tag name (e.g., `v1.6.2-de`)
- Commit range options (full branch, auto-detect last tag, custom range, since date)
- Template selection (German/English editions)
- Advanced options (patches, commit limits, JSON output)
- Tag creation and push workflow

### Dry Run (Check Everything First)

```bash
poetry run make-tag-message \
  --branch develop-de \
  --tag v1.6.2-de \
  --dry-run
```

### Auto-Detect Last Tag

```bash
poetry run make-tag-message \
  --branch develop-de \
  --tag v1.6.2-de \
  --since-tag auto
```

---

## 🎯 Key Improvements

### 🛡️ **Reliability Fixes**

- **Bulletproof filtering**: Uses improved pretty format by default that enables reliable commit filtering regardless of
  user configuration
- **Accurate preflight checks**: Fixed false positives in remote tag detection - now only warns when tags actually exist
- **Robust subject extraction**: Enhanced fallback logic handles edge cases in git log formats
- **Filename safety**: Sanitizes special characters in branch names and ranges (e.g., `feature/x..develop-de`)

### 🎨 **Enhanced User Experience**

- **Dry run mode**: `--dry-run` shows exactly what would be executed without making changes (exits with 0 for CI
  compatibility)
- **Auto-stub creation**: Creates empty `TAGMSG_<tag>.txt` file to guide next steps (with `--force-stub` to overwrite)
- **Built-in templates**: German (`de`) and English (`en`) templates with different section structures
- **Auto-range detection**: `--since-tag auto` automatically finds the last tag using predictable sort order
- **Parameter echoing**: Shows resolved git log parameters before execution for better debugging

### ⚡ **Performance & Scale**

- **Proper patch modes**: `--patches=brief` uses `-U1`, `--patches=full` uses `-p`, `--patches=none` (default)
- **Commit limits**: `--max-commits` prevents runaway operations with truncation notes in prompts
- **Smart categorization**: JSON output groups commits by likely impact area
- **UTF-8 enforcement**: Prevents encoding issues with non-ASCII characters

### 🔧 **Developer Experience**

- **Isolated git operations**: Clean `GitOperations` class with proper error handling
- **Modular log processing**: `LogProcessor` class handles filtering and categorization
- **Full type hints**: Complete typing support for better IDE experience
- **Comprehensive validation**: Checks tag existence, file content, commit ranges with actionable remediation advice

---

## 📋 Complete Options Reference

| Option            | Type   | Default                   | Description                                       |
|-------------------|--------|---------------------------|---------------------------------------------------|
| `--interactive`   | flag   | `False`                   | Guided prompts with smart suggestions             |
| `--dry-run`       | flag   | `False`                   | Preview operations without executing              |
| `--branch`        | str    | `develop-de`              | Branch to read history from                       |
| `--tag`           | str    | **required**              | Tag name (e.g., `v1.6.2-de`)                      |
| `--range`         | str    | —                         | Git rev range (`v1.6.1-de..develop-de`)           |
| `--since-tag`     | str    | —                         | Use `auto` to detect last tag                     |
| `--pretty`        | str    | reliable format           | Git log format (auto-includes `Subject:`)         |
| `--patches`       | choice | `none`                    | Include diffs: `none`, `brief` (-U1), `full` (-p) |
| `--max-commits`   | int    | unlimited                 | Maximum commits to process                        |
| `--since`         | str    | —                         | Date filter (e.g., `2025-08-01`)                  |
| `--exclude`       | list   | `["chore","merge","wip"]` | Subject patterns to filter out                    |
| `--template`      | choice | `de`                      | Built-in template: `de` or `en`                   |
| `--template-file` | str    | —                         | Custom template file path                         |
| `--emit-json`     | flag   | `False`                   | Generate categorized commit JSON                  |
| `--auto-stub`     | flag   | `False`                   | Create empty `TAGMSG_<tag>.txt`                   |
| `--force-stub`    | flag   | `False`                   | Overwrite existing stub files                     |
| `--output-dir`    | str    | `dist/releases`           | Output directory                                  |
| `--message-file`  | str    | auto-detected             | Tag message file for `--create-tag`               |
| `--create-tag`    | flag   | `False`                   | Create annotated tag                              |
| `--push`          | flag   | `False`                   | Push created tag to origin                        |

---

## 📚 Usage Examples

### Basic History Export

```bash
poetry run make-tag-message \
  --branch develop-de \
  --tag v1.6.2-de
```

### Range with Auto-Detection

```bash
poetry run make-tag-message \
  --branch develop-de \
  --tag v1.6.2-de \
  --since-tag auto \
  --template en
```

### Advanced Filtering & JSON Output

```bash
poetry run make-tag-message \
  --branch develop-de \
  --tag v1.6.2-de \
  --since "2025-08-01" \
  --patches brief \
  --max-commits 150 \
  --emit-json \
  --exclude chore merge wip build
```

### Complete Tag Creation Workflow

```bash
# 1. Generate prompt and stub
poetry run make-tag-message \
  --branch develop-de \
  --tag v1.6.2-de \
  --since-tag auto \
  --auto-stub

# 2. [Edit TAGMSG_v1.6.2-de.txt with AI output]

# 3. Create and push tag
poetry run make-tag-message \
  --branch develop-de \
  --tag v1.6.2-de \
  --create-tag \
  --push
```

### Custom Template

```bash
poetry run make-tag-message \
  --branch develop-de \
  --tag v1.6.2-de \
  --template-file templates/changelog.md.tmpl
```

---

## 🎨 Built-in Templates

### German Template (`--template de`)

- **Audience**: German edition readers (non-technical, brief technical notes OK)
- **Sections**: Content & Style, Imagery & Accessibility, Structure & Typography, Metadata & Build
- **Style**: Concise, concrete, production-focused

### English Template (`--template en`)

- **Audience**: End users and technical stakeholders
- **Sections**: Features & Content, User Experience, Technical Improvements, Infrastructure & Build
- **Style**: Value proposition focused, broader technical audience

### Custom Templates

Create your own template file with placeholders:

- `{branch}` - Branch name
- `{tag}` - Tag name
- `{version_label}` - Tag without 'v' prefix
- `{git_log}` - Filtered git log content

---

## 🔍 Preflight Checks

The enhanced version performs comprehensive checks before execution:

### ✅ **Safety Checks**

- Tag existence (local and remote repositories)
- Message file presence and content validation
- Branch and revision range verification

### ⚠️ **Performance Warnings**

- Large commit ranges (>1000 commits)
- Empty commit ranges
- Patch inclusion on large datasets

### 🎯 **Guidance**

- Suggests `--max-commits` for large ranges
- Recommends `--patches=brief` over `--patches=full`
- Validates message file before tag creation

---

## 📄 Generated Files

### Core Output Files

- **`<branch>-history*.txt`** — Filtered git log for AI consumption
- **`PROMPT_<tag>.md`** — Complete AI prompt (includes history)
- **`TAGMSG_<tag>.txt`** — Tag message (stub or final content)

### Optional Output Files

- **`COMMITS_<tag>.json`** — Categorized commit summary (with `--emit-json`)

### File Naming Examples

```
dist/releases/
├── develop-de-history.txt
├── PROMPT_v1.6.2-de.md
├── TAGMSG_v1.6.2-de.txt
└── COMMITS_v1.6.2-de.json
```

---

## 🧪 Step-by-Step Workflow

### 1. **Generate Prompt & History**

```bash
poetry run make-tag-message \
  --branch develop-de \
  --tag v1.6.2-de \
  --since-tag auto \
  --auto-stub \
  --dry-run  # Check first
```

### 2. **Review & Execute**

Remove `--dry-run` and run again:

```bash
poetry run make-tag-message \
  --branch develop-de \
  --tag v1.6.2-de \
  --since-tag auto \
  --auto-stub
```

### 3. **Create Tag Message**

- Open `dist/releases/PROMPT_v1.6.2-de.md`
- Copy/paste into your AI assistant
- Save AI output to `dist/releases/TAGMSG_v1.6.2-de.txt`

### 4. **Create & Push Tag**

```bash
poetry run make-tag-message \
  --branch develop-de \
  --tag v1.6.2-de \
  --create-tag \
  --push
```

### 5. **Verify Results**

```bash
git show v1.6.2-de          # View tag and message
git tag -l "*de" | tail -5   # List recent German tags
```

---

## 🏗️ CI/CD Integration

### Non-Interactive Usage

```bash
# Generate prompt and history only
poetry run make-tag-message \
  --branch "$BRANCH" \
  --tag "$TAG_NAME" \
  --range "$PREV_TAG..$BRANCH" \
  --template "$EDITION" \
  --emit-json \
  --auto-stub

# Later: create tag (manual gate)
poetry run make-tag-message \
  --branch "$BRANCH" \
  --tag "$TAG_NAME" \
  --create-tag \
  --push \
  --message-file "dist/releases/TAGMSG_$TAG_NAME.txt"
```

### Environment Variables Support

The script respects common environment variables:

- `GIT_BRANCH` → `--branch`
- `TAG_NAME` → `--tag`
- `OUTPUT_DIR` → `--output-dir`

---

## 🛡️ Safety Features

### **Tag Collision Prevention**

- Checks local and remote tag existence
- Warns before overwriting existing tags
- Interactive confirmation for destructive operations

### **Content Validation**

- Ensures message files are non-empty
- Validates tag name format
- Confirms branch/range validity

### **Graceful Degradation**

- Falls back to `input()` if `questionary` unavailable
- Handles missing git refs gracefully
- Provides actionable error messages

---

## ❗ Troubleshooting

### **Fixed: Remote Tag Detection**

- **Problem**: Script incorrectly warns "Tag exists on remote" even when it doesn't
- **Solution**: Now properly checks git ls-remote output for actual matches
- **Status**: ✅ **FIXED** - No more false positives

### **Fixed: Patch Mode Ignored**

- **Problem**: `--patches=brief` and `--patches=full` weren't respected
- **Solution**: Now properly applies `-U1` for brief and `-p` for full modes
- **Status**: ✅ **FIXED** - All patch modes work correctly

### **Fixed: Filename Safety**

- **Problem**: Branch names like `feature/x` break filename generation
- **Solution**: Sanitizes special characters to prevent filesystem issues
- **Status**: ✅ **FIXED** - Handles complex branch names safely

### **Template Customization**

- **Problem**: Need different output format
- **Solution**: Use `--template-file` with custom template containing `{git_log}` placeholder

### **Range Detection Issues**

- **Problem**: `--since-tag auto` doesn't find expected tag
- **Solution**: Specify pattern explicitly or use `--range` manually

---

## 🏃 Performance Tips

### **For Large Repositories**

```bash
# Limit scope and optimize for speed
poetry run make-tag-message \
  --branch develop-de \
  --tag v1.6.2-de \
  --since-tag auto \
  --max-commits 100 \
  --patches none \
  --exclude chore merge wip ci build
```

### **For Detailed Analysis**

```bash  
# Full context with categorization
poetry run make-tag-message \
  --branch develop-de \
  --tag v1.6.2-de \
  --since-tag auto \
  --patches brief \
  --emit-json \
  --template en
```

### **For CI Pipelines**

```bash
# Fast, reliable, minimal output
poetry run make-tag-message \
  --branch "$CI_BRANCH" \
  --tag "$RELEASE_TAG" \
  --range "$LAST_TAG..$CI_BRANCH" \
  --max-commits 500 \
  --patches none
```

---

## 🧰 Development & Testing

### **Recommended Setup**

```bash
# Install dev dependencies
poetry install --with dev

# Run type checking
poetry run mypy

# Run tests
poetry run pytest tests/test_make_tag_message.py

# Format code  
poetry run ruff format

# Use the Poetry command for testing
poetry run make-tag-message --help
```

### **Testing Individual Components**

```python
# Test log filtering
from scripts.make_tag_message import LogProcessor

filtered = LogProcessor.filter_log(raw_log, ["merge", "wip"])

# Test git operations
from scripts.make_tag_message import GitOperations

last_tag = GitOperations.get_last_tag("develop-de", "*-de")
```

---

## 🔗 Resources & Links

- **📁 Repository**: [astrapi69/write-book-template](https://github.com/astrapi69/write-book-template)
- **📜 **Source**: Part of the [manuscripta](https://github.com/astrapi69/manuscripta) library
- **📖 Wiki Documentation
  **: [Generate AI-ready tag messages](https://github.com/astrapi69/write-book-template/wiki/Generate-AI-ready-tag-messages)
- **🐛 Issues & Feature Requests**: [GitHub Issues](https://github.com/astrapi69/write-book-template/issues)
- **💡 Discussions**: [GitHub Discussions](https://github.com/astrapi69/write-book-template/discussions)

## 📝 Contributing

Found a bug or have a feature idea?

1. Check the [existing issues](https://github.com/astrapi69/write-book-template/issues)
2. Create a new issue with detailed information
3. Consider contributing a pull request

## 📄 License

Part of the [write-book-template](https://github.com/astrapi69/write-book-template) project. Check the repository for
license information.
