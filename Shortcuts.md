
⚡ Quick Export Shortcuts (`shortcuts.py`)
-----------------------------------------

To speed up your workflow, you can use predefined export shortcuts implemented in `scripts/shortcuts.py`. These Python functions wrap common export tasks and are callable via CLI or programmatically.

* * *

### 📋 Available Shortcuts

Each shortcut is registered in `pyproject.toml` under `[tool.poetry.scripts]`, so you can use them like any CLI tool:

| Shortcut | Description |
| --- | --- |
| `poetry run export-epub` | Export the book as EPUB only |
| `poetry run export-epub-with-cover` | Export EPUB with a cover image |
| `poetry run export-markdown` | Export the book as Markdown only |
| `poetry run export-pdf` | Export the book as PDF only |
| `poetry run export-docx` | Export the book as DOCX only |
| `poetry run export-all-with-cover` | Export PDF, EPUB (with cover), and DOCX |
| `poetry run export-print-version-epub` | Run the print-version build pipeline (EPUB only) ⚠️ |
| `poetry run translate-manuscript-to-german` | Translate all Markdown files in `manuscript/` from English to German using DeepL |

> ⚠️ **Warning:**  
> The `export-print-version-epub` shortcut will automatically run `git restore .` at the end to reset all file changes (e.g., link stripping or emoji replacements).  
> 👉 Be sure to **commit or stash your changes** before running it to avoid losing uncommitted work.

All shortcuts internally simulate CLI arguments using `sys.argv` and call the corresponding export or translation logic.

* * *

### 🧠 Example: Shortcut Implementations

```python
def export_epub():
    sys.argv = ["full-export", "--format=epub"]
    export_main()

def export_pdf():
    sys.argv = ["full-export", "--format=pdf"]
    export_main()

def translate_manuscript_to_german():
    sys.argv = ["translate-book-deepl", "--base-dir", "manuscript", "--target-lang", "DE"]
    export_translate_book_deepl_main()
```

These functions live in `scripts/shortcuts.py` and make your workflows reproducible and less error-prone.

* * *

### 🛠 Add Your Own Shortcuts

You can add new shortcut functions in the same file.  
For example, to export to HTML:

```python
def export_html():
    sys.argv = ["full-export", "--format=html"]
    export_main()
```

Then register it in `pyproject.toml`:

```toml
[tool.poetry.scripts]
export-html = "scripts.shortcuts:export_html"
```

* * *

### ⚙️ Run via CLI Dispatcher

You can also run any shortcut directly from the command line without using Poetry:

```bash
python scripts/shortcuts.py export_epub
```

This is possible thanks to the built-in CLI dispatcher in `shortcuts.py`.

* * *
