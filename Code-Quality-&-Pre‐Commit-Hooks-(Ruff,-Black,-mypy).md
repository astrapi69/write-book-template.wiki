### Overview

This page explains how **code quality, linting, and formatting** are enforced in the `write-book-template` repository.
The system is powered by **Poetry**, **pre-commit**, and several specialized tools:

| Tool                    | Purpose                                                     |
| ----------------------- | ----------------------------------------------------------- |
| 🧹 **Ruff**             | Fast Python linter & autofixer                              |
| 🖤 **Black**            | Opinionated Python code formatter                           |
| 🧠 **mypy**             | Static type checker                                         |
| 📝 **markdownlint**     | Ensures Markdown style consistency                          |
| 🔤 **codespell**        | Detects common spelling mistakes                            |
| 🧾 **gitleaks**         | Scans for accidentally committed secrets                    |
| 🧩 **pre-commit-hooks** | Hygiene checks: JSON/YAML validation, whitespace, EOL, etc. |

---

### ⚙️ Project Configuration

Your pre-commit configuration lives in:

```
.pre-commit-config.yaml
```

Excerpt from the actual file in this repo:

```yaml
repos:
  # --- Python Linting / Formatting ------------------------------------------
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.6.9
    hooks:
      - id: ruff
        args: [--fix]

  - repo: https://github.com/psf/black
    rev: 24.8.0
    hooks:
      - id: black
        language_version: python3

  - repo: https://github.com/pre-commit/mirrors-mypy
    rev: v1.11.1
    hooks:
      - id: mypy
        additional_dependencies:
          - types-PyYAML
          - types-toml
          - types-requests
        args: ["--ignore-missing-imports", "--follow-imports=silent", "--show-error-codes"]

  # --- Markdown & Spelling --------------------------------------------------
  - repo: https://github.com/igorshubovych/markdownlint-cli
    rev: v0.41.0
    hooks:
      - id: markdownlint

  - repo: https://github.com/codespell-project/codespell
    rev: v2.3.0
    hooks:
      - id: codespell
        args: ["--ignore-words=.codespellignore"]

  # --- Security / Secrets ---------------------------------------------------
  - repo: https://github.com/zricethezav/gitleaks
    rev: v8.18.4
    hooks:
      - id: gitleaks
        args: ["--staged"]

  # --- Misc / Hygiene -------------------------------------------------------
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v4.6.0
    hooks:
      - id: check-yaml
      - id: check-json
      - id: end-of-file-fixer
      - id: trailing-whitespace
      - id: check-added-large-files
```

---

### 🧰 Installation via Poetry

First, ensure all dev tools are installed:

```bash
poetry install
```

Then initialize the hooks locally:

```bash
poetry run pre-commit install
```

You can verify installation with:

```bash
poetry run pre-commit run --all-files
```

---

### 🧩 Manual Usage

You can run any of these tools directly through Poetry:

| Task                 | Command                                 |
| -------------------- | --------------------------------------- |
| Lint & auto-fix code | `poetry run ruff check . --fix`         |
| Format code          | `poetry run black .`                    |
| Type-check           | `poetry run mypy scripts/`              |
| Check Markdown       | `poetry run markdownlint .`             |
| Spellcheck           | `poetry run codespell .`                |
| Secret scan          | `poetry run gitleaks detect --source .` |

---

### 🪄 Typical Developer Workflow

1. Write or modify Python/Markdown code.
2. Stage your changes:

   ```bash
   git add .
   ```
3. When committing, pre-commit automatically runs:

   * Ruff (lint + fix)
   * Black (format)
   * mypy (type check)
   * markdownlint, codespell, gitleaks, etc.
4. If any check fails, your commit is blocked until fixed.

---

### 🧾 Integrating with CI (optional)

Add this job to `.github/workflows/ci.yml` to enforce the same checks in GitHub Actions:

```yaml
- name: Run pre-commit checks
  run: poetry run pre-commit run --all-files --show-diff-on-failure
```

This ensures local commits and CI pipelines stay consistent.

---

### 🧠 Tips

* Run **`pre-commit autoupdate`** periodically to update hook versions.
* Run **`poetry run ruff --fix`** and **`poetry run black .`** before committing large changes.
* Use **`poetry run pytest -q`** to confirm tests pass before pushing.

---

### 📚 Related Wiki Pages

* [Test Coverage](https://github.com/astrapi69/write-book-template/wiki/Test-Coverage)
* [Generate AI-ready Tag Messages](https://github.com/astrapi69/write-book-template/wiki/Generate-AI-ready-tag-messages)
* [Removing Bold Markers from Markdown Headers](https://github.com/astrapi69/write-book-template/wiki/Removing-Bold-Markers-from-Markdown-Headers)

---
