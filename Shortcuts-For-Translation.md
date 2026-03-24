🌍 Translation Shortcuts (`shortcuts_translate.py`)
===================================================

This module provides shortcut commands to translate your book manuscript using the **DeepL API**. You can translate
between supported languages via the command line or predefined functions.

Shortcuts are implemented in:

* ✅ `translate shortcuts CLI` (dispatcher + shortcut functions)

* 🧩 Uses the `translate-book-deepl` command from manuscripta internally

* * *

🚀 How to Use Translation Shortcuts
-----------------------------------

### ✅ Option 1: Generic CLI with Language Codes

Translate using `poetry run translate` with full parameters:

```bash
poetry run translate --from EN --to DE --dir manuscript
```

> 💡 Supported language codes: `EN`, `DE`, `ES`, `FR`, `IT`

### ✅ Option 2: Predefined Shortcuts

Use predefined commands for common translations:

```bash
poetry run translate-de-en
poetry run translate-en-es
poetry run translate-de-es
poetry run translate-en-de
```

### ✅ Option 3: Direct Python Execution

```bash
poetry run translate-en-de
```

* * *

📋 Translation Shortcut Overview
--------------------------------

| Poetry Shortcut   | Python Function                                  | Description                                    |
|-------------------|--------------------------------------------------|------------------------------------------------|
| `translate`       | `translate()`                                    | General CLI for custom source/target languages |
| `translate-de-en` | `translate_manuscript_from_german_to_english()`  | German → English                               |
| `translate-en-de` | `translate_manuscript_to_german()`               | English → German                               |
| `translate-en-es` | `translate_manuscript_from_english_to_spanish()` | English → Spanish                              |
| `translate-de-es` | `translate_manuscript_from_german_to_spanish()`  | German → Spanish                               |

> 📂 Default folder: `manuscript/`  
> You can override with `--dir your_folder` in generic mode.

* * *

🧭 Translation CLI Help

```bash
poetry run translate --help
```

Outputs:

```
usage: shortcuts_translate.py --from {EN,DE,ES,FR,IT} --to {EN,DE,ES,FR,IT} [--dir PATH]

Translate a manuscript from one language to another using DeepL

optional arguments:
  --from       Source language code (EN, DE, etc.)
  --to         Target language code (EN, DE, etc.)
  --dir        Folder containing markdown files (default: manuscript)
```

* * *

> ✍️ **Note:** Poetry shortcuts use `kebab-case` (`translate-de-en`),  
> Python dispatcher functions use `snake_case` (`translate_manuscript_from_german_to_english()`).

* * *
