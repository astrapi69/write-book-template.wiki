### 🏗️ Initialize Book Project Structure

> ⚠️ **Deprecated:** The shell script `create_project_structure.sh` is now deprecated.  
> ✅ Please use the new **Python-based initializer** instead: `init_book_project.py`

#### ✅ Why switch to the Python script?

The new `init_book_project.py` script offers:

* **Cross-platform compatibility** (Windows, macOS, Linux)
    
* **More readable and maintainable code**
    
* **Poetry integration** for smooth CLI usage
    
* **Auto-creation of metadata files and a JSON template for image generation**
    

* * *

### 🚀 How to Use the New Initializer

Make sure dependencies are installed:

```bash
poetry install
```

Then run:

```bash
poetry run init-book-project
```

This will:

* Create the full book folder structure (manuscript, config, assets, output, etc.)
    
* Generate default content files (README, LICENSE, chapter stubs, metadata files)
    
* Initialize a ready-to-use JSON image prompt configuration in `scripts/data/`
    

* * *

### ⚙️ What’s Created?

**Directories:**

* `manuscript/chapters`
    
* `manuscript/front-matter`
    
* `manuscript/back-matter`
    
* `assets/covers`
    
* `assets/author`
    
* `assets/figures/diagrams`
    
* `assets/figures/infographics`
    
* `config`
    
* `output`
    
* `scripts/data`
    

**Files:**

* Chapter placeholders (`01-chapter.md`, `02-chapter.md`)
    
* Front and back matter files (`toc.md`, `preface.md`, `glossary.md`, etc.)
    
* Config files: `metadata.yaml`, `metadata_values.json`, `styles.css`, `keywords.md`, etc.
    
* Image generation config: `scripts/data/image_project_config.json`
    
* README and LICENSE templates
    

* * *

### 🗂️ Example

After running the initializer, your structure will look like this:

```plaintext
book-project/
├── manuscript/
│   ├── chapters/01-chapter.md
│   ├── front-matter/preface.md
│   └── back-matter/epilogue.md
├── assets/
│   ├── covers/
│   ├── figures/diagrams/
├── config/
│   ├── metadata.yaml
│   └── metadata_values.json
├── output/
├── scripts/
│   └── data/image_project_config.json
├── README.md
├── LICENSE
```

* * *

### 💡 Tip

If you previously used this deprecated script:

```bash
scripts/create_project_structure.sh
```

You should remove it from your workflow and use:

```bash
poetry run init-book-project
```

For more control or automation, the Python version can easily be extended to:

* Generate more chapters
    
* Accept CLI arguments
    
* Apply different project templates (e.g., children’s books, technical manuals)
    

* * *