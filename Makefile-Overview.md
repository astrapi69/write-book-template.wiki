# Overview

This repository includes a **Makefile** that standardizes exporting, translation, manuscript checking, and project
initialization.
All commands run inside the Poetry-managed virtual environment and use CLI tools provided by
the [manuscripta](https://github.com/astrapi69/manuscripta)
and [manuscript-tools](https://pypi.org/project/manuscript-tools/) libraries.

Show all available targets:

```bash
make help
```

---

# Setup

Initialize a fresh environment:

```bash
make setup
```

This will:

* Lock and install all dependencies (manuscripta, manuscript-tools)
* Run the interactive project initializer (`init-bp`)

To reinstall everything cleanly:

```bash
make clean-venv
make lock-install
```

Other setup commands:

| Command             | Description                                 |
|---------------------|---------------------------------------------|
| `make install`      | Install project dependencies                |
| `make lock-install` | Lock and install project dependencies       |
| `make update`       | Update all dependencies (incl. manuscripta) |

---

# Book Export

## All Formats

| Command              | Description                                       |
|----------------------|---------------------------------------------------|
| `make export`        | Export all formats **with default cover**         |
| `make export-all`    | Export all formats **with default cover** (alias) |
| `make export-all-nc` | Export all formats **without cover**              |

Formats included: PDF, EPUB, DOCX, Markdown, HTML.

---

## Single Format Exports

| Command         | Description     |
|-----------------|-----------------|
| `make ebook`    | Export EPUB     |
| `make pdf`      | Export PDF      |
| `make docx`     | Export DOCX     |
| `make markdown` | Export Markdown |
| `make html`     | Export HTML     |

Arguments can be passed:

```bash
make ebook ARGS="--output-file=mybook --lang=en"
```

Alternatively, set defaults in `config/export-settings.yaml` under `export_defaults` to avoid repeating flags. See
the [Automatic Book Export](Automatically-Export-Book) page for details.

---

## Print Versions

| Command               | Description                                   |
|-----------------------|-----------------------------------------------|
| `make paperback`      | Export paperback version                      |
| `make paperback-copy` | Export paperback and copy EPUB to ~/Downloads |
| `make hardcover`      | Export hardcover version                      |
| `make hardcover-copy` | Export hardcover and copy EPUB to ~/Downloads |

---

## Comic Exports

```bash
make comic-html
make comic-pdf
```

---

## Audiobook

```bash
make audiobook
```

Pass TTS options via ARGS:

```bash
make audiobook ARGS="--engine edge --voice en-US-JennyNeural"
```

---

# Translation

| Command                | Description                |
|------------------------|----------------------------|
| `make translate-de-en` | German -> English (DeepL)  |
| `make translate-en-de` | English -> German (DeepL)  |
| `make translate-en-es` | English -> Spanish (DeepL) |
| `make translate-de-es` | German -> Spanish (DeepL)  |

---

# Manuscript Tools

Provided by the [manuscript-tools](https://pypi.org/project/manuscript-tools/) library.

| Command                | Description                                    |
|------------------------|------------------------------------------------|
| `make ms-check`        | Core style checks                              |
| `make ms-check-strict` | All checks (filler, passive, sentence length)  |
| `make ms-sanitize`     | Sanitize with backup                           |
| `make ms-sanitize-dry` | Preview sanitization                           |
| `make ms-quotes`       | Fix German quotation marks                     |
| `make ms-quotes-dry`   | Preview quotation mark fixes                   |
| `make ms-format`       | Fix broken bold/italic formatting              |
| `make ms-format-dry`   | Preview formatting fixes                       |
| `make ms-metrics`      | Word counts and readability                    |
| `make ms-validate`     | Full pipeline (sanitize + check + readability) |
| `make ms-validate-fix` | Full pipeline with auto-fix                    |

---

# Markdown Quality

| Command              | Description                            |
|----------------------|----------------------------------------|
| `make mdlint`        | Run markdownlint on all Markdown files |
| `make mdlint-fix`    | Run markdownlint with auto-fix         |
| `make codespell`     | Check spelling in manuscript           |
| `make codespell-fix` | Auto-fix spelling errors               |

---

# Project Initialization

Initialize a new book project:

```bash
make init-bp
```

Alias:

```bash
make init-project
```

Creates the full directory and metadata structure.

---

# Project Releases

```bash
make tag-message
```

Interactive tool to generate tag messages and optionally create Git tags.

---

# Cleanup

| Command                | Description                             |
|------------------------|-----------------------------------------|
| `make clean`           | Remove output, backups, and cache files |
| `make clean-venv`      | Remove the Poetry virtual environment   |
| `make clean-git-cache` | Remove the git cache                    |

---

# Troubleshooting

## **1. "poetry: command not found"**

Install Poetry:

```bash
curl -sSL https://install.python-poetry.org | python3 -
```

Ensure `$HOME/.local/bin` is in your PATH:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

---

## **2. "markdownlint: npx not found"**

This happens when you do not have Node.js installed.

**Ubuntu/Debian**

```bash
sudo apt install nodejs npm
```

**macOS**

```bash
brew install node
```

---

## **3. Virtual environment corrupted or inconsistent**

Symptoms:

* Poetry fails to install packages
* Export commands fail unexpectedly

Fix:

```bash
make clean-venv
make lock-install
```

---

## **4. Export commands fail with invalid options**

The export system validates all incoming CLI flags.

Fix:

* Remove unsupported flags
* Or use `ARGS="--strict-opts"` to see exactly which flags are incorrect

---

## **5. Make does not pick up new targets**

```bash
make help
```

If the new target appears here, everything is fine. If not:

```bash
exec $SHELL
```

---

## **6. Updating the pipeline**

All export, translation, and audiobook tools come from the `manuscripta` library. To update:

```bash
make update
```

This runs `poetry update` and pulls the latest version of manuscripta and manuscript-tools.

---
