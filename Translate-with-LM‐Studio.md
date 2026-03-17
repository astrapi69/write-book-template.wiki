# 📘 Script: `translate_book_lmstudio.py`

This script automates the translation of Markdown files using a **local or intranet-hosted instance of LM Studio** (or
any **OpenAI-compatible REST API**).

The script works **in place**: translated files overwrite the originals.

---

## ✅ Features

* **Translate entire directories or individual files** (`.md`)
* **Paragraph-based chunking** (splits on blank lines to avoid context overflows)
* **Preserves Markdown formatting** (headings, lists, links, code blocks, emphasis)
* **Strips reasoning output** (e.g. `<think>...</think>`, “Final:”, etc.)
* **Optional skipping of HTML table rows** starting with `<tr>` (default enabled)
* **Remember / Skiplist feature**

    * Already processed files are stored in `.skiplist`
    * Files in `.skiplist` are skipped on subsequent runs
* **Dry-run mode**

    * No file writes
    * No skiplist updates
    * Full traversal and logging only
* **Compatible with any OpenAI-style LLM**

    * LM Studio
    * vLLM
    * OpenWebUI backends
    * Custom intranet deployments

---

## 🔧 Requirements

* **Python 3.10+**
* `requests` Python package
* **LM Studio** ([https://lmstudio.ai](https://lmstudio.ai))
  or any **OpenAI-compatible REST API**
* A loaded / available **chat model**
  (e.g. LLaMA, Mistral, Qwen, DeepSeek)

Install dependency:

```bash
pip install requests
```

---

## 🚀 Usage

From the project root:

```bash
poetry run translate-book --target-lang fr
```

Translate recursively in the default directory (`manuscript/`):

```bash
poetry run translate-book --target-lang es
```

Translate a single file:

```bash
poetry run translate-book \
  --target-lang de \
  --file manuscript/chapters/chapter-01.md
```

Dry-run (no writes, no `.skiplist` updates):

```bash
poetry run translate-book --target-lang it --dry-run
```

Disable skipping HTML `<tr>` rows:

```bash
poetry run translate-book --target-lang es --no-skip-html-tr
```

Use an intranet LM Studio server:

```bash
poetry run translate-book \
  --target-lang fr \
  --api-url http://lmstudio.intranet:1234/v1/chat/completions \
  --models-url http://lmstudio.intranet:1234/v1/models
```

Force a specific model ID:

```bash
poetry run translate-book \
  --target-lang es \
  --model "llama-3.1-8b-instruct"
```

---

## 🧾 Parameters

### Required

* `--target-lang <code>`

    * Target language code (e.g. `de`, `en`, `fr`, `es`)

### Optional

* `--source-lang <code>`

    * Source language
    * Default: `en`

* `--base-dir <path>`

    * Base directory scanned recursively for `.md` files
    * Default: `manuscript`
    * Ignored if `--file` is set

* `--file <path>`

    * Translate exactly one Markdown file (in place)
    * Overrides `--base-dir`

* `--api-url <url>`

    * Chat completions endpoint
    * Default: `http://localhost:1234/v1/chat/completions`
    * Environment override: `LM_STUDIO_API_URL`

* `--models-url <url>`

    * Models endpoint (used to auto-detect a default model)
    * Default: `http://localhost:1234/v1/models`
    * Environment override: `LM_STUDIO_MODELS_URL`

* `--model <model-id>`

    * Explicit model ID
    * If omitted, the first model returned by `/v1/models` is used
    * Environment override: `LM_STUDIO_MODEL`

* `--no-skip-html-tr`

    * Disable default behavior that skips translating HTML `<tr>` blocks

* `--dry-run`

    * Run without writing files and without updating `.skiplist`

---

## 🧠 Remember / Skiplist (“Merkfeature”)

### `.skiplist` (project root)

* Contains **normalized relative paths** of already processed files
* Files listed here are skipped on subsequent runs

### `logs/skipped.log`

Records skipped files with a reason:

* `skiplist: <path>` – already processed
* `empty: <path>` – file is empty
* `not_found: <path>` – file missing

### Behavior

* Without `--dry-run`:

    * All successfully processed files are appended to `.skiplist`
* With `--dry-run`:

    * No files are written
    * `.skiplist` is not modified

---

## 📂 File Structure Assumption

```
project-root/
├── manuscript/
│   ├── back-matter/
│   ├── chapters/
│   │   └── chapter-01.md
│   ├── front-matter/
│   │   └── toc.md
├── logs/
│   └── skipped.log
├── .skiplist
    └── translate_book_lmstudio.py
```

`manuscript/` is the default content directory.
Translation tools are provided by the `manuscripta` library.

---

## ⚠️ Notes / Limitations

* Chunking is based on **blank lines**. Very long paragraphs may still be large.
* If a block fails to translate, the **original block is preserved** to avoid data loss.
* The script assumes **OpenAI-style chat completions** (`/v1/chat/completions`).

---

## 🧩 Extendability

The script is intentionally modular and can be extended with:

* Glossary / terminology enforcement
* Language-specific post-processing
* Second-pass refinement (style, tone, consistency)
* Translation memory systems
* Additional file formats

---

### 🌍 Compatibility Notes

Works with any local or remote LLM exposing an **OpenAI-compatible chat API**, including:

| Model                 | Notes                               |
|-----------------------|-------------------------------------|
| **Qwen 1.5 / Qwen 2** | Strong multilingual support         |
| **Mistral / Mixtral** | Balanced quality and speed          |
| **LLaMA 2 / 3**       | General-purpose multilingual models |
| **DeepSeek**          | Strong reasoning + translation      |

---
