🖼 Generate and Inject Chapter Images
=====================================

**Updated for:**

* ✅ Default paths for prompt file and output directory

* ✅ Chapter-based prompts

* ✅ Character profile injection

* ✅ Style override support

* ✅ CLI overrides (e.g., API key)

* ✅ Auto-skip existing images

* * *

📌 Overview
-----------

| Task                      | File / Script                                      | Description                                                       |
|---------------------------|----------------------------------------------------|-------------------------------------------------------------------|
| 🧠 Generate images        | the `generate-images` CLI command                  | Creates images using DeepAI based on structured JSON prompt files |
| ✍️ Inject into chapters   | the `inject-images` CLI command                    | Inserts `![image](...)` tags into Markdown files                  |
| 🧰 Character descriptions | `character_profiles.json` (managed by manuscripta) | Stores reusable character descriptions for image prompts          |
| 🧰 Prompt JSON file       | `image_prompts.json` (managed by manuscripta)      | Default prompt template with chapters, characters, and prompts    |

* * *

📁 Directory Structure (Example)
--------------------------------

```
project-root/
├── manuscript/
│   └── chapters/
│       ├── 01-holiday-in-ohio.md
│       └── ...
├── assets/
│   ├── illustrations/                     ← 🖼 Output images (default)
│   └── prompts/
│       └── holiday_ch1_prompts.json       ← Alternative prompt file (optional)
│
├── .env                                   ← Set your API key here
```

* * *

⚙️ Setup
--------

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
the manuscripta library
generate-images = "scripts.generate_images:main"
inject-images = "scripts.inject_images:main"
```

* * *

🧠 Step 1: Create Prompt JSON File
----------------------------------

The file must define a `style` and a list of `chapters`. Each chapter contains image prompts with optional character
references.

Example (`image_prompts.json` (managed by manuscripta)):

```json
{
  "style": "comic book, colorful, cinematic lighting",
  "chapters": [
    {
      "title": "Chapter 1 – Arrival",
      "prompts": [
        {
          "character": [
            "Chris",
            "Das Auto"
          ],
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

* * *

👥 Step 2: Create Character Profiles
------------------------------------

Stored in `character_profiles.json` (managed by manuscripta):

```json
{
  "Chris": "a cartoon boy around 13 years old, clever, casual travel clothes, comic style",
  "Das Auto": "a shiny red convertible with a white racing stripe",
  "Hotelbesitzer": "a creepy cartoon hotel owner with glowing eyes and wild hair, comic horror"
}
```

* * *

🎨 Step 3: Generate Images
--------------------------

### 🧾 Using Defaults (no arguments)

```bash
poetry run generate-images
```

This uses:

* Prompt file: `image_prompts.json` (managed by manuscripta)

* Output directory: `assets/illustrations`

### 🧾 With Custom Prompt File or Output Directory

```bash
poetry run generate-images \
  --prompt-file assets/prompts/holiday_ch1_prompts.json \
  --output-dir assets/illustrations
```

### 🔐 Use a different API key

```bash
poetry run generate-images \
  --api-key sk-your-deepai-key
```

If `--api-key` is omitted, the script uses the value from `.env`.

* * *

✍️ Step 4: Inject Images into Markdown Chapters
-----------------------------------------------

```bash
poetry run inject-images
```

### 🧪 Dry-run

```bash
poetry run inject-images --dry-run
```

Adds image markdown like:

```markdown
![image](../assets/illustrations/holiday_ch1_01_arrival.png)
```

* * *

🧾 Example Summary Output
-------------------------

```
📄 Chapters processed:    1
🧠 Prompts in total:     5
✅ Images generated:     4
⏭️  Skipped (exists):    1
❌ Errors:               0
```

* * *

✅ Tips
------

* Use consistent filenames like `holiday_ch1_01_arrival.png`

* Define default prompt styles to unify your visual output

* Separate characters from prompts for modularity

* Use `--api-key` to override or rotate credentials

* Works great with `inject-images` and Pandoc/HTML exporters

* * *
