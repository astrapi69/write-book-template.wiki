### 🧭 Overview

This repository includes a **Makefile** that standardizes development, testing, and release tasks.  
All commands run inside the Poetry-managed virtual environment (`.venv/`) and integrate cleanly with pre-commit hooks.

Run:

```bash
make help
```

to see all available targets.

* * *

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
    
* Git hooks for linting and type checking
    

To reinstall everything cleanly:

```bash
make clean-venv
make setup
```

* * *

### 🧹 Code Quality

| Command | Description |
| --- | --- |
| `make fix` | Auto-fix Python code (Ruff + Black) |
| `make fix-all` | Full cleanup: Ruff, Black, Codespell, Markdownlint |
| `make lint` | Run all linters without modifying files |
| `make typecheck` | Run MyPy via pre-commit hook |
| `make precommit` | Execute all pre-commit checks manually |

* * *

### 🧪 Testing

| Command | Description |
| --- | --- |
| `make test` | Run pytest with coverage report |
| `make test-fast` | Run tests quickly (no coverage) |

Coverage output is generated as `coverage.xml` (used by CI).

* * *

### 📦 Build & Export

| Command | Description |
| --- | --- |
| `make export` | Export all book formats (PDF, EPUB, DOCX) |

This uses the internal `full-export` script and applies your manuscript pipeline.

* * *

### 🧼 Cleanup

| Command | Description |
| --- | --- |
| `make clean` | Remove caches and build artifacts |
| `make clean-venv` | Remove the Poetry virtual environment |

* * *

### 🧩 Notes

* Markdownlint uses **npx**, so `npm` must be installed.
    
* The Makefile ensures consistent developer experience on Linux, macOS, and CI.
    
* All hooks run through **pre-commit** to guarantee reproducible results locally and in GitHub Actions.
    

* * *