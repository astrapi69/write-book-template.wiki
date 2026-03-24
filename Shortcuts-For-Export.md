⚡ Book Export Shortcuts (`shortcuts_export.py`)
===============================================

This project offers a suite of **ready-to-use export commands** to generate your book in multiple formats — EPUB, PDF,
DOCX, and Markdown.

All export shortcuts are defined in:

* ✅ `export shortcuts CLI` (dispatcher + logic)

* 🧩 Provided by the `manuscripta` library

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

💡 Tip: `poetry run shortcuts-export --help` lists all available commands.

### ✅ Option 3: Direct Python Execution

```bash
poetry run export-pdf
```

* * *

🎛️ Passing Extra Arguments
---------------------------

All shortcuts now support **argument passthrough**.  
You can add any valid option from the export commands.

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

## 📋 Export Shortcut Overview

| Poetry Shortcut                  | Dispatcher Name                       | Aliases       | Description                       |
|----------------------------------|---------------------------------------|---------------|-----------------------------------|
| `export-epub`                    | `export_epub`                         | `export-e`    | Export book as EPUB               |
| `export-epub2`                   | `export_epub2`                        | `export-e2`   | Export book as EPUB 2             |
| `export-epub-with-cover`         | `export_epub_with_cover`              | `export-ewc`  | EPUB with cover                   |
| `export-epub2-with-cover`        | `export_epub2_with_cover`             | `export-e2wc` | EPUB 2 with cover                 |
| `export-pdf`                     | `export_pdf`                          | `export-p`    | Export as PDF                     |
| `export-docx`                    | `export_docx`                         | `export-d`    | Export as DOCX                    |
| `export-markdown`                | `export_markdown`                     | `export-md`   | Export as Markdown                |
| `export-print-version-epub`      | `export_print_version_epub`           | `export-pve`  | Print EPUB (generic)              |
| `export-print-version-paperback` | `export_print_version_paperback`      | `export-pvp`  | Print EPUB (paperback)            |
| `export-print-version-hardcover` | `export_print_version_hardcover`      | `export-pvh`  | Print EPUB (hardcover)            |
| **`export-pvp-safe`**            | `export_print_version_paperback_safe` | `export-pvps` | Print EPUB (paperback, Safe Mode) |
| **`export-pvh-safe`**            | `export_print_version_hardcover_safe` | `export-pvhs` | Print EPUB (hardcover, Safe Mode) |
| `export-all-with-cover`          | `all_formats_with_cover`              | —             | PDF, EPUB (with cover), and DOCX  |
| **`export-pdf-safe`**            | `export_pdf_safe`                     | —             | PDF export in **Safe Mode**       |
| **`export-epub-safe`**           | `export_epub_safe` / `export-es`      | —             | EPUB export in **Safe Mode**      |
| **`export-docx-safe`**           | `export_docx_safe`                    | —             | DOCX export in **Safe Mode**      |
| **`export-markdown-safe`**       | `export_markdown_safe`                | —             | Markdown export in **Safe Mode**  |

📦 All shortcuts are provided by the `manuscripta` library.

> **Tip:** Instead of passing `--output-file`, `--lang`, etc. every time, set defaults in `config/export-settings.yaml`
> under `export_defaults`. See the [Automatic Book Export](Automatically-Export-Book) page.

* * *

## 🛡️ Safe Mode Exports

Safe Mode (`*-safe` shortcuts) produces **quick, draft-only builds**:

* ✅ Skips Step 1 (no in-place Markdown rewrites)
* ✅ Runs Step 2 & 3 (pandoc + postprocess)
* ✅ Skips Step 4 (no restore needed, repo stays untouched)
* ✅ Forces protective flags:

    * `--skip-images` → don’t process inline images
    * `--keep-relative-paths` → don’t rewrite local asset paths

⚠️ **Safe Mode trade-offs:**

* Faster, safer (no repo modifications, great for CI/drafts)
* Output may be incomplete (missing images, less polish)
* Not suitable for final publishing

### Safe Mode Examples

```bash
# Draft PDF build, fast and safe
poetry run export-pdf-safe --output-file=draft

# Safe EPUB export in Spanish, abort if invalid options
poetry run export-epub-safe --lang=es --strict-opts

# Safe paperback print version
poetry run export-pvp-safe --lang=de --output-file=print-draft

# Safe hardcover print version
poetry run export-pvh-safe --output-file=hc-draft
```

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

# 6. Draft build of EPUB in safe mode (fast, no source modifications)
poetry run export-epub-safe --output-file=draft
```

* * *
