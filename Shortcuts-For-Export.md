⚡ Quick Export Shortcuts (`shortcuts_export.py`)
================================================

To streamline your **book export process**, this project includes a collection of predefined **shortcut commands** that generate various output formats such as EPUB, PDF, and DOCX.

These shortcuts are implemented in:

* ✅ `scripts/shortcuts_export.py` (central export dispatcher)
    

You can run these export commands via **Poetry** or directly via **Python**.

* * *

🚀 How to Use Export Shortcuts
------------------------------

### ✅ Option 1: Via Poetry

```bash
poetry run export-epub
poetry run export-print-version-hardcover
```

### ✅ Option 2: Via Shortcut Dispatcher

```bash
poetry run shortcuts-export export_pdf
poetry run shortcuts-export export_print_version_epub
```

> 💡 Tip: Run `poetry run shortcuts-export --help` to see all available export shortcuts.

### ✅ Option 3: Direct Python Execution

```bash
python scripts/shortcuts_export.py export_epub
```

* * *

📋 Export Shortcut Overview
---------------------------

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

> 📦 All shortcuts internally use `scripts/full_export_book.py` or `scripts/print_version_build.py`.

> ⚠️ **Warning**  
> The `export-print-version-epub` and `export-print-version-hardcover` shortcuts automatically run `git restore .` after export to reset all file modifications (e.g. link stripping or emoji replacements).  
> 👉 Make sure to **commit or stash** your changes before running them.

* * *

💡 About `shortcuts_export.py`
------------------------------

The `scripts/shortcuts_export.py` file acts as a **central dispatcher** for export shortcuts, making complex commands easier to run.

Example function:

```python
def export_pdf():
    """Export the book as PDF"""
    export("pdf")
```

Run the shortcut via:

```bash
poetry run shortcuts-export export_pdf
```

Or directly:

```bash
python scripts/shortcuts_export.py export_pdf
```

* * *

🧭 Export CLI Dispatcher Help
-----------------------------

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

> ✍️ **Note:** Dispatcher shortcut names use `snake_case` (e.g. `export_epub`), while Poetry CLI entries use `kebab-case` (e.g. `export-epub`).

* * *
