### 🧭 Overview

This repository includes a **Makefile** that standardizes development, testing, formatting, and release tasks.
All commands run inside the Poetry-managed virtual environment (`.venv/`) and integrate cleanly with **pre-commit hooks**.

Run:

```bash
make help
```

to see all available targets.

---

### ⚙️ Setup

Initialize a fresh environment:

```bash
make setup
```

This installs:

* Poetry
* pre-commit
* all development dependencies
* local `.venv/` environment
* Git hooks for linting, formatting, and type checking

To reinstall everything cleanly:

```bash
make clean-venv
make setup
```

---

### 🧹 Code Quality & Formatting

| Command          | Description                                                         |
| ---------------- | ------------------------------------------------------------------- |
| `make format`    | Run **Black**, **Ruff**, and **MyPy** — the full local quality pass |
| `make lint`      | Run Ruff and other linters without modifying files                  |
| `make typecheck` | Run MyPy type analysis only                                         |
| `make fix`       | Auto-fix Python code (Ruff + Black)                                 |
| `make fix-all`   | Full cleanup (Ruff, Black, Codespell, Markdownlint)                 |
| `make precommit` | Execute all pre-commit checks manually                              |

🪶 **Tip:**
`make format` ensures code passes all pre-commit checks *before* committing, so you can push successfully on the first try.

---

### 🧪 Testing

| Command          | Description                                         |
| ---------------- | --------------------------------------------------- |
| `make test`      | Run full test suite with coverage                   |
| `make test-fast` | Run tests quickly (no coverage)                     |
| `make check`     | Run full local pipeline: format + typecheck + tests |

Coverage output is generated as `coverage.xml` (used by CI).

---

### 📦 Build & Export

| Command       | Description                                     |
| ------------- | ----------------------------------------------- |
| `make export` | Export all book formats (PDF, EPUB, DOCX, HTML) |

This uses the internal `full_export_book.py` script and validates outputs (PDF, EPUB, DOCX, HTML).

---

### 🧼 Cleanup

| Command           | Description                           |
| ----------------- | ------------------------------------- |
| `make clean`      | Remove caches and build artifacts     |
| `make clean-venv` | Remove the Poetry virtual environment |

---

### 🧩 Notes

* **Black**, **Ruff**, and **MyPy** run as pre-commit hooks and inside CI.
* `pre-commit install` ensures all checks run automatically on `git commit`.
* Markdownlint uses **npx**, so `npm` must be installed.
* The Makefile ensures consistent developer experience on Linux, macOS, and GitHub Actions.

---
