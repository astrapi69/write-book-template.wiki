# Converting Markdown Bullets to Typographic Bullets

This script replaces Markdown list markers (`-` or `*`) with the typographic bullet `•`, preserving structure and optionally adding Markdown hard-breaks (two trailing spaces).
It is designed to normalize Markdown formatting without touching fenced code blocks.

---

## Purpose

### What the script does

* Converts:

  * `- Item` → `• Item␠␠`
  * `* Item` → `• Item␠␠`
* Preserves **multi-line list items**
* Adds **hard-breaks** to all list lines (default)
* Ignores fenced code blocks (` ``` `)

### What it does not do

* Modify numbered lists (`1.` / `2.` …)
* Reformat nested lists beyond simple dash/star markers
* Perform semantic or structural Markdown interpretation

---

## Internal Logic

### Main function: `convert_bullets_in_text()`

```python
def convert_bullets_in_text(text: str, add_hard_break: bool = True) -> str:
```

Key mechanisms:

* Splits input into lines and processes them sequentially

* Detects bullet lines via regex:

  ```python
  r"^(\s*)([-*])\s+(.*)$"
  ```

* Tracks:

  * `in_list` – whether a list is active
  * `last_list_indent` – indentation of the current bullet
  * `in_code_block` – toggled by encountering ` ``` `

### List-processing rules

1. **New bullet line**
   Replace marker and optionally append hard-breaks.

2. **Continuation line**
   Treated as part of the bullet item if:

   * indentation increases
   * line is not empty

3. **List termination**
   Any unindented or empty line resets state.

4. **Code blocks**
   Everything inside ` ``` ` fences remains unchanged.

---

## Command-Line Usage

### Basic invocation

```bash
python3 scripts/replace_md_bullet_points.py <file-or-dir>
```

### Input types

* **Single file** → processed in place
* **Directory** → recursively processes all `*.md` files

### Examples

Process a single file:

```bash
python3 scripts/replace_md_bullet_points.py README.md
```

Process an entire directory tree:

```bash
python3 scripts/replace_md_bullet_points.py .
```

---

## Pre-Commit Integration (optional)

`.pre-commit-config.yaml` example:

```yaml
- repo: local
  hooks:
    - id: replace-md-bullet-points
      name: Replace Markdown bullet points with •
      entry: python3 scripts/replace_md_bullet_points.py .
      language: system
      types: [markdown]
```

Applies bullet normalization automatically before each commit.

---

## Test Suite

Tests are located in:

```
tests/test_replace_md_bullet_points.py
```

### Covered scenarios

1. **Simple dash/star bullets**
2. **Multi-line items**
3. **Correct list termination**
4. **Ignored code blocks**
5. **Indented lines without predecessor bullets**

Run tests:

```bash
pytest -q
```

---

## Installation as a Poetry CLI Tool

Add this to `pyproject.toml`:

```toml
[tool.poetry.scripts]
replace-md-bullet-points = "scripts.replace_md_bullet_points:main"
```

### Required directory layout

```
scripts/
    __init__.py
    replace_md_bullet_points.py
```

(`__init__.py` may be empty.)

---

## Running via Poetry

Install or update:

```bash
poetry install
```

Execute the command:

```bash
poetry run replace-md-bullet-points <file-or-dir>
```

Examples:

```bash
poetry run replace-md-bullet-points README.md
poetry run replace-md-bullet-points .
```

---

## Optional Shorter CLI Name

```toml
[tool.poetry.scripts]
bullets = "scripts.replace_md_bullet_points:main"
```

Use:

```bash
poetry run bullets .
```

---
