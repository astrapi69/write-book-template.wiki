# replace_md_bullet_points.py — Overview & Usage

This script converts Markdown list markers (`-` or `*`) into the typographic bullet `•` and optionally adds Markdown hard-breaks (two trailing spaces).
It is designed to clean up and normalize Markdown formatting across files without affecting fenced code blocks.

---

## Core Purpose

### What the script does

* Replaces:

  * `- Item` → `• Item␠␠`
  * `* Item` → `• Item␠␠`
* Handles **multi-line list items**, preserving indentation and structure.
* Automatically appends **two spaces** at the end of each list-related line (hard-breaks).
* Detects fenced code blocks (` ``` `) and **ignores all content inside them**.

### What the script does not do

* It does not modify numbered lists (`1.`, `2.` …).
* It does not reformat nested lists beyond simple `-` / `*` markers.
* It does not apply semantic analysis — the logic is line-based.

---

## How It Works

### Main function: `convert_bullets_in_text()`

```python
def convert_bullets_in_text(text: str, add_hard_break: bool = True) -> str:
    """
    Replace Markdown list markers (- or *) with •,
    preserve multi-line items and ignore fenced code blocks.
    By default, append two spaces (hard breaks) at the end of each list line.
    """
```

Key elements:

* Splits input text into lines and processes them sequentially.

* Uses a regex to detect bullet lines:

  ```python
  r"^(\s*)([-*])\s+(.*)$"
  ```

* Tracks:

  * `in_list`: whether we are currently inside a list
  * `last_list_indent`: indentation of the last bullet
  * `in_code_block`: toggled when encountering ` ``` `

### Bullet state logic

1. **New bullet line**
   Replaces the bullet symbol and attaches optional hard-breaks.

2. **Continuation line**
   A line is treated as a continuation of a bullet item when:

   * It is indented more than the bullet line.
   * It is not empty.

3. **List termination**
   Any non-indented or empty line resets the list state.

4. **Code blocks**
   All content between ` ``` ` markers is copied unchanged.

---

## Command-Line Usage

### Basic usage

```bash
python3 scripts/replace_md_bullet_points.py <file-or-dir>
```

### Arguments

* **File path**
  → The file is modified in place.

* **Directory path**
  → All `*.md` files inside the directory (recursively) are processed.

### Examples

#### Process a single file

```bash
python3 scripts/replace_md_bullet_points.py README.md
```

#### Process all Markdown files in a project

```bash
python3 scripts/replace_md_bullet_points.py .
```

---

## Integration with Pre-Commit Hooks (optional)

Example `.pre-commit-config.yaml`:

```yaml
- repo: local
  hooks:
    - id: replace-md-bullet-points
      name: Replace Markdown bullet points with •
      entry: python3 scripts/replace_md_bullet_points.py .
      language: system
      types: [markdown]
```

This enforces automatic formatting of Markdown bullet lists before each commit.

---

## Test Suite

All tests are located under:

```
tests/test_replace_md_bullet_points.py
```

### Covered scenarios

1. **Simple dash and star bullets**
   Ensures that both `-` and `*` are replaced correctly and that hard-breaks are added.

2. **Multi-line list items**
   Ensures indentation-based continuation lines are preserved and formatted.

3. **List state reset**
   Detects when list processing should stop, preventing false continuation.

4. **Fenced code blocks being ignored**
   Ensures no replacements occur inside ` ``` `.

5. **Indented non-list lines**
   Ensures indented lines without a preceding list item are not treated as list content.

Run tests with:

```bash
pytest -q
```

---

## Limitations & Future Extensions

Potential improvements:

* CLI flag for disabling hard-breaks (`--no-hard-breaks`)
* Support for nested or numbered lists
* Diff-only "dry run" mode
* Output to stdout instead of modifying files in place
* Integration with formatting pipelines (e.g., Pandoc-based workflows)

The current version intentionally keeps logic simple and safe to avoid breaking Markdown structure.

---

## ⚙️ Installing the CLI via Poetry

To make the script available as a command-line tool inside your project, add the following entry to your `pyproject.toml`:

```toml
[tool.poetry.scripts]
replace-md-bullet-points = "scripts.replace_md_bullet_points:main"
```

### Requirements

Poetry requires the `scripts/` directory to be a valid Python package.
Ensure the structure looks like this:

```
scripts/
    __init__.py
    replace_md_bullet_points.py
```

The file `__init__.py` may be empty — it only signals that this directory is importable.

---

## 🚀 Usage (after installation)

Install or update your environment:

```bash
poetry install
```

Now you can run the tool from anywhere inside the project:

```bash
poetry run replace-md-bullet-points <file-or-directory>
```

### Examples

Process a single Markdown file:

```bash
poetry run replace-md-bullet-points README.md
```

Process all Markdown files recursively:

```bash
poetry run replace-md-bullet-points .
```

---

## (Optional) Shorter Command Name

If you prefer a shorter CLI name, you can rewrite your entry:

```toml
[tool.poetry.scripts]
bullets = "scripts.replace_md_bullet_points:main"
```

Then use:

```bash
poetry run bullets .
```

---
