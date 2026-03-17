⚙️ Book Project Init Shortcuts (`shortcuts_init.py`)
====================================================

This module provides **shortcut commands** for setting up and maintaining your book project structure — like initializing folders or updating metadata files.

All initialization shortcuts are implemented in:

* ✅ `init shortcuts CLI` (dispatcher + logic)
    
* 🧩 Provided by the `manuscripta` library
    

You can run them via **Poetry** or directly via **Python**.

* * *

🚀 How to Use Init Shortcuts
----------------------------

### ✅ Option 1: Via Poetry

```bash
poetry run init-bp
poetry run update-mdv
```

### ✅ Option 2: Via Dispatcher

```bash
poetry run shortcuts-init run_init_book_project
poetry run shortcuts-init run_update_metadata_values
```

> 💡 Tip: Run `poetry run shortcuts-init --help` to list all init commands.

### ✅ Option 3: Direct Python Execution

```bash
poetry run update-mdv
```

* * *

📋 Init Shortcut Overview
-------------------------

| Poetry Shortcut | Dispatcher Name | Description |
| --- | --- | --- |
| `init-bp` | `run_init_book_project` | Initialize a new book project structure |
| `update-mdv` | `run_update_metadata_values` | Update `metadata.yaml` with default values |

> 🧱 These commands use the `init-bp` CLI command and the `update-metadata-values` CLI command.

> ✅ Use these before your first export to prepare your folder structure and metadata files.

* * *

🧭 CLI Dispatcher Help

To list available init shortcuts:

```bash
poetry run shortcuts-init --help
```

Example output:

```
usage: shortcuts_init.py [-h] {run_init_book_project,run_update_metadata_values}

Run book project initialization shortcuts

positional arguments:
  task        Shortcut name to run

optional arguments:
  -h, --help  show this help message and exit
```

* * *

> ✍️ **Note:**  
> Poetry shortcut names use **kebab-case** (e.g. `init-bp`),  
> Dispatcher names use **snake_case** (e.g. `run_init_book_project`).

* * *