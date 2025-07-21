🌐 Translation CLI Commands
---------------------------

This project provides a flexible set of translation shortcuts and a universal CLI command to translate Markdown manuscripts using the DeepL API.

* * *

### 🚀 Available Shortcuts

You can run these commands directly using Poetry:

```bash
poetry run translate_manuscript_to_german
poetry run translate_manuscript_from_german_to_english
poetry run translate_manuscript_from_english_to_spanish
poetry run translate_manuscript_from_german_to_spanish
```

Short aliases for quicker access:

```bash
poetry run translate-en-de
poetry run translate-de-en
poetry run translate-en-es
poetry run translate-de-es
```

Each command uses the default `manuscript` directory and predefined language pairs.

* * *

### 🌍 Universal Translation Command

You can also use a generic `translate` CLI command for any source/target combination:

```bash
poetry run translate --from <SOURCE_LANG> --to <TARGET_LANG> [--dir <DIRECTORY>]
```

#### ✅ Examples

```bash
poetry run translate --from EN --to DE
poetry run translate --from DE --to ES --dir manuscript
poetry run translate --from EN --to FR
```

#### ✅ Supported Language Codes

| Code | Language |
| --- | --- |
| EN | English |
| DE | German |
| ES | Spanish |
| FR | French |
| IT | Italian |

> ℹ️ Add more language codes in `scripts/shortcuts_translate.py` under the `SUPPORTED_LANGS` dictionary.

* * *

### ⚠️ Validation & Safety

* ✅ Only supported language codes are accepted
    
* ✅ Will abort with a clear error if source and target are the same
    
* ✅ Directory defaults to `manuscript` but can be overridden
    

* * *

### 🛠 Registering Shortcuts in `pyproject.toml`

Ensure the following entries are included under `[tool.poetry.scripts]`:

```toml
translate = "scripts.shortcuts_translate:translate"

# Verbose shortcuts
translate_manuscript_to_german = "scripts.shortcuts_translate:translate_manuscript_to_german"
translate_manuscript_from_german_to_english = "scripts.shortcuts_translate:translate_manuscript_from_german_to_english"
translate_manuscript_from_english_to_spanish = "scripts.shortcuts_translate:translate_manuscript_from_english_to_spanish"
translate_manuscript_from_german_to_spanish = "scripts.shortcuts_translate:translate_manuscript_from_german_to_spanish"

# Short aliases
translate-en-de = "scripts.shortcuts_translate:translate_manuscript_to_german"
translate-de-en = "scripts.shortcuts_translate:translate_manuscript_from_german_to_english"
translate-en-es = "scripts.shortcuts_translate:translate_manuscript_from_english_to_spanish"
translate-de-es = "scripts.shortcuts_translate:translate_manuscript_from_german_to_spanish"
```

* * *

### 📁 Script Location

All translation logic lives in:

```
scripts/
├── translate_book_deepl.py
└── shortcuts_translate.py
```

* * *
