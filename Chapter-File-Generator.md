📘 Chapter File Generator
=========================

This tool helps you **automatically create empty Markdown files** for chapters in your book project. It is designed to work with a typical structure like:

```
your-project/
├── manuscript/
│   └── chapters/
│       ├── 01-chapter.md
│       ├── 02-chapter.md
│       └── ...
```

The script is written in **Python**, designed for use with **Poetry**, and includes a command-line interface for convenience.

* * *

✨ Features
----------

* ✅ Automatically finds the next available chapter number
    
* ✅ Supports manually defining the starting chapter number
    
* ✅ Creates correctly formatted filenames like `03-chapter.md`, `04-chapter.md`, etc.
    
* ✅ Ensures the `manuscript/chapters/` directory exists
    
* ✅ Integrates cleanly with **Poetry CLI**
    
* ✅ Supports both default and custom project directory locations
    

* * *

📁 Folder Structure & Script Location
-------------------------------------

By default, the script operates on the following folder structure:

```
<project-root>/
├── manuscript/
│   └── chapters/
└── scripts/
    └── create_chapters.py
```

📌 **The script file is located at**:  
`./scripts/create_chapters.py`

If no `--project-dir` is provided, it defaults to:

```
./manuscript/chapters/
```

* * *

⚙️ Installation & Setup
-----------------------

1. Make sure `create_chapters.py` is located in `scripts/`.
    
2. In your `pyproject.toml`, register the script like so:
    

```toml
[tool.poetry.scripts]
create-chapters = "scripts.create_chapters:main"
```

3. Run `poetry install` if needed.
    
This allows you to run the script from anywhere inside your project using:

```bash
poetry run create-chapters
```

No need to call the script file directly — Poetry will automatically resolve the entry point and execute `main()` inside `scripts/create_chapters.py`.

* * *

🚀 Usage Examples
-----------------

### 1. Automatically create the next 5 chapters

```bash
poetry run create-chapters --total 5
```

🟢 Output: Files like `03-chapter.md` to `07-chapter.md`  
📁 Location: `./manuscript/chapters/`

* * *

### 2. Start from a specific chapter number

```bash
poetry run create-chapters --start 3 --total 7
```

🟢 Output:

```
✓ Created: YOUR-ABSOLUTE-PROJECT-PATH/manuscript/chapters/03-chapter.md
✓ Created: YOUR-ABSOLUTE-PROJECT-PATH/manuscript/chapters/04-chapter.md
✓ Created: YOUR-ABSOLUTE-PROJECT-PATH/manuscript/chapters/05-chapter.md
✓ Created: YOUR-ABSOLUTE-PROJECT-PATH/manuscript/chapters/06-chapter.md
✓ Created: YOUR-ABSOLUTE-PROJECT-PATH/manuscript/chapters/07-chapter.md
✓ Created: YOUR-ABSOLUTE-PROJECT-PATH/manuscript/chapters/08-chapter.md
✓ Created: YOUR-ABSOLUTE-PROJECT-PATH/manuscript/chapters/09-chapter.md
```

* * *

### 3. Use a custom project folder

```bash
poetry run create-chapters --project-dir my-book --total 3
```

🟢 Output: Files created inside `my-book/manuscript/chapters/`

* * *

🧠 How It Works
---------------

1. It scans the target folder for existing chapter files.
    
2. If no `--start` is provided, it calculates the next available chapter number.
    
3. If `--start` is specified, it begins from that number.
    
4. It creates empty Markdown files like `08-chapter.md`, `09-chapter.md`, etc.
    

* * *

💡 Common Scenarios
-------------------

### ✅ New book project

```bash
poetry run create-chapters --total 10
```

Creates:

```
01-chapter.md to 10-chapter.md
```

* * *

### ✅ Extend existing list

```bash
poetry run create-chapters --total 3
```

If last file is `07-chapter.md`, it adds:

```
08-chapter.md to 10-chapter.md
```

* * *

### ✅ Manual override for a gap

```bash
poetry run create-chapters --total 2 --start 20
```

Creates:

```
20-chapter.md
21-chapter.md
```

* * *

🛠 Optional Extensions
----------------------

Future enhancements you might consider:

* Add headings like `# Chapter 03` in each file
    
* Add support for part-based structure (e.g., `part-1/01-chapter.md`)
    
* Add `--dry-run` to preview changes
    
* Log file creation events to a `.log` file
    

* * *

📜 License
----------

The script is open for reuse and adaptation under your project’s license.

* * *