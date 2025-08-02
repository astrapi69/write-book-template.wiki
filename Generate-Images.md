# 🖼 Generate and Inject Chapter Images

*Updated for multi-character prompt files with chapter support*

This guide explains how to **automatically generate AI images** for your comic or book based on structured JSON prompt files. It now supports:

* ✅ Character profile injection
* ✅ Chapter-based prompts
* ✅ Style overrides
* ✅ Skipping existing images
* ✅ CLI API key support

---

## 📌 Overview

| Task                      | File / Script                          | Description                                                               |
| ------------------------- | -------------------------------------- | ------------------------------------------------------------------------- |
| 🧠 Generate images        | `scripts/generate_images.py`           | Creates images using DeepAI and prompts; supports chapters and characters |
| ✍️ Inject into chapters   | `scripts/inject_images.py`             | Inserts `![image](...)` tags into Markdown files                          |
| 🧰 Character descriptions | `scripts/data/character_profiles.json` | Describes each figure for prompt generation                               |
| 🧰 Prompt template        | `assets/prompts/your_project.json`     | JSON template with chapters, characters, and prompts                      |

---

## 📁 Directory Structure (Example)

```
project-root/
├── manuscript/
│   └── chapters/
│       ├── 01-holiday-in-ohio.md
│       └── ...
├── assets/
│   ├── illustrations/
│   │   ├── holiday_ch1_01_arrival.png
│   └── prompts/
│       └── holiday_ch1_prompts.json
├── scripts/
│   ├── generate_images.py
│   └── inject_images.py
│
├── scripts/data/
│   └── character_profiles.json
│
├── .env
```

---

## ⚙️ Setup

1. **Install dependencies**

```bash
poetry install
```

2. **Set your DeepAI API key in `.env`**

```dotenv
DEEPAI_API_KEY=your_deepai_key_here
```

3. **Optional: Register CLI shortcuts**

```toml
[tool.poetry.scripts]
generate-images = "scripts.generate_images:main"
inject-images = "scripts.inject_images:main"
```

---

## 🧠 Step 1: Create Chapter-Based Prompt File

A valid prompt JSON includes:

```json
{
  "style": "comic book, colorful, cinematic lighting",
  "chapters": [
    {
      "title": "Chapter 1 – Arrival",
      "prompts": [
        {
          "character": ["Chris", "Das Auto"],
          "prompt": "driving toward a city sign that says 'Welcome to Ohio', excited faces",
          "filename": "holiday_ch1_01_arrival.png"
        },
        {
          "character": "Hotelbesitzer",
          "prompt": "lurking behind the hotel desk, eyes glowing",
          "filename": "holiday_ch1_04_owner.png"
        }
      ]
    }
  ]
}
```

---

## 📘 Step 2: Create Character Profiles

Stored in `scripts/data/character_profiles.json`:

```json
{
  "Chris": "a cartoon boy around 13 years old, clever, casual travel clothes, comic style",
  "Hotelbesitzer": "a creepy cartoon hotel owner with glowing eyes and wild hair, comic horror"
}
```

---

## 🎨 Step 3: Generate Images

```bash
python scripts/generate_images.py \
  --prompt-file assets/prompts/holiday_ch1_prompts.json \
  --output-dir assets/illustrations
```

### Optional: Use a custom API key

```bash
python scripts/generate_images.py \
  --prompt-file assets/prompts/holiday_ch1_prompts.json \
  --output-dir assets/illustrations \
  --api-key sk-your-deepai-key
```

If not provided, the script falls back to `.env`.

---

## ✍️ Step 4: Inject Images into Markdown Chapters

```bash
poetry run inject-images
```

### 🧪 Dry-run

```bash
poetry run inject-images --dry-run
```

This inserts image markdown blocks like:

```markdown
![image](../assets/illustrations/holiday_ch1_01_arrival.png)
```

---

## 📊 Example Summary Output

```
📄 Chapters processed:    1
🧠 Prompts in total:     7
✅ Images generated:     6
⏭️  Skipped (exists):    1
❌ Errors:               0
```

---

## ✅ Tips

* Use short, consistent filenames like `holiday_ch1_01_arrival.png`
* Structure prompt JSONs by chapter for clarity
* Keep character descriptions in one central file
* Use `--api-key` to rotate keys or test alternate accounts
* Combine with your AI export pipeline or HTML renderer if needed

---
