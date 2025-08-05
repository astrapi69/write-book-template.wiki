⚡ Book Export Shortcuts (`shortcuts_export.py`)
===============================================

This project offers a suite of **ready-to-use export commands** to generate your book in various formats like EPUB, PDF, DOCX, or Markdown.

All export-related shortcuts are defined in:

* ✅ `scripts/shortcuts_export.py` (dispatcher + logic)
    
* 🧩 Registered under `[tool.poetry.scripts]` in `pyproject.toml`
    

You can run them via **Poetry** or directly via **Python**.

* * *

🚀 How to Use Export Shortcuts
------------------------------

### ✅ Option 1: Via Poetry

Use any of the following:

```bash
poetry run export-epub
poetry run export-pdf
poetry run export-pvh
poetry run export-all-with-cover
```

### ✅ Option 2: Via Dispatcher

Use the dispatcher CLI with `shortcuts-export`:

```bash
poetry run shortcuts-export export_pdf
poetry run shortcuts-export export_print_version_hardcover
```

> 💡 Tip: `poetry run shortcuts-export --help` shows all available export options.

### ✅ Option 3: Direct Python Execution

```bash
python scripts/shortcuts_export.py export_pdf
```

* * *

📋 Export Shortcut Overview
---------------------------

| Poetry Shortcut | Dispatcher Name | Aliases | Description |
| --- | --- | --- | --- |
| `export-epub` | `export_epub` | `export-e` | Export book as EPUB |
| `export-epub2` | `export_epub2` | `export-e2` | Export book as EPUB 2 |
| `export-epub-with-cover` | `export_epub_with_cover` | `export-ewc` | EPUB with cover |
| `export-epub2-with-cover` | `export_epub2_with_cover` | `export-e2wc` | EPUB 2 with cover |
| `export-pdf` | `export_pdf` | `export-p` | Export as PDF |
| `export-docx` | `export_docx` | `export-d` | Export as DOCX |
| `export-markdown` | `export_markdown` | `export-md` | Export as Markdown |
| `export-print-version-epub` | `export_print_version_epub` | `export-pve` | Print EPUB (generic) |
| `export-print-version-paperback` | `export_print_version_paperback` | `export-pvp` | Print EPUB (paperback) |
| `export-print-version-hardcover` | `export_print_version_hardcover` | `export-pvh` | Print EPUB (hardcover) |
| `export-all-with-cover` | `all_formats_with_cover` | — | PDF, EPUB (with cover), and DOCX |

> 📦 Internally powered by `full_export_book.py` and `print_version_build.py`.

> ⚠️ **Warning:**  
> `export-print-version-*` commands will reset modified files using `git restore .`  
> 👉 **Commit or stash changes** before using them to avoid data loss.

* * *

🧭 Shortcut CLI Dispatcher Help

To list available export commands:

```bash
poetry run shortcuts-export --help
```

Example output:

```
usage: shortcuts_export.py [-h] {export_pdf,export_epub,...}

Run book export shortcuts

positional arguments:
  task        Shortcut name to run

optional arguments:
  -h, --help  show this help message and exit
```

* * *

> ✍️ **Note:**  
> Poetry shortcut names use **kebab-case** (e.g. `export-pdf`),  
> Dispatcher names use **snake_case** (e.g. `export_pdf`).

* * *
