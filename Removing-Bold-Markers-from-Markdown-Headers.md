### Overview

**`unbold_md_headers.py`** is a command-line utility that removes Markdown bold markers (`**...**`) from header lines — for example:

```markdown
### **From Paper to Practice**
```

becomes

```markdown
### From Paper to Practice
```

This keeps Markdown headers consistent and avoids unwanted double emphasis.
The script is safe, fast, and works perfectly in automation pipelines (e.g. Pandoc, GitHub Pages, or book-generation scripts).

---

### 💡 Why This Script Exists

When Markdown is generated automatically (e.g. from AI models, converters, or copy-pasted sources), it often includes bold text in headers.
While visually harmless, it breaks Markdown formatting and semantic consistency.

Example before cleanup:

```markdown
# **Introduction**
### **From Paper to Practice**
```

After cleanup:

```markdown
# Introduction
### From Paper to Practice
```

---

### 🛠️ Features

| Feature                   | Description                                                |
| ------------------------- | ---------------------------------------------------------- |
| 🎯 **Header detection**   | Detects and fixes Markdown headers (`#` to `######`) only. |
| ⚙️ **Level filtering**    | Limit cleanup to specific header levels (e.g. `###` only). |
| 📂 **Paths support**      | Process one file, multiple files, or entire directories.   |
| 🔁 **Recursive scan**     | Optionally search through subdirectories.                  |
| 💾 **Backup safety**      | Optionally create `.bak` backups of changed files.         |
| 🧪 **Dry-run mode**       | Preview all changes before applying them.                  |
| 🗂️ **Custom extensions** | Works with `.md`, `.markdown`, `.mdx`, or any extension.   |

---

### 🚀 Installation & Setup

You can use the script directly with Python, or make it a global Poetry CLI command.

#### Option 1 – Run directly

```bash
python scripts/unbold_md_headers.py [options]
```

#### Option 2 – Poetry integration

Add this to your `pyproject.toml`:

```toml
[tool.poetry.scripts]
unbold-md-headers = "scripts.unbold_md_headers:main"
```

Reinstall dependencies:

```bash
poetry install
```

Then use it anywhere inside your Poetry environment:

```bash
poetry run unbold-md-headers [options]
```

---

### ⚙️ Command-line Arguments

#### **Positional argument: `paths`**

| Parameter | Description                                                                                                 |
| --------- | ----------------------------------------------------------------------------------------------------------- |
| `paths`   | One or more file or directory paths to process. If omitted, the current directory (`.`) is used by default. |

**Examples:**

```bash
# Single file
unbold-md-headers manuscript/chapter01.md

# Multiple specific files
unbold-md-headers intro.md appendix.md

# Whole directory (non-recursive)
unbold-md-headers ./docs
```

---

#### **Options**

| Option              | Description                                                                               |
| ------------------- | ----------------------------------------------------------------------------------------- |
| `-r`, `--recursive` | Recursively scan all subdirectories.                                                      |
| `-e`, `--ext`       | Comma-separated list of file extensions to include. Default: `.md,.markdown`.             |
| `-L`, `--levels`    | Restrict cleanup to certain header levels (e.g. `3` or `2,3,4`). Default: all levels 1–6. |
| `--dry-run`         | Preview changes without writing to disk.                                                  |
| `--no-backup`       | Skip creation of `.bak` backups for modified files.                                       |
| `--encoding`        | File encoding (default: `utf-8`).                                                         |

---

### 🧭 Examples

#### 1. Clean all Markdown files recursively

```bash
unbold-md-headers -r
```

#### 2. Preview changes only (dry run)

```bash
unbold-md-headers -r --dry-run
```

#### 3. Restrict cleanup to H3 headers

```bash
unbold-md-headers -r -L 3
```

#### 4. Process a **single Markdown file**

```bash
unbold-md-headers docs/chapter05.md
```

#### 5. Process **multiple specific files**

```bash
unbold-md-headers intro.md summary.md
```

#### 6. Include `.mdx` files

```bash
unbold-md-headers -r -e .md,.mdx
```

#### 7. Disable backups for CI automation

```bash
unbold-md-headers -r --no-backup
```

---

### 🧪 Running Tests

All unit tests are stored in `tests/test_unbold_md_headers.py`.

Run with Poetry:

```bash
poetry run pytest --cov=scripts.unbold_md_headers --cov-report=term-missing
```

Or without coverage:

```bash
poetry run pytest -q
```

---

### 🧰 Integrating into Your Build Pipeline

Add the following step before your export or build command (e.g. in `Makefile`, `full_export_book.py`, or CI workflow):

```bash
poetry run unbold-md-headers -r --no-backup
```

This guarantees that all Markdown headers are clean before converting to PDF, EPUB, or HTML.

---

### 🧾 License

This script is distributed under the same license as the repository (e.g. MIT License).
No third-party dependencies are required — it runs entirely on the Python standard library.

---
