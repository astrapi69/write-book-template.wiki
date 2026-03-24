# Overview

For writing a book, an organized directory structure helps manage content, references, and publishing formats
efficiently. Below is the recommended structure:

```
book-project/
│── manuscript/
│   ├── chapters/
│   │   ├── 01-introduction.md
│   │   ├── 02-chapter.md
│   │   ├── ...
│   ├── front-matter/
│   │   ├── toc.md
│   │   ├── toc-print.md
│   │   ├── preface.md
│   │   ├── foreword.md
│   ├── back-matter/
│   │   ├── about-the-author.md
│   │   ├── acknowledgments.md
│   │   ├── appendix.md
│   │   ├── bibliography.md
│   │   ├── epilogue.md
│   │   ├── glossary.md
│   │   ├── imprint.md
│── assets/
│   ├── covers/
│   ├── images/
│   ├── fonts/
│   ├── templates/
│── config/
│   ├── metadata.yaml
│   ├── export-settings.yaml
│   ├── voice-settings.yaml
│   ├── init-settings.yaml
│── output/
│── pyproject.toml
│── Makefile
│── README.md
│── LICENSE
```

* * *

## Explanation

1. **`manuscript/`**
   Contains the main content organized into:
    * `chapters/` - Numbered chapter files in Markdown
    * `front-matter/` - TOC, preface, foreword
    * `back-matter/` - Epilogue, glossary, bibliography, imprint, etc.

2. **`assets/`**
   Stores images, covers, fonts, and Pandoc templates.

3. **`config/`**
   Project configuration files:
    * `metadata.yaml` - Book metadata (title, author, language)
    * `export-settings.yaml` - Section order per book type, format settings, and export defaults (output_file, lang,
      etc.)
    * `voice-settings.yaml` - TTS voice and language for audiobook generation
    * `init-settings.yaml` - Customizable project structure for init-bp (directories, files, excludes)

4. **`output/`**
   All exported formats (PDF, EPUB, DOCX, HTML, Markdown) are saved here.

5. **`pyproject.toml`**
   Declares `manuscripta` and `manuscript-tools` as dependencies. All CLI commands are provided by these libraries.

* * *

## Initializing the Project

To create this structure automatically:

```bash
poetry run init-bp
```

Or via Makefile:

```bash
make init-bp
```

This will:

* Create all required directories and base files
* Initialize `metadata.yaml`
* Set up the export and voice configuration

Read more here:
[Project Initialization](https://github.com/astrapi69/write-book-template/wiki/Project-Initialization)

* * *

## Customizing the Structure

To add new directories (e.g. `exercises/`), simply create them manually:

```bash
mkdir -p manuscript/exercises
```

The export pipeline only processes sections listed in `config/export-settings.yaml`, so custom directories won't
interfere unless you explicitly add them to the section order.

* * *
