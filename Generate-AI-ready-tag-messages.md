🏷️ make_tag_message.py — Generate AI‑ready tag messages from git history (and optionally create/push the tag)
==============================================================================================================

This tool helps you:

1. Export a curated git history,
    
2. Generate an **AI prompt** that turns that history into a polished **tag/release message**, and
    
3. (Optionally) create and push the annotated git tag.
    

It works **non‑interactively** (for CI) and **interactively** (guided questions).  
Poetry‑friendly and optionally uses `questionary` for nicer prompts.

* * *

✅ Prerequisites
---------------

* Git repository with the history you want to tag.
    
* Python 3.10+ (managed by Poetry).
    
* Optional (for nicer prompts): `questionary`.
    

Install optional dependency:

```bash
poetry add questionary
```

Run the script with Poetry:

```bash
poetry run python scripts/make_tag_message.py --help
```

* * *

🚀 Quick Start
--------------

**Interactive flow (recommended the first time):**

```bash
poetry run python scripts/make_tag_message.py --interactive
```

You’ll be asked for:

* Branch (default `develop-de`)
    
* Tag name (e.g. `v1.6.2-de`)
    
* Optional rev range (`<since>..<until>`)
    
* Optional `--since` date
    
* Whether to include patches (`-p`)
    
* Whether to **create** the tag now and **push** it
    

This creates:

* `dist/releases/<branch>-history*.txt`
    
* `dist/releases/PROMPT_<tag>.md` (AI prompt containing the history)
    

> Paste the prompt into your AI of choice, get the final **tag message**, save it as  
> `dist/releases/TAGMSG_<tag>.txt`, then re‑run with `--create-tag` (and optionally `--push`).

**Example (non‑interactive):**

```bash
poetry run python scripts/make_tag_message.py \
  --branch develop-de \
  --tag v1.6.2-de \
  --range v1.6.1-de..develop-de
```

Create and push the tag once you’ve saved the AI message:

```bash
poetry run python scripts/make_tag_message.py \
  --branch develop-de \
  --tag v1.6.2-de \
  --create-tag \
  --push \
  --message-file dist/releases/TAGMSG_v1.6.2-de.txt
```

* * *

📄 What the Script Produces
---------------------------

* **History file**  
    `dist/releases/<branch>-history.txt`  
    or (with range)  
    `dist/releases/<branch>-history_<since>__<until>.txt`
    
* **AI prompt**  
    `dist/releases/PROMPT_<tag>.md` (includes the history; ready to paste into an LLM)
    
* **(Optional) Tag message (you create this)**  
    `dist/releases/TAGMSG_<tag>.txt` (save your AI’s output here)
    

* * *

🧭 Step‑by‑Step Workflow
------------------------

1. **Generate prompt + history**
    
    ```bash
    poetry run python scripts/make_tag_message.py --interactive
    ```
    
    or provide arguments non‑interactively.
    
2. **Create the tag message**
    
    * Open `dist/releases/PROMPT_<tag>.md`
        
    * Paste into your AI and get the finalized **tag message**
        
    * Save it as `dist/releases/TAGMSG_<tag>.txt`
        
3. **Create (and push) the annotated tag**
    
    ```bash
    poetry run python scripts/make_tag_message.py \
      --branch <branch> \
      --tag <tag> \
      --create-tag \
      --push \
      --message-file dist/releases/TAGMSG_<tag>.txt
    ```
    
4. **(Optional) Verify**
    
    ```bash
    git show <tag>
    git tag -l
    ```
    

* * *

🔧 All Options
--------------

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `--interactive` | flag | `False` | Ask for missing values and confirmations (uses `questionary` if installed; otherwise `input()` fallback). |
| `--branch` | str | _none_ (interactive default `develop-de`) | Branch to read history from. In non‑interactive mode this is required unless you pass `--interactive`. |
| `--tag` | str | — | **Required** (non‑interactive). The tag name, e.g. `v1.6.2-de`. |
| `--range` / `--rev_range` | str | — | Git rev range, e.g. `v1.6.1-de..develop-de`. If omitted, uses branch tip history. |
| `--pretty` | str | `--pretty=full` | Pretty format for `git log`. See **Filtering** note below. |
| `--patches` | flag | `False` | Include diffs `-p` (bigger output, but precise). |
| `--since` | str | — | Limit commits by date, e.g. `2025-08-01`. |
| `--exclude` | list[str] | `["chore","merge","wip"]` | Case‑insensitive **subject** substrings to exclude (see **Filtering** note). |
| `--output-dir` | str | `dist/releases` | Output directory for history/prompt/tag message files. |
| `--message-file` | str | `dist/releases/TAGMSG_<tag>.txt` | File containing the final tag message (used when `--create-tag`). |
| `--create-tag` | flag | `False` | Create an annotated tag from `--message-file` (or default path). |
| `--push` | flag | `False` | Push the tag to `origin` after creation. |

* * *

🔍 Important Note on Filtering by Subject
-----------------------------------------

The script’s `--exclude` feature filters commits by **subject line**, looking for lines that start with `Subject:` in the `git log` output.  
The default `--pretty=full` **does not** print a `Subject:` header; it prints the subject as the first line of the message body.  
To make filtering effective, use a custom pretty format that includes an explicit `Subject:` line. Example:

```bash
poetry run python scripts/make_tag_message.py \
  --branch develop-de \
  --tag v1.6.2-de \
  --pretty="--pretty=format:commit %H%nAuthor: %an <%ae>%nDate: %ad%nSubject: %s%n%n%b" \
  --exclude chore merge wip
```

You can make this your team default for better filtering.

* * *

🧪 Examples
-----------

**Full branch history, interactive tagging later**

```bash
poetry run python scripts/make_tag_message.py \
  --branch develop-de \
  --tag v1.6.2-de
```

**Only commits since a previous tag**

```bash
poetry run python scripts/make_tag_message.py \
  --branch develop-de \
  --tag v1.6.2-de \
  --range v1.6.1-de..develop-de
```

**Limit by date and include patches**

```bash
poetry run python scripts/make_tag_message.py \
  --branch develop-de \
  --tag v1.6.2-de \
  --since 2025-08-01 \
  --patches
```

**Create and push the tag from a prepared message**

```bash
poetry run python scripts/make_tag_message.py \
  --branch develop-de \
  --tag v1.6.2-de \
  --create-tag \
  --push \
  --message-file dist/releases/TAGMSG_v1.6.2-de.txt
```

* * *

🛡️ Safety & Recovery
---------------------

* **No repo changes** unless you pass `--create-tag` (and optionally `--push`).
    
* In `--interactive` mode you’ll be asked to confirm side‑effects.
    
* Created the wrong tag?
    
    ```bash
    git tag -d <tag>
    git push --delete origin <tag>   # if you already pushed
    ```
    

* * *

🤖 How the AI Prompt is Structured
----------------------------------

The generated prompt (`PROMPT_<tag>.md`) instructs an AI to:

* Produce a user‑facing **tag message** for the German edition,
    
* Group changes into four sections:
    
    * **Content & Style**
        
    * **Imagery & Accessibility**
        
    * **Structure & Typography**
        
    * **Metadata & Build**
        
* Keep it concise, concrete, and avoid internal IDs.
    

You can edit the prompt template in the script if you want a different structure, language, or tone.

* * *

🧰 CI Usage
-----------

* Run **without** `--interactive` and with all arguments explicit.
    
* Commit the resulting `PROMPT_<tag>.md` / history files if desired.
    
* Only the `--create-tag` step mutates the repo; you can keep that manual.
    

Example CI command:

```bash
poetry run python scripts/make_tag_message.py \
  --branch develop-de \
  --tag $TAG_NAME \
  --range $PREV_TAG..develop-de \
  --pretty="--pretty=format:commit %H%nAuthor: %an <%ae>%nDate: %ad%nSubject: %s%n%n%b"
```

* * *

❗ Troubleshooting
-----------------

**`Command failed: git log ...`**

* Ensure you run inside a git repo and the branch/range exists.
    
* Check your `--pretty` string (quotes!) and try the example format above.
    

**`--create-tag specified, but message file not found`**

* Save your AI output to `dist/releases/TAGMSG_<tag>.txt` or pass `--message-file PATH`.
    

**Filtering doesn’t remove “chore/merge/wip”**

* Use a `--pretty` that prints `Subject: %s` as shown above.
    

**Interactive prompts don’t render nicely**

* Install `questionary` (`poetry add questionary`) or rely on plain `input()` prompts.
    

* * *

🧩 Tips
-------

* Keep your AI output **short and structured**; the template encourages consistent sections.
    
* If your repo has multiple languages/editions, encode that in the tag name (e.g. `-de`, `-en`).
    
* Consider a `Makefile` or Poetry script alias for your preferred command line.
    

* * *
