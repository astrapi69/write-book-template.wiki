<html><head></head><body>
<hr>
<h1>🧩 <code inline="">full_export_comic.py</code> – Combine HTML Chapters &amp; Export to PDF</h1>
<p>This script is part of the <code inline="">manuscripta</code> library and is used to <strong>merge multiple HTML comic chapters into a single, styled HTML file</strong> – and optionally convert it to a PDF using Pandoc.</p>
<p>It was developed for the project <strong>“Die Nasenbohrer-Chroniken”</strong> but can be reused for any HTML-based comic chapter structure.</p>
<hr>
<h2>📁 Project Structure (Example)</h2>
<pre><code>project-root/
# All CLI commands provided by manuscripta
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
<pre><code class="language-toml">the manuscripta library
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

 Argument      | Description                                     | Default                            
---------------|-------------------------------------------------|------------------------------------
 --chapter-dir | Folder with individual .html chapter files      | ./manuscript/chapters              
 --output-html | Path to the final combined HTML file            | ./output/nasenbohrer-komplett.html 
 --output-pdf  | Path to the optional PDF output file            | ./output/nasenbohrer-komplett.pdf  
 --stylesheet  | Path to the CSS file used for HTML styling      | config/comic.css                   
 --title       | HTML page title                                 | "Die Nasenbohrer-Chroniken"        
 --lang        | HTML lang attribute                             | de                                 
 --pdf         | Add this flag to also generate a PDF via Pandoc | (optional)                         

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

This script is part of the `manuscripta` library and is used to **merge multiple HTML comic chapters into a single,
styled HTML file** – and optionally convert it to a PDF using Pandoc.

It was developed for the project **“Die Nasenbohrer-Chroniken”** but can be reused for any HTML-based comic chapter
structure.

---

## 📁 Project Structure (Example)

```
project-root/
# All CLI commands provided by manuscripta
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
the manuscripta library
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

| Argument        | Description                                                            | Default                              |
|-----------------|------------------------------------------------------------------------|--------------------------------------|
| `--chapter-dir` | Folder with individual `.html` chapter files                           | `./manuscript/chapters`              |
| `--output-html` | Path to the final combined HTML file                                   | `./output/nasenbohrer-komplett.html` |
| `--output-pdf`  | Path to the optional PDF output file                                   | `./output/nasenbohrer-komplett.pdf`  |
| `--stylesheet`  | Path to the CSS file used for HTML styling                             | `config/comic.css`                   |
| `--title`       | HTML page title                                                        | `"Die Nasenbohrer-Chroniken"`        |
| `--lang`        | HTML `lang` attribute                                                  | `de`                                 |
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

🧪 Test Coverage Map (Use Cases → Tests)
========================================

**Last updated:** 2025‑08‑13

This page documents what our tests cover, how to run them, and how to keep coverage high as the project evolves.

At a glance
-----------

* Test runner: **pytest**

* Coverage: **pytest‑cov**

* Primary target: the `manuscripta` comic export module

* CI quality gates (recommended):

    * **Lines** ≥ 90%

    * **Branches** ≥ 80%

    * **No** uncovered critical paths (error handling, sorting, extraction)

* * *

1) Use‑case coverage matrix

---------------------------

### 1.1 `combine_html_chapters()`

| Use case                                                   | Test file                                 | Test(s)                                    |
|------------------------------------------------------------|-------------------------------------------|--------------------------------------------|
| Numeric sorting by prefix (then filename)                  | `tests/test_full_export_comic_combine.py` | `test_sorting_by_numeric_prefix_then_name` |
| Extract only `<body>` content from chapters                | `tests/test_full_export_comic_combine.py` | `test_combines_html_extracts_bodies`       |
| Fallback: include whole file if no `<body>`                | `tests/test_full_export_comic_combine.py` | `test_includes_whole_file_when_no_body`    |
| Error: missing chapter directory                           | `tests/test_full_export_comic_combine.py` | `test_raises_when_no_html_or_missing_dir`  |
| Error: directory exists but no `.html` files               | `tests/test_full_export_comic_combine.py` | `test_raises_when_no_html_or_missing_dir`  |
| Writes HTML shell (doctype, lang, meta, stylesheet, title) | `tests/test_full_export_comic_combine.py` | `test_combines_html_extracts_bodies`       |
| Appends chapter markers for debug                          | `tests/test_full_export_comic_combine.py` | `test_combines_html_extracts_bodies`       |

### 1.2 `export_pdf_from_html()`

| Use case                                             | Test file                                       | Test(s)                                  |
|------------------------------------------------------|-------------------------------------------------|------------------------------------------|
| Pandoc invocation success path (mocked)              | `tests/test_full_export_comic_pdf.py`           | `test_export_pdf_success_invokes_pandoc` |
| Failure path returns `False` on `CalledProcessError` | `tests/test_full_export_comic_pdf.py`           | `test_export_pdf_failure_returns_false`  |
| Custom engine/fonts/extra args passthrough           | _(implicit via args inspected in success test)_ | `test_export_pdf_success_invokes_pandoc` |

### 1.3 CLI (`main()`)

| Use case                                       | Test file                               | Test(s)                           |
|------------------------------------------------|-----------------------------------------|-----------------------------------|
| HTML‑only run completes and writes output      | `tests/test_full_export_comic_cli.py`   | `test_cli_main_success_html_only` |
| Exit codes: 1 on combine error, 2 on PDF error | _(add when CLI error paths are needed)_ | —                                 |

> Tip: If you add a CLI flag later (e.g., `--extra-pandoc "-V geometry=margin=2cm"`), add a focused test to confirm argv
> parsing and propagation to `export_pdf_from_html()`.

* * *

2) How to run tests & coverage

------------------------------

### With Poetry

```bash
# Run all tests quietly
poetry run pytest -q

# Run with coverage (all scripts)
poetry run pytest --cov=manuscripta --cov-report=term-missing

# Focus on full_export_comic only
poetry run pytest --cov=manuscripta --cov-report=term-missing -q
```

### HTML coverage report (nice for local review)

```bash
poetry run pytest --cov=manuscripta --cov-report=html
# Open: htmlcov/index.html
```

* * *

3) Quality gates (recommended)

------------------------------

Add to CI (e.g., GitHub Actions):

```bash
poetry run pytest \
  --cov=manuscripta \
  --cov-report=term-missing \
  --cov-fail-under=90
```

* **Lines ≥ 90%** overall.

* Keep **branch coverage ≥ 80%** (add `--cov-branch` if you want to enforce it).

* Ensure error paths and edge cases are covered (see checklist below).

* * *

4) Common pitfalls & how we test them

-------------------------------------

* **External tools (Pandoc):** We **mock** `subprocess.run` to avoid slow/flaky PDF exports.

* **HTML variability:** `_extract_body()` tolerates attributes/whitespace. Tests include:

    * Proper `<body>` extraction

    * **Fallback** to entire file if no `<body>` is found

* **Sorting stability:** Numeric prefix first, then filename. Covered by `test_sorting_by_numeric_prefix_then_name`.

* * *

5) Adding new tests (checklist)

-------------------------------

* Identify the **user-visible behavior** (new flag, new error, new output).

* Unit‑test the **pure function** if possible (no I/O).

* If I/O or external tool is involved, **mock** it (`unittest.mock.patch`).

* Include **at least one** negative/error path test.

* Update this page’s **Use‑case coverage matrix**.

* Keep coverage thresholds **green** in CI.

* * *

6) FAQ

------

**Q: Do I need Pandoc installed to run tests?**  
A: No. PDF tests **mock** Pandoc calls.

**Q: Where do I import from in tests?**  
A: Use `import scripts.full_export_comic as fec`.

**Q: How do I test CLI without touching real argv?**  
A: Call `fec.main([...])` with an explicit list (see `test_cli_main_success_html_only`).

* * *

7) Badge (optional)

-------------------

If you push coverage to a service (Codecov/Coveralls), add a badge here. Example (Codecov):

```markdown
[![codecov](https://codecov.io/gh/USER/REPO/branch/main/graph/badge.svg)](https://codecov.io/gh/USER/REPO)
```

* * *

8) Related pages

----------------

* **Build & Export** (how to run HTML/PDF exports)

* **Contribution Guide** (coding style, commit messages, PR checklist)

* **Troubleshooting** (Pandoc, LaTeX, fonts)

* * *
