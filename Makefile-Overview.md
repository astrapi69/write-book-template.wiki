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

## Print for KDP

The paperback and the hardcover take the same interior: the EPUB set on 6 x 9 in pages (`manuscripta-print-pdf`,
`config/print.css`) and checked so that nothing runs into the paper edge. Only the cover differs.

| Command               | Description                                                                      |
|-----------------------|----------------------------------------------------------------------------------|
| `make paperback`      | Interior PDF, margin check, and the paperback cover for its page count           |
| `make hardcover`      | The same interior and the hardcover cover at the size in `config/metadata.yaml`  |
| `make print-interior` | Interior PDF and margin check only, without a cover                              |
| `make ebook-cover`    | E-book cover with title, from the background `assets/covers/cover.png`           |

Each target exports the e-book first, which empties `output/`, so build both print editions in one call:

```bash
make paperback hardcover
```

KDP publishes no formula for the size of a hardcover cover; its cover calculator and its upload check name it for a
page count. That size and its page count go into `config/metadata.yaml`:

```yaml
hardcover_cover:
  size: "14.365x10.417"   # WIDTHxHEIGHT in inches, as KDP names it
  pages: 267              # the interior KDP named it for
```

`make hardcover` stops when the interior has another page count; take the size for it from KDP. To try a size
without writing it down: `make hardcover HARDCOVER_SIZE=WIDTHxHEIGHT`. The system packages the print needs are in the
README, section "Print for KDP".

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
| `make ms-quotes`       | Fix quotation marks (book's language, backup)  |
| `make ms-quotes-dry`   | Preview quotation mark fixes                   |
| `make ms-format`       | Fix broken bold/italic formatting              |
| `make ms-format-dry`   | Preview formatting fixes                       |
| `make ms-metrics`      | Word counts and readability                    |
| `make ms-validate`     | Full pipeline (sanitize + check + readability) |
| `make ms-validate-fix` | Full pipeline with auto-fix (German books)     |

## Quotation marks follow the book's language

`make ms-quotes` and `make fix-quotes ARGS=<paths>`, and their previews `make ms-quotes-dry` and
`make fix-quotes-dry ARGS=<paths>`, run the quote command [manuscripta](https://github.com/astrapi69/manuscripta) has
for the book's language: `fix-german-quotes` (de), `fix-english-quotes` (en), `fix-french-quotes` (fr) or
`fix-spanish-quotes` (es). `make quotes-command` names it.

The language is the key `language` of `config/metadata.yaml`, else its key `lang`, as the export reads them; `de-DE`
counts as `de`. `BOOK_LANGUAGE=<code>` stands in for the file.

```bash
make quotes-command
make ms-quotes-dry
make fix-quotes-dry ARGS=manuscript/chapters BOOK_LANGUAGE=fr
```

No target falls back to German: a missing metadata file, one that names no language, or a language without a quote
command stops it with a message and exit code 2.

`make ms-quotes` works on the manuscript folder and writes `<file>.bak` beside each file it changes. `make fix-quotes`
takes its paths from `ARGS` and writes a backup only for a file Git does not track.

`make ms-validate-fix` runs for a German book only: the second phase of its pipeline converts to German quotation
marks and cannot be left out ([manuscript-tools#24](https://github.com/astrapi69/manuscript-tools/issues/24)). For a
book in another language it stops before a file is written; run `make ms-sanitize`, `make ms-quotes` and
`make ms-format` one by one.

---

# Markdown Quality

| Command              | Description                            |
|----------------------|----------------------------------------|
| `make mdlint`        | Run markdownlint on all Markdown files |
| `make mdlint-fix`    | Run markdownlint with auto-fix         |
| `make codespell`     | Check spelling in manuscript           |
| `make codespell-fix` | Auto-fix spelling errors               |

---

# Checks and Reviewed Edits

Provided by [manuscripta](https://github.com/astrapi69/manuscripta) 0.14.0 and 0.15.0. None of these is a step of
`make release-check`; each is run when its subject changed.

| Command                    | Description                                                                                  |
|----------------------------|----------------------------------------------------------------------------------------------|
| `make check-links`         | Fetch every outside link of the EPUBs in `output/` (build first: `make ebook`)               |
| `make kdp-description`     | Check `config/book-description.html` against what KDP takes                                  |
| `make kdp-description-fix` | Convert `config/book-description.html` in place to what KDP takes                            |
| `make check-translation`   | Compare the manuscript with its original: `SOURCE_REF=<git ref>` or `SOURCE_DIR=<directory>` |
| `make apply-edits`         | Apply a reviewed list of replacements: `EDITS=<JSON file>`                                   |
| `make apply-edits-dry`     | Report whether every edit of `EDITS=<JSON file>` fits, and write nothing                     |

`make check-links` needs the network. A dead link (404, 410, a host name that does not resolve) fails it; with
`ARGS="--strict"` a link that could not be verified fails it too.

`make check-translation` compares the Markdown files of the manuscript with their original, which lies at a git ref
(`SOURCE_REF`, for a book whose editions are branches) or in a directory (`SOURCE_DIR`). What differs on purpose
goes into `config/translation-check.yaml`.

```bash
make check-translation SOURCE_REF=origin/develop-de
```

`make apply-edits` takes a JSON file whose paths count from the repository root, and writes no file when one edit
does not fit. `make apply-edits-dry` tells beforehand whether every edit fits.

```bash
make apply-edits-dry EDITS=edits.json
make apply-edits EDITS=edits.json
```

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

| Command              | Description                                                                        |
|----------------------|------------------------------------------------------------------------------------|
| `make release-check` | Release gate for a commit: pre-commit on all files, e-book, print files, EPUBCheck |
| `make print-targets` | Name the print targets this book has the input for                                 |
| `make epubcheck`     | Validate every EPUB in `output/` with EPUBCheck (build it first: `make ebook`)     |
| `make tag-message`   | Interactive tool to generate tag messages and optionally create Git tags           |

`make release-check` refuses a working tree with uncommitted changes and stops at the first step that fails. After
its steps it looks at the working tree again and fails when they changed it. It builds the print files the book has
the input for: the interior always, the paperback cover when
`assets/covers/cover.png` exists, the hardcover files when `config/metadata.yaml` also has `hardcover_cover`.
`make print-targets` names them without building anything; the Export workflow asks the same target, so the
workflow and the local gate build the same files.
[EPUBCheck](https://www.w3.org/publishing/epubcheck/) has to be installed; name its command with
`EPUBCHECK=<command>` when it is not called `epubcheck`.

The branches of a book, the steps of a release and the workflows of a private repository are on
[Editions and Releases](Editions-and-Releases).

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
