⚡ Book Export Shortcuts (`shortcuts_export.py`)
===============================================

This project offers a suite of **ready-to-use export commands** to generate your book in multiple formats — EPUB, PDF, DOCX, and Markdown.

All export shortcuts are defined in:

* ✅ `scripts/shortcuts_export.py` (dispatcher + logic)
    
* 🧩 Registered in `[tool.poetry.scripts]` within `pyproject.toml`
    

They can be run via **Poetry CLI**, the **dispatcher**, or directly with **Python**.

* * *

🚀 How to Use Export Shortcuts
------------------------------

### ✅ Option 1: Poetry Scripts (recommended)

```bash
poetry run export-epub
poetry run export-pdf
poetry run export-pvh
poetry run export-all-with-cover
```

### ✅ Option 2: Dispatcher CLI

Use the dispatcher `shortcuts-export` with the internal shortcut name:

```bash
poetry run shortcuts-export export_pdf
poetry run shortcuts-export export_print_version_hardcover
```

> 💡 Tip: `poetry run shortcuts-export --help` lists all available commands.

### ✅ Option 3: Direct Python Execution

```bash
python scripts/shortcuts_export.py export_pdf
```

* * *

🎛️ Passing Extra Arguments
---------------------------

All shortcuts now support **argument passthrough**.  
You can add any valid option from `full_export_book.py` or `print_version_build.py`.

Examples:

```bash
# Export PDF, skip image processing, keep relative paths
poetry run export-pdf --skip-images --keep-relative-paths

# Export EPUB with custom cover
poetry run export-epub-with-cover --cover=./assets/covers/alt.jpg

# EPUB2 with explicit output name
poetry run export-epub2 --output-file=last-spark-de
```

🔒 Defaults (like `--format`, `--cover`, `--epub2`) are applied only if you don’t pass them yourself.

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

> 📦 Backed by `full_export_book.py` and `print_version_build.py`.

* * *

⚠️ Important Notes
------------------

* ✍️ **Naming convention:**
    
    * Poetry scripts = **kebab-case** (e.g. `export-pdf`)
        
    * Dispatcher names = **snake_case** (e.g. `export_pdf`)
        
* 🔄 **Print version exports:**  
    These may reset or modify files.  
    👉 Commit or stash your changes before running `export-print-version-*`.
    

* * *

🧭 Dispatcher Help
------------------

To list available export commands:

```bash
poetry run shortcuts-export --help
```

Example output:

```
usage: shortcuts_export.py [-h] {export_pdf,export_epub,...}

📚 Book Project Shortcut Runner

positional arguments:
  task        Shortcut name to run

optional arguments:
  -h, --help  show this help message and exit
```

* * *

💡 Advanced Usage Examples (Cheat-Sheet)
----------------------------------------

Here are some real-world combos you’ll likely use:

```bash
# 1. Export EPUB 2 with a custom cover and skip image rewrites
poetry run export-epub2-with-cover --cover=assets/covers/special.jpg --skip-images

# 2. Export PDF with a custom output filename
poetry run export-pdf --output-file=last-spark-final

# 3. Export all formats with cover, but disable image injection
poetry run export-all-with-cover --skip-images --keep-relative-paths

# 4. Export a paperback print version with a reduced TOC depth
poetry run export-pvp --toc-depth=2

# 5. Run dispatcher with explicit args
poetry run shortcuts-export export_docx --skip-images --output-file=ls-doc
```

👉 **Rule of thumb:** Start with a shortcut, then append whatever flags you’d normally pass to `full-export`.

* * *

🛡️ Best Practices (Safety Checklist)
-------------------------------------

Before running exports, follow this checklist:

1. ✅ **Commit or stash changes** → Prevent accidental overwrites.
    
2. ✅ **Use `--skip-images --keep-relative-paths`** on first runs → Avoid in-place file modifications.
    
3. ✅ **Use Poetry scripts (`poetry run export-…`)** for everyday workflows → More concise and user-friendly.
    
4. ✅ **Test with dispatcher (`shortcuts-export`)** if debugging → Shows clearer errors and passthrough handling.
    
5. ✅ **Check `output/` folder** instead of editing manuscripts directly → Treat manuscript as source, output as build artifacts.
    

* * *

🛠️ Troubleshooting & FAQ
-------------------------

**❓ My chapter files were altered after running an export.**  
This happens if image paths are rewritten (Step 1) but not restored (Step 4).  
✔️ Solution: Run with `--skip-images --keep-relative-paths` to prevent in-place modifications.

* * *

**❓ My export command fails but doesn’t clean up temporary files.**  
Temporary `metadata.yaml` might not be deleted if an error occurs.  
✔️ Solution: Check and remove `config/metadata.yaml` manually.  
✔️ Pro tip: Use `git status` to see unintended changes.

* * *

**❓ I passed extra args, but they were ignored.**  
Shortcut defaults (`--format`, `--cover`, `--epub2`) are only applied if you don’t pass them.  
✔️ Solution: Double-check spelling and make sure your flags come **after** the shortcut name.

* * *

**❓ Dispatcher vs Poetry shortcuts — which should I use?**

* **Poetry shortcuts (kebab-case):** Easy, fast, and aliased (`export-p`, `export-d`, etc.).
    
* **Dispatcher (snake_case):** Useful when testing directly via `shortcuts-export`.
    

✔️ Rule: Prefer **Poetry shortcuts** for everyday work; use **dispatcher** for debugging.

* * *

