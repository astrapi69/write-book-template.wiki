📦 Export Illustrated HTML Books to PDF (KDP-Ready) Using Puppeteer
===================================================================

This guide shows you how to convert your illustrated HTML book into **KDP-compliant PDFs**
using [Puppeteer](https://pptr.dev/), a Node.js library for headless Chrome automation.

You can export two versions:

- **📘 Ebook PDF** — for digital distribution
- **📕 Printable PDF** — for Amazon KDP print (full-bleed format)

---

✅ Step 1: Project Setup
------------------------

Initialize a new Node.js project and install dependencies:

```bash
mkdir book-export
cd book-export
npm init -y
npm install puppeteer
```

This project uses [Puppeteer](https://pptr.dev/) to render local HTML files and export them as PDF.

---

✅ Step 2: Create Export Scripts
-------------------------------

Create two files inside your project folder:

### 📘 `export-ebook-pdf.js`

Exports an **8.625" x 8.625"** ebook-style PDF with no margins:

```js
const puppeteer = require('puppeteer');
const path = require('path');

(async () => {
    const filePath = path.resolve(__dirname, '../manuscript/chapters/ebook.html');
    const browser = await puppeteer.launch();
    const page = await browser.newPage();

    await page.goto('file://' + filePath, {waitUntil: 'networkidle0'});

    await page.pdf({
        path: '../output/lachende_hellenische_pferd_kinder_ebook.pdf', // You can change this filename to your book name
        width: '8.625in',
        height: '8.625in',
        margin: {
            top: '0in',
            bottom: '0in',
            left: '0in',
            right: '0in'
        },
        printBackground: true
    });

    await browser.close();
})();
```

> 💡 **Note**: You can freely change the filename and output path in the `path:` property. For example, rename it to
`output/my_ebook.pdf` or use dynamic filenames based on book title, language, or timestamp.

### 📕 `export-printable-book-pdf.js`

Exports a **full-bleed 8.875" x 8.875"** PDF with KDP-specific dimensions:

```js
const puppeteer = require('puppeteer');
const path = require('path');

(async () => {
    const filePath = path.resolve(__dirname, '../manuscript/chapters/printable-book.html');
    const browser = await puppeteer.launch();
    const page = await browser.newPage();

    // KDP full-bleed square size: 8.875in @ 300 DPI ≈ 2662px
    await page.setViewport({
        width: 2662,
        height: 2662,
        deviceScaleFactor: 1
    });

    await page.goto('file://' + filePath, {waitUntil: 'networkidle0'});

    await page.pdf({
        path: '../output/lachende_hellenische_pferd_kinder_taschenbuch.pdf', // You can change this input file if needed
        width: '8.875in',
        height: '8.875in',
        margin: {
            top: '0in',
            bottom: '0in',
            left: '0in',
            right: '0in'
        },
        printBackground: true,
        scale: 1
    });

    await browser.close();
})();
```

> 📁 **Custom Output Filenames**  
> You are free to change the output file names to match your project.  
> For example:

```js
path: `../output/${Date.now()}-ebook.pdf`
```

This flexibility is ideal if you're exporting different editions, languages, or test versions.

---

✅ Step 3: Add Scripts to `package.json`
---------------------------------------

Your `package.json` should look like this:

```json
{
  "name": "pdf-export",
  "version": "1.0.0",
  "description": "Export illustrated HTML books to PDF (KDP-compliant) using Puppeteer",
  "scripts": {
    "export-ebook": "node export-ebook-pdf.js",
    "export-printable-book": "node export-printable-book-pdf.js"
  },
  "keywords": [
    "puppeteer",
    "pdf",
    "html",
    "ebook",
    "printable",
    "export",
    "kdp"
  ],
  "author": "Asterios Raptis",
  "license": "ISC",
  "type": "commonjs",
  "dependencies": {
    "puppeteer": "^24.9.0"
  }
}
```

---

✅ Step 4: Run the Exports
--------------------------

From the project root, run the following commands:

### 👉 Export the **Ebook PDF**

```bash
npm run export-ebook
```

📦 Output:

```
output/lachende_hellenische_pferd_kinder_ebook.pdf
```

### 👉 Export the **Printable Book PDF**

```bash
npm run export-printable-book
```

📦 Output:

```
output/lachende_hellenische_pferd_kinder_taschenbuch.pdf
```

---

💡 Minimal HTML Page Example
----------------------------

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Book</title>
    <style>
        .page {
            page-break-after: always;
            width: 100%;
            height: 100%;
            position: relative;
        }

        .image {
            width: 100%;
            display: block;
        }

        .text {
            position: absolute;
            bottom: 10%;
            left: 10%;
            font-size: 24px;
            font-family: sans-serif;
        }
    </style>
</head>
<body>
<div class="page">
    <img src="images/01.jpg" class="image"/>
    <div class="text">
        Grandpa Yannis stepped into the morning sun.<br/>
        Filimon the horse neighed a sleepy hello.
    </div>
</div>
</body>
</html>
```

---

📁 Recommended Folder Structure
-------------------------------

```
book-export/
├── export-ebook-pdf.js
├── export-printable-book-pdf.js
├── package.json
├── manuscript/
│   └── chapters/
│       ├── ebook.html
│       └── printable-book.html
├── output/
│   ├── lachende_hellenische_pferd_kinder_ebook.pdf
│   └── lachende_hellenische_pferd_kinder_taschenbuch.pdf
```

---

🛠 Troubleshooting
------------------

| Problem                     | Solution                                                                          |
|-----------------------------|-----------------------------------------------------------------------------------|
| ❌ Puppeteer fails to launch | Ensure `chromium` was installed with Puppeteer or use `PUPPETEER_EXECUTABLE_PATH` |
| ❌ Images missing in PDF     | Check image paths and ensure `printBackground: true` is set                       |
| ❌ Text appears cut off      | Use `.page` class and `page-break-after: always` in CSS                           |
| ❌ Output PDF is empty       | Confirm HTML loads properly in a browser (e.g., Chrome)                           |

---

### ❌ Error: Cannot find module 'puppeteer'

If you see an error like this:
```markdown
Error: Cannot find module 'puppeteer'  
Require stack:
* /your/path/export-printable-book-pdf.js
...
```
    
✅ **Solution**: Run the following command in the same folder where your export scripts are located:

```bash
npm install puppeteer
```

💡 If you're using a monorepo or shared root folder, make sure your script is executed from the same level where `puppeteer` is installed.



> Tip: You can also check if it's installed by running:
> 
> ```bash
> npm ls puppeteer
> ```

### ❌ Error: ENOENT: no such file or directory, open '../output/…'

If you see this error:

```

Error: ENOENT: no such file or directory, open '../output/lachende_hellenische_pferd_kinder_taschenbuch.pdf'

```

✅ **Cause**: The output directory does not exist. Puppeteer cannot create it automatically.

✅ **Fix**:

Create the directory manually:

```bash
mkdir -p ../output
```

Or add this to the top of your script:

```js
const fs = require('fs');
const path = require('path');
fs.mkdirSync(path.resolve(__dirname, '../output'), { recursive: true });
```

> 💡 Tip: Always ensure your output directory exists before writing a PDF file.

* * *

✅ Tips for KDP Publishing
-------------------------

* ✅ Always test PDFs in the [KDP Previewer](https://kdp.amazon.com/en_US/help/topic/G202145400)
* ✅ Use **8.875in x 8.875in** for full-bleed square books
* ✅ Keep text away from edges; no margin = high risk of cutoff
* ✅ Embed fonts by using system fonts or include them via CSS

---

🙌 Found this helpful? Improve it or share your own setup!

📚 Happy publishing with Puppeteer! 🐴✨
