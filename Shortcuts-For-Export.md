⚡ Quick Export & Utility Shortcuts (`shortcuts_export.py`)
===================================================

To streamline your book development process, this project provides a collection of **predefined shortcut commands** for tasks like exporting, translating, and initializing book structures.

Shortcuts are implemented in:

* ✅ `scripts/shortcuts_export.py` (with a central CLI dispatcher)
    
* 🧩 Individual script files like `translate_book_deepl.py`, `init_book_project.py`, etc.
    

These commands can be run either with **Poetry** or directly via **Python**.

* * *

🚀 How to Use Shortcuts
-----------------------

### ✅ Option 1: Via Poetry

```bash
poetry run export-epub
poetry run update-metadata-values
```

### ✅ Option 2: Via Shortcut Dispatcher

You can run **any shortcut defined in `scripts/shortcuts_export.py`** like this:

```bash
poetry run shortcuts export_pdf
poetry run shortcuts translate_manuscript_to_german
```

> 💡 Tip: Run `poetry run shortcuts --help` to see available options.

### ✅ Option 3: Direct Python Execution

```bash
python scripts/shortcuts_export.py export_epub
```

* * *

📋 Shortcut Overview
--------------------

### 📚 Book Export Shortcuts

| Shortcut | Aliases | From Dispatcher | Description |
| --- | --- | --- | --- |
| `export-epub` | `export-e` | ✅ | Export book as EPUB |
| `export-epub2` | `export-e2` | — | Export book as EPUB 2 format |
| `export-epub-with-cover` | `export-ewc` | ✅ | Export EPUB with cover image |
| `export-epub2-with-cover` | `export-e2wc` | — | Export EPUB 2 with cover image |
| `export-pdf` | `export-p` | ✅ | Export book as PDF |
| `export-docx` | `export-d` | ✅ | Export book as DOCX |
| `export-markdown` | `export-md` | ✅ | Export book as Markdown |
| `export-print-version-epub` | `export-pve` | ✅ | Print-optimized EPUB export for paperback |
| `export-print-version-hardcover` | `export-pvh` | ✅ | Print-optimized EPUB export for hardcover |
| `export-all-with-cover` | — | ✅ | Export PDF, EPUB (with cover), and DOCX |

> 📦 All exports rely on `scripts/full_export_book.py` or `scripts/print_version_build.py`.

> ⚠️ **Warning**  
> The `export-print-version-epub` and `export-print-version-hardcover` shortcuts will automatically run `git restore .` at the end to reset all file changes (e.g. link stripping or emoji replacement).  
> 👉 Be sure to **commit or stash** your changes first to avoid losing uncommitted work.

* * *

### 🌍 Translation Shortcuts

| Shortcut | From Dispatcher | Description |
| --- | --- | --- |
| `translate-book-deepl` | — | Translate Markdown using DeepL API |
| `translate-book-lmstudio` | — | Translate using a local LM Studio instance |
| `translate_manuscript_to_german` | ✅ | Translate `manuscript/` to German via DeepL |

* * *

### 🛠 Utility Shortcuts

| Shortcut | Aliases | From Dispatcher | Description |
| --- | --- | --- | --- |
| `init-book-project` | — | — | Initialize book folder + metadata |
| `init-bp` | — | ✅ | Shortcut for init-book-project |
| `update-metadata-values` | — | — | Update `metadata.yaml` |
| `update-mdv` | — | ✅ | Shortcut for update-metadata-values |
| `create-chapters` | — | — | Create empty chapter files |
| `replace-emojis` | — | — | Replace emojis (print-safe) |
| `generate-images` | — | — | Generate AI-based chapter images |
| `inject-images` | — | — | Inject images into Markdown |

* * *

💡 About `shortcuts_export.py`
-----------------------

The `scripts/shortcuts_export.py` file acts as a **central dispatcher** that makes your most common tasks accessible with simple commands.

Example function:

```python
def export_pdf():
    """Export the book as PDF"""
    export("pdf")
```

These shortcuts can be run with:

```bash
poetry run shortcuts export_pdf
```

or directly:

```bash
python scripts/shortcuts_export.py export_pdf
```

* * *

🧰 Add Your Own Shortcuts
-------------------------

1. Add the function to `scripts/shortcuts_export.py`:
    

```python
def export_html():
    export("html")
```

2. Register in `pyproject.toml`:
    

```toml
[tool.poetry.scripts]
export-html = "scripts.shortcuts:export_html"
```

3. Or call it via the dispatcher:
    

```bash
poetry run shortcuts export_html
```

* * *

🧭 Shortcut CLI Dispatcher Help
-------------------------------

```bash
poetry run shortcuts --help
```

Example output:

```
usage: shortcuts_export.py [-h] {export_pdf,export_epub,...}

Run book project export/utility shortcuts

positional arguments:
  task        Shortcut name to run

optional arguments:
  -h, --help  show this help message and exit
```

* * *

> ✍️ **Note:** Dispatcher shortcut names use `snake_case` (e.g. `export_epub`), while direct `pyproject.toml` entries use `kebab-case` (e.g. `export-epub`).

* * *
