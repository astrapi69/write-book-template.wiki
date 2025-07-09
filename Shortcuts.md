⚡ Quick Export & Utility Shortcuts (`shortcuts.py`)
---------------------------------------------------

To streamline your book development process, the project provides a collection of **predefined shortcut commands**. These are implemented in `scripts/shortcuts.py` and other modules, and exposed via the `[tool.poetry.scripts]` section of `pyproject.toml`.

You can run these commands using Poetry:

```bash
poetry run export-epub
poetry run update-metadata-values
```

Or directly via Python:

```bash
python scripts/shortcuts.py export_epub
```

* * *

### 🚀 Shortcut Commands (Registered in `pyproject.toml`)

#### 📚 Book Export Shortcuts

| Shortcut | Aliases | Description |
| --- | --- | --- |
| `export-epub` | `export-e` | Export book as EPUB |
| `export-epub2` | `export-e2` | Export book as EPUB 2 format |
| `export-epub-with-cover` | `export-ewc` | Export EPUB with cover image |
| `export-epub2-with-cover` | `export-e2wc` | Export EPUB 2 with cover image |
| `export-pdf` | `export-p` | Export book as PDF |
| `export-docx` | `export-d` | Export book as DOCX |
| `export-markdown` | `export-md` | Export book as plain Markdown |
| `export-print-version-epub` | `export-pve` | Generate print-optimized EPUB version |
| `export-all-with-cover` | — | Export all formats (PDF, EPUB with cover, DOCX) |

> 📦 All export shortcuts are based on `scripts/full_export_book.py` or `scripts/print_version_build.py` logic.

> ⚠️ **Warning:**  
> The `export-print-version-epub` shortcut will automatically run `git restore .` at the end to reset all file changes (e.g., link stripping or emoji replacements).  
> 👉 Be sure to **commit or stash your changes** before running it to avoid losing uncommitted work.

* * *

#### 🌍 Translation Shortcuts

| Shortcut | Description |
| --- | --- |
| `translate-book-deepl` | Translate Markdown files using DeepL API |
| `translate-book-lmstudio` | Translate using a local LM Studio instance |
| `translate_manuscript_to_german` | Shortcut to translate `manuscript/` to German via DeepL |

* * *

#### 🛠 Utility Shortcuts

| Shortcut | Aliases | Description |
| --- | --- | --- |
| `init-book-project` | — | Initialize full book folder and metadata |
| `init-bp` | — | Shortcut for init-book-project |
| `update-metadata-values` | — | Update values in `metadata.yaml` |
| `update-mdv` | — | Shortcut for update-metadata-values |
| `create-chapters` | — | Create empty chapter files with optional start index |
| `replace-emojis` | — | Replace emojis in Markdown files (print-safe conversion) |
| `generate-images` | — | Generate chapter images via AI |
| `inject-images` | — | Inject generated images into the Markdown chapters |

* * *

### 💡 About `shortcuts.py`

The `scripts/shortcuts.py` file provides a CLI dispatcher and programmatic access to common workflows such as:

* Exporting with or without cover
    
* Translating the manuscript
    
* Initializing projects
    
* Updating metadata
    

Example function:

```python
def export_pdf():
    """Export the book as PDF"""
    export("pdf")
```

It supports direct CLI execution:

```bash
python scripts/shortcuts.py export_epub
```

* * *

### 🛠 Add Custom Shortcuts

Add your own shortcut to `scripts/shortcuts.py`:

```python
def export_html():
    export("html")
```

Then register it in `pyproject.toml`:

```toml
[tool.poetry.scripts]
export-html = "scripts.shortcuts:export_html"
```

* * *