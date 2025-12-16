# 📘 Script: `translate_book_lmstudio.py`

This script automates the translation of Markdown files using a **local instance of LM Studio** via its REST API, or any compatible OpenAI-style LLM service.

## ✅ Features

* **Translates entire directories or individual files** (Markdown `.md` files).
* **Paragraph-based chunking** to prevent context limit errors during translation.
* **Preserves Markdown formatting** (headings, lists, code blocks, links, etc.).
* Compatible with **any LM Studio-compatible model** (e.g., LLaMA, Mistral, Qwen, Deepseek).

---

## 🔧 Requirements

* **[LM Studio](https://lmstudio.ai/)** or any **OpenAI-compatible REST API** running locally or remotely.
* **Python 3.10+** with `requests` installed.
* **Poetry** (optional, for running with `poetry run`).
* **Model** (like LLaMA 2, Mistral, Qwen, etc.) running via LM Studio or a compatible LLM provider.

---

## 🚀 Usage

From the project root:

```bash
poetry run translate-book --target-lang fr
```

### Optional arguments:

* `--source-lang` (default: `en`): The language of the original content.
* `--target-lang` (required): The language you want to translate the files into.
* `--base-dir` (default: `manuscript`): The folder containing your `.md` files.
* `--output-dir` (optional): Directory to write translated files (by default, the original files are overwritten).
* `--model` (optional): The model ID to use for translation (default is auto-detected from `/v1/models`).
* `--force` (optional): Force translation even if the target file is newer than the source.
* `--api-url` (optional): Custom API endpoint URL for LLM chat completions (default: `http://localhost:1234/v1/chat/completions`).
* `--models-url` (optional): Custom URL for fetching available model IDs (default: `http://localhost:1234/v1/models`).

---

## 🧪 Example

To translate all English `.md` files to Spanish:

```bash
poetry run translate-book --target-lang es
```

To translate only one file:

```python
from scripts.translate_book_lmstudio import translate_markdown_file

translate_markdown_file(
    "manuscript/front-matter/toc.md",
    source_lang="en",
    target_lang="fr",
    model="deepseek-r1-distill-qwen-7b"
)
```

---

## 💡 Tips

* If a file is too long, the script will automatically split it into paragraphs to ensure it stays within context limits.
* If you want to keep original files intact, specify the `--output-dir` option to direct translations into a separate folder.
* Ensure the LM Studio server is running **before** you execute the script.

---

## 📂 File Structure Assumption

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

The `manuscript/` folder is the default location for Markdown content, and `scripts/` contains the translation tool.

---

## 🧩 Extendability

* This script can be easily extended to support additional features like **glossary-based translations**, **language-specific tweaks**, or even **second-pass refinement** (e.g., using GPT-4 for tone adjustment).
* The code is designed to be **modular and customizable**, so you can modify it to suit your specific needs (e.g., add support for different file formats, enhance caching, etc.).

---

If you need help customizing the script further or want to integrate additional features like a **translation memory system**, feel free to reach out!

---

### 🌍 Compatibility Notes

The script works with any **local or remote LLM** that exposes a **REST API** in the **OpenAI-style chat format**. Models like:

| Model                     | Description                                     |
| ------------------------- | ----------------------------------------------- |
| **Qwen 1.5 / Qwen 2**     | High-quality multilingual models from Alibaba   |
| **Mistral 7B / Mixtral**  | Balanced translation and reasoning              |
| **LLaMA 2 / 3**           | General-purpose with solid multilingual support |
| **Deepseek / MoE Models** | Specialized in multilingual reasoning           |

All models are compatible as long as they use the **chat-completions API format**.

---

### 🔄 Optional: Refining Translations

After translation, you can add a second step for **refinement** (e.g., polishing the translation using another model like GPT-4). This can be achieved by chaining a second translation step after the initial pass to fine-tune specific sections or adjust tone and style.

---
