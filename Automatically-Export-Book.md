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

*(…unchanged content about why Pandoc needs absolute paths…)*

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

*(…unchanged)*

---

### **3️⃣ Add a Cover to EPUB**

*(…unchanged)*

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
