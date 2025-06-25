# 📘 Script: `translate_book_lmstudio.py`

This script automates the translation of Markdown files using a local instance of LM Studio via its REST API.

## ✅ Features

- Translates a single Markdown file or an entire directory
- Uses paragraph-based chunking for large files to avoid context overflow
- Preserves formatting
- Works with any LM Studio-compatible model (e.g., LLaMA 3, Deepseek, Mistral)

---

## 🔧 Requirements

- [LM Studio](https://lmstudio.ai/) running locally with a model loaded
- Python 3.10+ with `requests` installed
- Poetry (if using `poetry run`)

---

## 🚀 Usage

From the project root:

```bash
poetry run translate-book --target-lang fr
```

Optional arguments:

* `--source-lang` (default: `en`)

* `--target-lang` (required)

* `--base-dir` (default: `manuscript`)

* * *

🧪 Example
----------

To translate English files to Spanish:

```bash
poetry run translate-book --target-lang es
```

To translate only one file, use the function programmatically:

```python
from scripts.translate_book_lmstudio import translate_markdown_file

translate_markdown_file(
    "manuscript/front-matter/toc.md",
    source_lang="en",
    target_lang="fr",
    model="deepseek-r1-distill-qwen-7b"
)
```

* * *

💡 Tip
------

If a file is too long, the script will automatically split it into paragraphs before translating.

* * *

📂 File Structure Assumption
----------------------------

The script assumes a project layout like:

```
project-root/
├── manuscript/
│   ├── back-matter/
│   ├── chapters/
│       └── chapter-01.md
│   ├── front-matter/
│       └── toc.md
└── scripts/
    └── translate_book_lmstudio.py
```

* * *
