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
poetry run python scripts/make_tag_message.py --help
```

---

## 🚀 Quick Start

### Interactive Flow (Recommended)
```bash
poetry run python scripts/make_tag_message.py --interactive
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
poetry run python scripts/make_tag_message.py \
  --branch develop-de \
  --tag v1.6.2-de \
  --dry-run
```

### Auto-Detect Last Tag
```bash
poetry run python scripts/make_tag_message.py \
  --branch develop-de \
  --tag v1.6.2-de \
  --since-tag auto
```

---

## 🎯 Key Improvements

### 🛡️ **Reliability Fixes**
- **Smart filtering**: Uses improved pretty format by default that enables reliable commit filtering regardless of user configuration
- **Preflight checks**: Validates tag existence (local/remote), message file content, commit counts before execution
- **Better error handling**: Clearer messages with actionable guidance

### 🎨 **Enhanced User Experience** 
- **Dry run mode**: `--dry-run` shows exactly what would be executed without making changes
- **Auto-stub creation**: Creates empty `TAGMSG_<tag>.txt` file to guide next steps
- **Built-in templates**: German (`de`) and English (`en`) templates with different section structures
- **Auto-range detection**: `--since-tag auto` automatically finds the last tag on the branch

### ⚡ **Performance & Scale**
- **Reduced patch context**: `--patches=brief` uses `-U1` for smaller diffs
- **Commit limits**: `--max-commits` prevents runaway operations on large ranges
- **Smart categorization**: JSON output groups commits by likely impact area

### 🔧 **Developer Experience**
- **Isolated git operations**: Clean `GitOperations` class for better testing
- **Modular log processing**: `LogProcessor` class handles filtering and categorization
- **Type hints throughout**: Full typing support for better IDE experience
- **Comprehensive options**: Fine-grained control over every aspect

---

## 📋 Complete Options Reference

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `--interactive` | flag | `False` | Guided prompts with smart suggestions |
| `--dry-run` | flag | `False` | Preview operations without executing |
| `--branch` | str | `develop-de` | Branch to read history from |
| `--tag` | str | **required** | Tag name (e.g., `v1.6.2-de`) |
| `--range` | str | — | Git rev range (`v1.6.1-de..develop-de`) |
| `--since-tag` | str | — | Use `auto` to detect last tag |
| `--pretty` | str | reliable format | Git log format (auto-includes `Subject:`) |
| `--patches` | choice | `none` | Include diffs: `none`, `brief` (-U1), `full` (-p) |
| `--max-commits` | int | unlimited | Maximum commits to process |
| `--since` | str | — | Date filter (e.g., `2025-08-01`) |
| `--exclude` | list | `["chore","merge","wip"]` | Subject patterns to filter out |
| `--template` | choice | `de` | Built-in template: `de` or `en` |
| `--template-file` | str | — | Custom template file path |
| `--emit-json` | flag | `False` | Generate categorized commit JSON |
| `--auto-stub` | flag | `False` | Create empty `TAGMSG_<tag>.txt` |
| `--output-dir` | str | `dist/releases` | Output directory |
| `--message-file` | str | auto-detected | Tag message file for `--create-tag` |
| `--create-tag` | flag | `False` | Create annotated tag |
| `--push` | flag | `False` | Push created tag to origin |

---

## 📚 Usage Examples

### Basic History Export
```bash
poetry run python scripts/make_tag_message.py \
  --branch develop-de \
  --tag v1.6.2-de
```

### Range with Auto-Detection
```bash
poetry run python scripts/make_tag_message.py \
  --branch develop-de \
  --tag v1.6.2-de \
  --since-tag auto \
  --template en
```

### Advanced Filtering & JSON Output
```bash
poetry run python scripts/make_tag_message.py \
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
poetry run python scripts/make_tag_message.py \
  --branch develop-de \
  --tag v1.6.2-de \
  --since-tag auto \
  --auto-stub

# 2. [Edit TAGMSG_v1.6.2-de.txt with AI output]

# 3. Create and push tag
poetry run python scripts/make_tag_message.py \
  --branch develop-de \
  --tag v1.6.2-de \
  --create-tag \
  --push
```

### Custom Template
```bash
poetry run python scripts/make_tag_message.py \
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
poetry run python scripts/make_tag_message.py \
  --branch develop-de \
  --tag v1.6.2-de \
  --since-tag auto \
  --auto-stub \
  --dry-run  # Check first
```

### 2. **Review & Execute**
Remove `--dry-run` and run again:
```bash
poetry run python scripts/make_tag_message.py \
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
poetry run python scripts/make_tag_message.py \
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
poetry run python scripts/make_tag_message.py \
  --branch "$BRANCH" \
  --tag "$TAG_NAME" \
  --range "$PREV_TAG..$BRANCH" \
  --template "$EDITION" \
  --emit-json \
  --auto-stub

# Later: create tag (manual gate)
poetry run python scripts/make_tag_message.py \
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

### **Filtering Issues**
- **Problem**: Exclude patterns don't work
- **Solution**: Script now uses reliable default format with `Subject:` headers

### **Large Repository Performance**
- **Problem**: Script is slow on large ranges
- **Solution**: Use `--max-commits 200` and `--patches=brief` or `--patches=none`

### **Tag Creation Failures**
- **Problem**: `--create-tag` fails with unclear error
- **Solution**: Use `--dry-run` first to validate all preconditions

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
poetry run python scripts/make_tag_message.py \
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
poetry run python scripts/make_tag_message.py \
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
poetry run python scripts/make_tag_message.py \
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
poetry run mypy scripts/make_tag_message.py

# Run tests
poetry run pytest tests/test_make_tag_message.py

# Format code  
poetry run ruff format scripts/make_tag_message.py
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

## 💡 Advanced Tips

### **Template Customization**
Create templates for different audiences:
```bash
# Technical changelog  
--template-file templates/technical.md.tmpl

# Marketing release notes
--template-file templates/marketing.md.tmpl

# Security-focused updates
--template-file templates/security.md.tmpl
```

### **Commit Categorization**
Use JSON output to analyze patterns:
```bash
poetry run python scripts/make_tag_message.py \
  --emit-json \
  --tag analysis-$(date +%Y%m%d)
  
# Analyze with jq
cat dist/releases/COMMITS_*.json | jq '.categories | to_entries | map({key: .key, count: (.value | length)})'
```

### **Multi-Branch Workflows**
```bash
# Compare branches
poetry run python scripts/make_tag_message.py --branch develop-de --tag temp-de --emit-json
poetry run python scripts/make_tag_message.py --branch develop-en --tag temp-en --emit-json

# Generate unified release notes
poetry run python scripts/merge_releases.py temp-de temp-en
```