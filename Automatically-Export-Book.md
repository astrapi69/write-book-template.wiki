# Full Export Book Script Documentation

## 📚 Overview

The `full_export_book.py` script automates the export of a book into multiple formats (**Markdown, PDF, EPUB, DOCX**) using **Pandoc**.

### ✨ Features

👉 Converts **relative image paths** to **absolute paths** before export (optional)
👉 Handles **both Markdown images (`![alt](path)`) and HTML `<img>` / `<figure>` tags**
👉 Exports book content into multiple formats using **Pandoc**
👉 Converts **absolute paths back to relative paths** after export (optional)
👉 Supports **custom arguments** for flexible execution
👉 **Optional EPUB cover image support via `--cover` parameter**
👉 **Auto-detects language from `metadata.yaml` (or override with `--lang`)**
👉 **Poetry integration**: Run via `poetry run full-export`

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
