🖼 Generate and Inject Chapter Images
-------------------------------------

This guide explains how to **automatically generate images** for your book using AI and **inject** them into the corresponding Markdown chapters.

* * *

📌 Overview
-----------

| Task | Script | Description |
| --- | --- | --- |
| 🧠 Generate images | `generate_images.py` | Uses DeepAI to generate chapter images from text prompts |
| ✍️ Inject into chapters | `inject_images.py` | Adds image links to Markdown files after chapter headings |

* * *

📁 Directory Structure (Example)
--------------------------------

```
project-root/
├── manuscript/
│   └── chapters/
│       ├── 01-chapter.md
│       ├── 02-chapter.md
│       └── ...
├── assets/
│   ├── chapter_01_new_eden_shuttle.png
│   └── prompts/
│       └── image_prompts.json
├── scripts/
│   ├── generate_images.py
│   └── inject_images.py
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
    

```
DEEPAI_API_KEY=your_deepai_key_here
```

3. **Register CLI commands in `pyproject.toml`**
    

```toml
[tool.poetry.scripts]
generate-images = "scripts.generate_images:main"
inject-images = "scripts.inject_images:main"
```

* * *

🧠 Step 1: Generate Images
--------------------------

### 📄 Prompt File Format: `image_prompts.json`

```json
{
  "settings": {
    "style": "digital painting, dramatic lighting"
  },
  "prompts": [
    {
      "filename": "chapter_01_new_eden_shuttle.png",
      "text": "A futuristic shuttle landing on New Eden"
    },
    {
      "filename": "chapter_02_desert_ruins.png",
      "text": "Ancient ruins buried in the sands of an alien planet"
    }
  ]
}
```

### 🚀 Run the generator

```bash
poetry run generate-images
```

### 🧪 Dry-run (simulate without API calls)

```bash
poetry run generate-images --dry-run
```

* * *

✍️ Step 2: Inject Images into Chapters
--------------------------------------

### 📄 How it works:

* Detects chapter file names like `01-chapter.md`
    
* Matches them to prompt filenames like `chapter_01_something.png`
    
* Inserts an image link after the chapter heading
    

### 🔁 Example Markdown Result

```markdown
# Chapter 1: Arrival

![image](assets/chapter_01_new_eden_shuttle.png)

The sky shimmered as the shuttle descended...
```

### 🚀 Run the injector

```bash
poetry run inject-images
```

### 🧪 Dry-run (simulate injections)

```bash
poetry run inject-images --dry-run
```

* * *

📊 Output Summary (Example)
---------------------------

```
📄 Total chapters processed: 10
✅ Images injected:          6
ℹ️ Already had image:       3
❌ No prompt match:         0
❌ Missing image file:      1
```

* * *

✅ Tips
------

* Ensure filenames in the prompt JSON match the `chapter_XX` format.
    
* Use dry-run mode to test before making changes.
    
* Prompts can be reused across projects with different styles.
    

* * *