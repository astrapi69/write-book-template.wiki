📖 Exporting to EPUB 2 – Compatibility Guide
============================================

This guide explains how to export your book project to **EPUB 2**, especially for platforms that require strict EPUB 2.0
compliance (e.g., certain distributors, print-on-demand platforms, or ebook quality checks like EPUBCheck).

* * *

❓ Why EPUB 2?
-------------

While EPUB 3 is the modern standard, some platforms or devices still require or recommend **EPUB 2.0.1** for
compatibility. Common issues that arise with EPUB 3 include:

* Validation errors from older EPUBCheck tools

* Display bugs on legacy e-readers

* Incompatibility with automated print conversion tools

* * *

✅ Key Requirements for EPUB 2
-----------------------------

Make sure your EPUB file meets the following conditions:

* **EPUB version is explicitly set to 2.0** in `content.opf`

* Use of XHTML 1.1 or EPUB 2-compatible HTML

* Avoid EPUB 3 features like `<nav>`, MathML, or media overlays

* Provide a valid NCX file (`toc.ncx`) and reference it in the `content.opf`

* * *

⚙️ How to Export as EPUB 2 (Pandoc)
-----------------------------------

If you're using Pandoc for export, you can force EPUB 2 compliance with:

```bash
pandoc \
  --from=markdown \
  --to=epub2 \
  --output=your-book.epub \
  --metadata-file=config/metadata.yaml \
  manuscript/chapters/*.md
```

Note:

* `--to=epub2` tells Pandoc to output EPUB 2.0 format

* Make sure your metadata file has a valid `language` tag in **RFC 3066** format (e.g., `de-DE` or `en-US`)

* * *

🧪 EPUB Validation
------------------

To test your exported EPUB file, use:

```bash
epubcheck your-book.epub
```

If you get language tag errors, make sure in `content.opf`:

```xml

<dc:language>de-DE</dc:language>
```

Avoid tags like `Deutsch (de-DE)` – this is invalid and will trigger an `OPF-092` error.

* * *

🖼️ Image Compatibility
-----------------------

Some tools or platforms (e.g., epubli) reject images that are:

* Too large

* In unsupported formats (e.g., CMYK JPEGs)

* Have broken paths or links

Make sure your images:

* Are in **RGB**

* Use `.jpg`, `.png`, or `.svg`

* Have correct and accessible paths in the EPUB

* * *

💡 Tips for Sigil Users
-----------------------

If you use **Sigil** to inspect or edit your EPUB:

* Set EPUB version under **Tools > Metadata Editor** → `EPUB Version: 2.0`

* Ensure you have both `content.opf` and `toc.ncx`

* Avoid adding `<nav>` elements

* * *

🧩 Common EPUBCheck Errors
--------------------------

| Error Code | Meaning              | Fix                                          |
|------------|----------------------|----------------------------------------------|
| `RSC-005`  | Invalid metadata     | Check `xml:lang`, use RFC-compliant values   |
| `OPF-092`  | Invalid language tag | Use `de-DE`, not `Deutsch (de-DE)`           |
| `PKG-021`  | Problematic image    | Ensure RGB and correct image type            |
| `RSC-012`  | Broken internal link | Make sure anchors exist or headings have IDs |

* * *

✅ Recommended Practices
-----------------------

* Stick to **Markdown + Pandoc** or **HTML + Sigil** workflows

* Validate before publishing

* Always test on multiple readers if possible (Kindle Previewer, Calibre, Adobe Digital Editions)

* * *
