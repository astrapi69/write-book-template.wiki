🖼 Generate and Inject Chapter Images
=====================================

This guide explains how to **automatically generate AI images** for your book and **inject** them into Markdown chapters. It now supports **custom prompt files**, **custom output directories**, and an optional **API key override** via CLI.

* * *

📌 Overview
-----------

| Task | File / Script | Description |
| --- | --- | --- |
| 🧠 Generate images | `scripts/generate_images.py` | Uses DeepAI to create chapter illustrations from prompts; now supports `--prompt-file`, `--output-dir`, and `--api-key` |
| ✍️ Inject into chapters | `scripts/inject_images.py` | Inserts `![image](...)` into chapter files |
| 🧰 Use image prompt template | `scripts/data/image_prompt_generation_template.json` | Pre-generated JSON template for AI prompt creation |

* * *

📁 Directory Structure (Example)
--------------------------------

```
project-root/
├── manuscript/
│   └── chapters/
│       ├── 01-chapter.md
│       └── ...
├── assets/
│   ├── figures/
│   │   ├── chapter_01_spaceship.png
│   └── prompts/
│       └── image_prompts.json
├── scripts/
│   ├── generate_images.py
│   └── inject_images.py
│
├── scripts/data/
│   └── image_prompt_generation_template.json
│
├── .env
```

* * *

⚙️ Setup
--------

1. **Install dependencies**
    

```bash
poetry install
```

2. **Set your DeepAI API key in `.env` (fallback)**
    

```dotenv
DEEPAI_API_KEY=your_deepai_key_here
```

3. **Optional: Register CLI commands**
    

```toml
[tool.poetry.scripts]
generate-images = "scripts.generate_images:main"
inject-images = "scripts.inject_images:main"
```

* * *

🧠 Step 1: Create Image Prompts
-------------------------------

Manually or with AI, create a `.json` file like:

```json
{
  "settings": {
    "style": "cinematic, sci-fi realism, moody lighting"
  },
  "prompts": [
    {
      "filename": "chapter_01_spaceship_landing.png",
      "text": "A sleek futuristic spaceship landing on a red alien desert"
    },
    {
      "filename": "chapter_02_temple_ruins.png",
      "text": "Ancient stone temple ruins glowing under a twin-moon sky"
    }
  ]
}
```

* * *

🧠 Step 2: Generate Images
--------------------------

```bash
python scripts/generate_images.py \
  --prompt-file assets/prompts/image_prompts.json \
  --output-dir assets/figures
```

### 🧪 Optional: Use a custom API key

```bash
python scripts/generate_images.py \
  --prompt-file assets/prompts/image_prompts.json \
  --output-dir assets/figures \
  --api-key sk-your-deepai-key
```

If `--api-key` is not provided, it falls back to the `.env` variable.

* * *

✍️ Step 3: Inject Images into Markdown Chapters
-----------------------------------------------

```bash
poetry run inject-images
```

### 🧪 Dry-run

```bash
poetry run inject-images --dry-run
```

It inserts image Markdown blocks like:

```markdown
![image](assets/chapter_01_spaceship_landing.png)
```

* * *

📊 Example Summary Output
-------------------------

```
📄 Prompts processed:   12
✅ Images generated:    10
⏭️  Skipped (existing):  2
❌ Errors:              0

📄 Total chapters processed: 12
✅ Images injected:          10
ℹ️ Already had image:       2
❌ No prompt match:         0
❌ Missing image file:      0
```

* * *

✅ Tips
------

* Use descriptive filenames: `chapter_01_...`, `chapter_02_...`
    
* Keep chapter files well-organized in `manuscript/chapters/`
    
* You can generate images for one chapter at a time using different `--prompt-file` and `--output-dir` values
    
* Use `--api-key` to override or rotate between different accounts
    
* Reuse prompt templates across books and languages
    

* * *