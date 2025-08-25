# Full Export Book Script Documentation

## 📚 Overview

The `full_export_book.py` script automates the export of a book into multiple formats (**Markdown, PDF, EPUB, DOCX**) using **Pandoc**.

### ✨ Features

- 👉 Converts **relative image paths** to **absolute paths** before export (optional)
- 👉 Handles **both Markdown images (`![alt](path)`) and HTML `<img>` / `<figure>` tags**
- 👉 Exports book content into multiple formats using **Pandoc**
- 👉 Converts **absolute paths back to relative paths** after export (optional)
- 👉 Supports **custom arguments** for flexible execution
- 👉 **Optional EPUB cover image support via `--cover` parameter**
- 👉 **Auto-detects language from `metadata.yaml` (or override with `--lang`)**
- 👉 **Poetry integration**: Run via `poetry run full-export`

---

## ❓ Why Convert Paths to Absolute?

### 🔍 **The Problem**

Pandoc **does not always resolve relative paths correctly**, especially when exporting to:

- **PDF (via LaTeX)**
- **EPUB (due to internal resource handling)**
- **DOCX (for embedded images)**

Example **problematic image reference**:

```markdown
![Figure 1](../../assets/figures/diagram.png)
```

This may result in **broken references or missing images**.

### ✅ **The Solution**

Before export, the script **automatically converts** all image paths to **absolute paths**:

```markdown
![Figure 1](/absolute/path/to/assets/figures/diagram.png)
```

This ensures:

- **No missing images** in **PDF, EPUB, and DOCX**
- **Platform-independent behavior** (Windows, macOS, Linux)
- **Correct image embedding across formats**

After export, the script **restores relative paths** to keep the Markdown clean.

---

## 🚀 Installation & Requirements

### **1️⃣ Install Pandoc**

Ensure **Pandoc** is installed:  
🔗 [https://pandoc.org/installing.html](https://pandoc.org/installing.html)

```bash
pandoc --version
```

### **2️⃣ Install Python & Poetry**

Ensure **Python 3.13+** and **Poetry** are installed:

```bash
python3 --version
poetry --version
```

If Poetry is missing:

```bash
pip install poetry
```

### **3️⃣ Install Dependencies**

Run:

```bash
poetry install
```

---

## 🛠 How to Use

### **1️⃣ Default Export (All Formats)**

```bash
poetry run full-export
```

This will:

* Convert images to **absolute paths**
* Compile the book into **Markdown, PDF, EPUB, and DOCX**
* Restore **relative paths** after export

---

### **2️⃣ Export Specific Formats**

Specify formats using `--format` (comma-separated):

**Available formats:**

- `markdown` (GitHub Flavored Markdown)
- `pdf`
- `epub`
- `docx`

Example: **Export only PDF and EPUB**

```bash
poetry run full-export --format pdf,epub
```
---

### **3️⃣ Add a Cover to EPUB**

Use the `--cover` option to specify a cover image for the EPUB:

```bash
poetry run full-export --format=epub --cover=assets/covers/cover.jpg
```

📌 Notes:

* Only applies to **EPUB** export

* If used without `--format=epub`, it will be ignored

* Supported formats: `.jpg`, `.jpeg`, `.png`

---

### **4️⃣ Skip Image Processing**

If images are already correctly linked, you can **skip all image conversion steps**:

```bash
poetry run full-export --skip-images
```

🚀 Skips both path rewriting and `<img>` tag transformations.

---

### **5️⃣ Keep Relative Paths (NEW)**

If you are using `<figure>` tags (or otherwise want to preserve relative paths), use:

```bash
poetry run full-export --keep-relative-paths
```

✅ This will:

* **Skip Step 1 (Convert to absolute paths)**
* **Skip Step 4 (Restore relative paths)**
* Leave all image/URL references as-is

📌 Useful when your publishing environment already handles relative paths correctly.

---

### **6️⃣ Force EPUB 2 Format (Epubli Compatibility)**

*(…unchanged)*

---

### **7️⃣ Specify Language Metadata (Optional)**

*(…unchanged)*

---

## ⚠️ Troubleshooting

Add this under **3️⃣ Images Missing**:

> 🔧 If you’re using `--keep-relative-paths`, make sure your target platform supports relative image references. Pandoc + LaTeX for PDF, for example, may still require absolute paths.

---

✅ This way your Wiki now documents **both approaches**:

* `--skip-images` → skip *all* image-related scripts
* `--keep-relative-paths` → skip only path rewriting (but still allows image tags to be handled naturally with `<figure>`)

---

### ⚙️ Image Handling Options

The script now supports **three different ways** of handling images.
Use the one that fits your workflow:

| Mode                        | Steps Executed                                                                       | Paths After Export           | When to Use                                                                         |
| --------------------------- | ------------------------------------------------------------------------------------ | ---------------------------- | ----------------------------------------------------------------------------------- |
| **Default** *(no flags)*    | ✅ Step 1 (convert to absolute)<br>✅ Step 4 (restore to relative)<br>✅ Tag conversion | Restored to **relative**     | Best for Pandoc (ensures images work in PDF/EPUB/DOCX while keeping Markdown clean) |
| **`--skip-images`**         | ❌ Step 1<br>❌ Step 4<br>❌ Tag conversion                                             | Whatever is in your Markdown | Fastest option, skips all image handling (use if your Markdown is already clean)    |
| **`--keep-relative-paths`** | ❌ Step 1<br>❌ Step 4<br>✅ Tag handling (if relevant)                                 | Preserves **relative paths** | Best when using `<figure>` or when your toolchain already supports relative paths   |


```mermaid
flowchart TD
    A([Start]) --> B{Flag?}
    B -->|--skip-images| C[Skip Step 1\nSkip Step 4\nSkip tag conversion]
    B -->|--keep-relative-paths| D[Skip Step 1\nRun tag handling\nSkip Step 4]
    B -->|No flags| E[Run Step 1\nRun tag handling to-absolute]

    C --> F[Step 2: Prepare output folder\nEnsure metadata]
    D --> F
    E --> F

    F --> G[Step 3: Compile\nmarkdown, pdf, epub, docx]
    G --> H{After compile}

    H -->|--skip-images| I[Step 4: Skipped\npaths unchanged]
    H -->|--keep-relative-paths| J[Step 4: Skipped\npaths remain relative]
    H -->|Default| K[Step 4: Restore paths to relative\nTag handling to-relative]

    I --> L[Step 5: Validation\nepub, pdf, docx, md]
    J --> L
    K --> L
```


**Legend**

* **Run** (green): step is executed
    
* **Skipped** (dark gray): step is not executed
    
* Branching is decided in this order:
    
    1. `--skip-images` → skip all image-related work
        
    2. `--keep-relative-paths` → only skip path rewrites (keep relative paths)
        
    3. No flags → default behavior (absolute → compile → restore to relative)
        

---

### 🔑 Quick Reference

* Use **Default** if you want **maximum compatibility** with Pandoc and platforms like PDF/EPUB/DOCX.
* Use **`--skip-images`** if you want **speed** and have no broken links.
* Use **`--keep-relative-paths`** if you rely on `<figure>` tags or know that relative paths will be resolved correctly downstream.

---
