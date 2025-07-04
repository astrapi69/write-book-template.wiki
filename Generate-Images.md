🖼 Generate and Inject Chapter Images
-------------------------------------

This guide explains how to **automatically generate AI images** for your book and **inject** them into Markdown chapters. It also shows how to customize and fill in the pre-generated image prompt template included in the repository.

* * *

📌 Overview
-----------

| Task | File / Script | Description |
| --- | --- | --- |
| 🧠 Generate images | `scripts/generate_images.py` | Uses DeepAI to create chapter illustrations from prompts |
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
│   │   └── ...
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

2. **Set your DeepAI API key in `.env`**
    

```dotenv
DEEPAI_API_KEY=your_deepai_key_here
```

3. **Register CLI commands (optional)**
    

In your `pyproject.toml`:

```toml
[tool.poetry.scripts]
generate-images = "scripts.generate_images:main"
inject-images = "scripts.inject_images:main"
```

* * *

🧰 Image Prompt Generation Template
-----------------------------------

The file `scripts/data/image_prompt_generation_template.json` is already created when initializing the repository. You can pass it to an AI (like ChatGPT) to generate meaningful prompts.

### ✏️ Customize It

You’ll find fields like:

```json
{
  "project_name": "your_project_name",
  "structure": {
    "chapter_path": "manuscript/chapters/",
    "assets_path": "assets/figures/",
    "image_prompt_file": "scripts/data/image_prompts.json"
  },
  "image_generation": {
    "style": "cinematic, sci-fi realism, moody lighting"
  },
  "tasks": [
    {
      "name": "Insert illustrations",
      "description": "Add images to Markdown files below the chapter title..."
    }
  ],
  ...
}
```

🧠 You can use this as a **context file** for AI image prompt generation.

* * *

🧠 Step 1: Create Image Prompts
-------------------------------

Manually or with an AI, create your `image_prompts.json` file based on the template. Example:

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
poetry run generate-images
```

### 🧪 Dry-run

```bash
poetry run generate-images --dry-run
```

✅ Skips existing images  
❌ Logs failures  
🎨 Applies default style (from `settings.style`)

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

📥 It injects lines like this below each `# Chapter` heading:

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

* Keep chapter files named like `01-chapter.md`, `02-chapter.md`, etc.
    
* Ensure prompt filenames follow the format `chapter_01_...png`
    
* Place generated images in `assets/figures/`
    
* Use dry-run modes when testing your prompt file or integration
    
* You can reuse prompt templates for future books or translated versions
    

* * *