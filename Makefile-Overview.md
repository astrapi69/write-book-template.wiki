# 🧭 Overview

This repository includes a **Makefile** that standardizes development, testing, formatting, exporting, and project initialization.
All commands run inside the Poetry-managed virtual environment (`.venv/`) and integrate cleanly with **pre-commit hooks**.

Show all available targets:

```bash
make help
```

---

# ⚙️ Setup

Initialize a fresh environment:

```bash
make setup
```

This installs:

* Poetry
* pre-commit
* all development dependencies
* local `.venv/`
* Git hooks for linting, formatting, and type checking

To reinstall everything cleanly:

```bash
make clean-venv
make setup
```

---

# 🧹 Code Quality & Formatting

| Command          | Description                                                  |
| ---------------- | ------------------------------------------------------------ |
| `make format`    | Format code using **Black**                                  |
| `make lint`      | Run all linters (Ruff, Black check, Codespell, Markdownlint) |
| `make typecheck` | Run MyPy type analysis                                       |
| `make fix`       | Auto-fix Python code (Ruff + Black)                          |
| `make fix-all`   | Full cleanup (Ruff, Black, Codespell, Markdownlint)          |
| `make precommit` | Run the entire pre-commit pipeline                           |

---

# 🧪 Testing

| Command          | Description                                            |
| ---------------- | ------------------------------------------------------ |
| `make test`      | Run full test suite with coverage                      |
| `make test-fast` | Run tests without coverage (faster)                    |
| `make check`     | Run the full local pipeline (lint + typecheck + tests) |

---

# 📦 Book Export System

## All Formats

| Command              | Description                               |
| -------------------- | ----------------------------------------- |
| `make export-all`    | Export all formats **with default cover** |
| `make export-all-nc` | Export all formats **without cover**      |

Formats included: PDF, EPUB, DOCX, Markdown, HTML.

---

## Single Format Exports

| Command         | Description     |
| --------------- | --------------- |
| `make ebook`    | Export EPUB     |
| `make pdf`      | Export PDF      |
| `make docx`     | Export DOCX     |
| `make markdown` | Export Markdown |
| `make html`     | Export HTML     |

Arguments can be passed:

```bash
make ebook ARGS="--output-file=mybook --lang=en"
```

---

## Print Versions

| Command          | Description              |
| ---------------- | ------------------------ |
| `make paperback` | Export paperback version |
| `make hardcover` | Export hardcover version |

---

## Comic Exports

```bash
make comic-html
make comic-pdf
```

---

# 🏗️ Project Initialization

Initialize a new book project:

```bash
make init-bp
```

Alias:

```bash
make init-project
```

Creates the full directory and metadata structure.

---

# 🧼 Cleanup

| Command           | Description                           |
| ----------------- | ------------------------------------- |
| `make clean`      | Remove caches and build artifacts     |
| `make clean-venv` | Remove the Poetry virtual environment |

---

# 🛠️ Troubleshooting

Below are common issues you may encounter and how to fix them.

---

## **1. Pre-commit fails: “Black reformatted files”**

Example output:

```
black..............................................................Failed
- hook id: black
- files were modified by this hook
reformatted tests/test_shortcuts_export_passthrough.py
```

### ✅ **Cause**

Black automatically reformatted code during a pre-commit check.
When this happens, the commit is **intentionally blocked** so you don’t commit unformatted code.

### ✅ **Fix**

1. Stage the changes Black made:

```bash
git add .
```

2. Commit again:

```bash
git commit
```

### 💡 Tip

Run this before committing to avoid the interruption:

```bash
make fix
# or even stronger:
make fix-all
```

---

## **2. “markdownlint: npx not found”**

This happens when you do not have Node.js installed.

### Fix:

Install Node:

**Ubuntu/Debian**

```bash
sudo apt install nodejs npm
```

**Arch**

```bash
sudo pacman -S nodejs npm
```

**macOS**

```bash
brew install node
```

---

## **3. “poetry: command not found”**

Install Poetry:

```bash
curl -sSL https://install.python-poetry.org | python3 -
```

Ensure `$HOME/.local/bin` is in your PATH:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

---

## **4. Virtual environment corrupted or inconsistent**

Symptoms:

* Poetry fails to install packages
* pre-commit hooks behave inconsistently
* tests fail without reason

### Fix:

```bash
make clean-venv
make setup
```

A full reset usually resolves everything.

---

## **5. Export commands fail with ‘Invalid options for full_export_book.py’**

Your new export system validates all incoming CLI flags.

### Fix:

* Remove unsupported flags
* Or use:

```bash
ARGS="--strict-opts"
```

to fail hard and see exactly which flags are incorrect.

You can inspect all allowed options via:

```bash
poetry run list-allowed-opts
```

---

## **6. Make does not pick up new targets**

This can happen if your shell caches completion or an old Makefile.

### Fix:

```bash
make help
```

If the new target appears here, everything is fine.
If not:

```bash
rm -f .make*
exec $SHELL
```

---

## **7. File watchers or IDE tools complain about Markdownlint**

If your system auto-formats Markdown but doesn’t support all Markdownlint rules, disable auto-formatting for `.md` in your IDE or configure `.markdownlint.json`.

---
