<html><head></head><body>
<hr>
<h1>🧩 <code inline="">full_export_comic.py</code> – Combine HTML Chapters &amp; Export to PDF</h1>
<p>This script is part of the <code inline="">scripts/</code> directory and is used to <strong>merge multiple HTML comic chapters into a single, styled HTML file</strong> – and optionally convert it to a PDF using Pandoc.</p>
<p>It was developed for the project <strong>“Die Nasenbohrer-Chroniken”</strong> but can be reused for any HTML-based comic chapter structure.</p>
<hr>
<h2>📁 Project Structure (Example)</h2>
<pre><code>project-root/
├── scripts/
│   └── full_export_comic.py       ← This script
├── manuscript/
│   └── chapters/
│       ├── 01-intro.html
│       ├── 02-adventure.html
│       └── ...
├── output/
│   ├── nasenbohrer-komplett.html  ← Output HTML
│   └── nasenbohrer-komplett.pdf   ← Optional PDF
├── config/
│   └── comic.css                  ← Stylesheet for HTML export
</code></pre>
<hr>
<h2>⚙️ Functionality</h2>
<h3>🔹 What the script does</h3>
<ul>
<li>
<p>Collects and concatenates all <code inline="">.html</code> chapter files in the specified directory.</p>
</li>
<li>
<p>Extracts only the content inside <code inline="">&lt;body&gt;...&lt;/body&gt;</code>, ignoring the rest.</p>
</li>
<li>
<p>Wraps the combined content with a clean HTML frame including <code inline="">&lt;head&gt;</code>, <code inline="">title</code>, and a stylesheet.</p>
</li>
<li>
<p>Optionally converts the resulting HTML to a styled PDF using <code inline="">pandoc</code>.</p>
</li>
</ul>
<hr>
<h2>🖥️ CLI Usage</h2>
<p>Once registered in <code inline="">pyproject.toml</code>:</p>
<pre><code class="language-toml">[tool.poetry.scripts]
export-comic = "scripts.full_export_comic:main"
</code></pre>
<p>You can run:</p>
<h3>➤ Basic HTML export</h3>
<pre><code class="language-bash">poetry run export-comic
</code></pre>
<p>Creates:</p>
<ul>
<li>
<p><code inline="">./output/nasenbohrer-komplett.html</code></p>
</li>
</ul>
<hr>
<h3>➤ HTML + PDF export</h3>
<pre><code class="language-bash">poetry run export-comic --pdf
</code></pre>
<p>Creates:</p>
<ul>
<li>
<p><code inline="">./output/nasenbohrer-komplett.html</code></p>
</li>
<li>
<p><code inline="">./output/nasenbohrer-komplett.pdf</code></p>
</li>
</ul>
<hr>
<h3>➤ With custom options</h3>
<pre><code class="language-bash">poetry run export-comic \
  --chapter-dir ./my/chapters \
  --output-html ./build/comic.html \
  --output-pdf ./build/comic.pdf \
  --stylesheet ./config/comic.css \
  --title "My Awesome Comic" \
  --lang en \
  --pdf
</code></pre>
<hr>
<h2>📦 CLI Options</h2>

Argument | Description | Default
-- | -- | --
--chapter-dir | Folder with individual .html chapter files | ./manuscript/chapters
--output-html | Path to the final combined HTML file | ./output/nasenbohrer-komplett.html
--output-pdf | Path to the optional PDF output file | ./output/nasenbohrer-komplett.pdf
--stylesheet | Path to the CSS file used for HTML styling | config/comic.css
--title | HTML page title | "Die Nasenbohrer-Chroniken"
--lang | HTML lang attribute | de
--pdf | Add this flag to also generate a PDF via Pandoc | (optional)


<hr>
<h2>📄 PDF Export Requirements</h2>
<p>Make sure the following tools are installed:</p>
<ul>
<li>
<p><a href="https://pandoc.org/">Pandoc</a></p>
</li>
<li>
<p>A LaTeX engine such as <code inline="">lualatex</code> (recommended)</p>
</li>
</ul>
<p>Example install (Ubuntu/Debian):</p>
<pre><code class="language-bash">sudo apt install pandoc texlive-luatex
</code></pre>
<hr>
<p>Would you like me to also generate a <code inline="">.md</code> version for your wiki directly?</p></body></html>Natürlich! Hier ist die englische Dokumentation für dein `full_export_comic.py`-Script – ideal für dein Wiki oder README:

---

# 🧩 `full_export_comic.py` – Combine HTML Chapters & Export to PDF

This script is part of the `scripts/` directory and is used to **merge multiple HTML comic chapters into a single, styled HTML file** – and optionally convert it to a PDF using Pandoc.

It was developed for the project **“Die Nasenbohrer-Chroniken”** but can be reused for any HTML-based comic chapter structure.

---

## 📁 Project Structure (Example)

```
project-root/
├── scripts/
│   └── full_export_comic.py       ← This script
├── manuscript/
│   └── chapters/
│       ├── 01-intro.html
│       ├── 02-adventure.html
│       └── ...
├── output/
│   ├── nasenbohrer-komplett.html  ← Output HTML
│   └── nasenbohrer-komplett.pdf   ← Optional PDF
├── config/
│   └── comic.css                  ← Stylesheet for HTML export
```

---

## ⚙️ Functionality

### 🔹 What the script does

* Collects and concatenates all `.html` chapter files in the specified directory.
* Extracts only the content inside `<body>...</body>`, ignoring the rest.
* Wraps the combined content with a clean HTML frame including `<head>`, `title`, and a stylesheet.
* Optionally converts the resulting HTML to a styled PDF using `pandoc`.

---

## 🖥️ CLI Usage

Once registered in `pyproject.toml`:

```toml
[tool.poetry.scripts]
export-comic = "scripts.full_export_comic:main"
```

You can run:

### ➤ Basic HTML export

```bash
poetry run export-comic
```

Creates:

* `./output/nasenbohrer-komplett.html`

---

### ➤ HTML + PDF export

```bash
poetry run export-comic --pdf
```

Creates:

* `./output/nasenbohrer-komplett.html`
* `./output/nasenbohrer-komplett.pdf`

---

### ➤ With custom options

```bash
poetry run export-comic \
  --chapter-dir ./my/chapters \
  --output-html ./build/comic.html \
  --output-pdf ./build/comic.pdf \
  --stylesheet ./config/comic.css \
  --title "My Awesome Comic" \
  --lang en \
  --pdf
```

---

## 📦 CLI Options

| Argument        | Description                                     | Default                              |
| --------------- | ----------------------------------------------- | ------------------------------------ |
| `--chapter-dir` | Folder with individual `.html` chapter files    | `./manuscript/chapters`              |
| `--output-html` | Path to the final combined HTML file            | `./output/nasenbohrer-komplett.html` |
| `--output-pdf`  | Path to the optional PDF output file            | `./output/nasenbohrer-komplett.pdf`  |
| `--stylesheet`  | Path to the CSS file used for HTML styling      | `config/comic.css`                   |
| `--title`       | HTML page title                                 | `"Die Nasenbohrer-Chroniken"`        |
| `--lang`        | HTML `lang` attribute                           | `de`                                 |
| `--pdf`         | Add this flag to also generate a PDF via [Pandoc](https://pandoc.org/) | *(optional)*                         |

---

## 📄 PDF Export Requirements

Make sure the following tools are installed:

* [Pandoc](https://pandoc.org/)
* A LaTeX engine such as `lualatex` (recommended)

Example install (Ubuntu/Debian):

```bash
sudo apt install pandoc texlive-luatex
```

---
