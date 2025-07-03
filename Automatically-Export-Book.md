Full Export Book Script Documentation
=====================================

📚 Overview
-----------

The `full_export_book.py` script automates the export of a book into multiple formats (**Markdown, PDF, EPUB, DOCX**) using **Pandoc**.

### ✨ Features

👉 Converts **relative image paths** to **absolute paths** before export  
👉 Handles **both Markdown images (`![alt](path)`) and HTML `<img>` tags**  
👉 Exports book content into multiple formats using **Pandoc**  
👉 Converts **absolute paths back to relative paths** after export  
👉 Supports **custom arguments** for flexible execution  
👉 **Optional EPUB cover image support via `--cover` parameter**  
👉 **Auto-detects language from `metadata.yaml` (or override with `--lang`)**  
👉 **Poetry integration**: Run via `poetry run full-export`

* * *

❓ Why Convert Paths to Absolute?
--------------------------------

### 🔍 **The Problem**

Pandoc does not always resolve relative paths correctly, especially when exporting to:

* **PDF (via LaTeX)**
    
* **EPUB (due to internal resource handling)**
    
* **DOCX (for embedded images)**
    

Example problematic image reference:

```markdown
![Figure 1](../../assets/figures/diagram.png)
```

This may result in broken references or missing images.

### ✅ **The Solution**

Before export, the script automatically converts all image paths to absolute paths:

```markdown
![Figure 1](/absolute/path/to/assets/figures/diagram.png)
```

After export, relative paths are restored to keep your Markdown files clean and portable.

* * *

🚀 Installation & Requirements
------------------------------

### **1️⃣ Install Pandoc**

Ensure Pandoc is installed:  
🔗 [https://pandoc.org/installing.html](https://pandoc.org/installing.html)

```bash
pandoc --version
```

### **2️⃣ Install Python & Poetry**

```bash
python3 --version
poetry --version
```

If Poetry is missing:

```bash
pip install poetry
```

### **3️⃣ Install Dependencies**

```bash
poetry install
```

* * *

🛠 How to Use
-------------

### **1️⃣ Default Export (All Formats)**

```bash
poetry run full-export
```

This will:

* Convert images to absolute paths
    
* Compile the book into Markdown, PDF, EPUB, and DOCX
    
* Restore relative paths after export
    

* * *

### **2️⃣ Export Specific Formats**

```bash
poetry run full-export --format pdf,epub
```

Available formats:

* `markdown`
    
* `pdf`
    
* `epub`
    
* `docx`
    

* * *

### **3️⃣ Add a Cover to EPUB**

```bash
poetry run full-export --format=epub --cover=assets/covers/cover.jpg
```

📌 Notes:

* Only applies to EPUB
    
* Supported formats: `.jpg`, `.jpeg`, `.png`
    

* * *

### **4️⃣ Skip Image Processing**

```bash
poetry run full-export --skip-images
```

🚀 Speeds up builds when you're not changing image paths.

* * *

### **5️⃣ Force EPUB 2 Format (Epubli Compatibility)**

```bash
poetry run full-export --format=epub --cover=assets/covers/cover.jpg --epub2
```

✅ Required by platforms like Tolino and Epubli.

📘 More details:  
👉 [Export to EPUB 2 – Compatibility Guide](https://github.com/astrapi69/write-book-template/wiki/Export-to-EPUB-2)

* * *

### **6️⃣ Specify Language Metadata (Optional)**

The script auto-detects the language from `config/metadata.yaml`.  
However, you can override it:

```bash
poetry run full-export --lang de
```

🧠 Behavior:

* If `--lang` is not provided, the script uses `lang:` from `metadata.yaml`
    
* If both exist and mismatch, a **warning** is shown
    
* If neither is set, defaults to `'en'`
    

Example in `config/metadata.yaml`:

```yaml
title: "My Book"
author: "Author Name"
lang: "en"
```

* * *

📃 Logs
-------

All logs are saved in `export.log`.

To monitor live:

```bash
tail -f export.log
```

* * *

📂 Project Structure
--------------------

```plaintext
book-project/
├── manuscript/
│   ├── chapters/
│   ├── front-matter/
│   ├── back-matter/
│   ├── figures/
│   ├── tables/
├── assets/
│   ├── covers/
│   ├── figures/
├── config/
│   ├── metadata.yaml
│   ├── styles.css
│   ├── template.tex
├── output/
├── scripts/
│   ├── convert_to_absolute.py
│   ├── convert_to_relative.py
│   ├── convert_img_tags.py
│   ├── full_export_book.py
│   ├── ...
├── full-export-documentation.md
├── README.md
```

* * *

⚠️ Troubleshooting
------------------

### Pandoc not found?

```bash
brew install pandoc  # macOS
sudo apt install pandoc  # Debian/Ubuntu
choco install pandoc  # Windows
```

### EPUB cover not showing?

* Use `--cover=...`
    
* Use valid formats: `.jpg`, `.png`
    

### Language mismatch warning?

You'll see:

```
⚠️⚠️⚠️ LANGUAGE MISMATCH DETECTED ⚠️⚠️⚠️
Metadata file says: 'de' but CLI argument is: 'en'
Using CLI argument value.
```

This is just a warning. It still works, but you may want to keep it consistent.

* * *

🎉 Final Notes
--------------

This script helps you create a **clean, professional, multi-format export** of your book with:

* 📦 automatic asset handling
    
* 🌍 multi-language metadata support
    
* 💻 full CLI integration with Poetry
    
* ✅ EPUB 2 compatibility for commercial distribution
    

For emoji compatibility, cover images, and other enhancements, check the Wiki.

* * *
