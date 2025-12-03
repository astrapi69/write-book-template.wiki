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

💡 **Tip:**
Running `make fix-all` before committing ensures your code passes all CI and pre-commit validations.

---

# 🧪 Testing

| Command          | Description                                            |
| ---------------- | ------------------------------------------------------ |
| `make test`      | Run full test suite with coverage                      |
| `make test-fast` | Run tests without coverage (faster)                    |
| `make check`     | Run the full local pipeline (lint + typecheck + tests) |

Coverage output is generated as `coverage.xml` for CI integration.

---

# 📦 Book Export System

The Makefile provides convenient shortcuts for exporting books using your `export_*` Poetry scripts.

## **All Formats**

| Command              | Description                               |
| -------------------- | ----------------------------------------- |
| `make export-all`    | Export all formats **with default cover** |
| `make export-all-nc` | Export all formats **without cover**      |

These call:

* `poetry run export-all-with-cover`
* `poetry run export-all`

Formats included: **PDF, EPUB, DOCX, Markdown, HTML**.

---

## **Single Format Exports**

| Command         | Description                 |
| --------------- | --------------------------- |
| `make ebook`    | Export EPUB (standard EPUB) |
| `make pdf`      | Export PDF                  |
| `make docx`     | Export DOCX                 |
| `make markdown` | Export Markdown             |
| `make html`     | Export HTML                 |

Example with parameters:

```bash
make ebook ARGS="--output-file=mybook --lang=en"
```

---

## **Print Versions**

| Command          | Description                  |
| ---------------- | ---------------------------- |
| `make paperback` | Export print-ready paperback |
| `make hardcover` | Export print-ready hardcover |

Example:

```bash
make paperback ARGS="--output-file=mybook-pb"
```

---

## **Comic Export**

If you use the comic pipeline:

| Command           | Description          |
| ----------------- | -------------------- |
| `make comic-html` | Export comic as HTML |
| `make comic-pdf`  | Export comic as PDF  |

---

# 🏗️ Project Initialization

Initialize a new book project structure:

```bash
make init-bp
```

Alias:

```bash
make init-project
```

This invokes:

```
poetry run init-bp
```

and generates:

* manuscript structure
* metadata
* config files
* assets folders
* scripts & tests scaffolding

---

# 🧼 Cleanup

| Command           | Description                           |
| ----------------- | ------------------------------------- |
| `make clean`      | Remove caches and build artifacts     |
| `make clean-venv` | Remove the Poetry virtual environment |

Useful when resetting your development environment.

---

# 🧩 Notes

* All commands run inside Poetry’s virtualenv.
* Pre-commit hooks enforce code style and type safety automatically on commit.
* Markdownlint uses `npx`, so Node.js must be installed.
* The Makefile ensures consistent developer workflow across Linux, macOS, and CI.

---
