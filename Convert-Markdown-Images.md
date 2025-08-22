# 📄 _Convert Markdown Images to `<figure>` Blocks_

### Overview

The `convert_images` tool transforms all Markdown image references (`![alt](src "title")`) into semantic HTML `<figure>` blocks with captions.  
It works both on **single files** and **entire directories** (recursive, e.g. `manuscript/`).

### Why?

* Provides semantic HTML (`<figure>` + `<figcaption>`) for better accessibility.
    
* Captions are automatically taken from the image title (if present), otherwise from the alt text.
    
* Keeps code snippets safe: ignores images inside fenced code blocks (```/~~~) and inline code (`` ` ``).
    
* Reference-style images (`![alt][id]` + `[id]: url "title"`) are fully supported.
    
* Designed for book projects where images need consistent and accessible formatting.
    

* * *

### Usage

With Poetry installed and the script registered in `pyproject.toml`:

#### Convert a single file

```bash
poetry run convert-images manuscript/chapter01.md
```

#### Convert an entire folder (recursive)

```bash
poetry run convert-images manuscript
```

#### Dry-run (only count changes, do not write)

```bash
poetry run convert-images manuscript --dry-run
```

#### Add a CSS class to `<figure>`

```bash
poetry run convert-images manuscript --figure-class "book-figure"
```

#### Enable backups (optional)

By default, **no backups** are created (we rely on Git for version control).  
If you still want `.bak` files before overwriting:

```bash
poetry run convert-images manuscript --backup
```

* * *

### Examples

**Markdown input**

```markdown
![A cute cat](images/cat.png "Fluffy cat")
```

**Converted HTML**

```html
<figure>
  <img src="images/cat.png" alt="A cute cat" />
  <figcaption>
    <em>Fluffy cat</em>
  </figcaption>
</figure>
```

* * *

### Testing

Unit tests ensure:

* Inline & reference-style images are converted.
    
* Captions prefer the title, fallback to alt text.
    
* Angle-bracket URLs (`<file with spaces.png>`) are handled.
    
* Images in code blocks or inline code are ignored.
    
* Directory recursion works across nested folders.
    
* Backup handling (`--backup`) works correctly.
    

Run all tests with Poetry:

```bash
poetry run pytest -q
```
