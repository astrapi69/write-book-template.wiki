# 🎧 Generate Audiobook from Markdown

Turn your book chapters into a high-quality audiobook with a single command. This tool allows you to convert `.md` chapter files into `.mp3` audio using modular Text-to-Speech (TTS) engines.

---

## 🔍 Overview

This script processes your existing markdown chapters and turns them into spoken-word audio. It supports multiple engines and languages, cleans up Markdown formatting for natural narration, and outputs clean MP3 files per chapter.

---

## 🚀 Features

* ✅ Converts Markdown chapters to `.mp3`
* ✅ Cleans Markdown (removes images, formatting, code, links, `<figure>` tags)
* ✅ Supports multiple TTS engines: `elevenlabs`, `google`, `pyttsx3`
* ✅ CLI-ready via Poetry (`generate-audiobook`)
* ✅ Language, voice, and speech rate configurable
* ✅ Optional `voice-settings.json` for reusable configuration
* ✅ Output per chapter, ready for Spotify, Google, Findaway

---

## 📁 Project Structure

```text
scripts/
├── generate_audiobook.py        # Main CLI entry point
├── tts/
│   ├── base.py                  # Abstract TTSAdapter
│   ├── pyttsx3_adapter.py       # Offline adapter (robotic)
│   ├── gtts_adapter.py          # Google TTS adapter
│   └── elevenlabs_adapter.py    # ElevenLabs neural voice adapter
```

---

## 🧼 Markdown Cleanup

The system automatically cleans your `.md` files before conversion:

* Removes images: `![alt](url)`
* Strips links: `[text](url)` → `text`
* Strips bold/italic formatting: `**text**`, `*text*`, etc.
* Removes code blocks and inline code
* Removes tables and HTML tags
* Removes entire `<figure>` blocks (including `<img>` and `<figcaption>`, multiline)
* Collapses multiple empty lines

---

## 📦 Voice Settings Configuration (Optional)

Instead of repeating CLI options, you can provide a reusable `voice-settings.json`:

```json
{
  "language": "en",
  "voice": "Rachel",
  "rate": 190
}
```

Use it like this:

```bash
poetry run generate-audiobook \
  --input manuscript/en \
  --output audiobook/output/en \
  --engine elevenlabs \
  --settings config/voice-settings.json
```

You can still override any field via CLI:

```bash
--voice "Bella" --rate 170 --lang de
```

---

## 🖥️ Usage

### 🔊 With ElevenLabs (recommended)

```bash
poetry run generate-audiobook \
  --input manuscript/en \
  --output audiobook/output/en \
  --engine elevenlabs \
  --voice Rachel \
  --lang en
```

### 🔈 With Google TTS (free)

```bash
poetry run generate-audiobook \
  --input manuscript/de \
  --output audiobook/output/de \
  --engine google \
  --lang de
```

### 💻 With pyttsx3 (offline)

```bash
poetry run generate-audiobook \
  --input manuscript/en \
  --output audiobook/output/en \
  --engine pyttsx3 \
  --voice "english" \
  --rate 180
```

---

## ⚙️ Command-Line Options

| Option       | Description                                                 |
| ------------ | ----------------------------------------------------------- |
| `--input`    | Input folder with Markdown chapter files                    |
| `--output`   | Output folder for `.mp3` files                              |
| `--engine`   | TTS engine: `elevenlabs`, `google`, `pyttsx3`               |
| `--lang`     | Language code (e.g. `en`, `de`, `es`)                       |
| `--voice`    | Voice name or ID (depends on engine)                        |
| `--rate`     | Speech rate (pyttsx3 only)                                  |
| `--settings` | Path to a `voice-settings.json` file with reusable settings |

---

## 🧪 Unit Testing (Planned)

We recommend adding unit tests for:

* Markdown cleanup logic (especially `<figure>` blocks)
* File input/output behavior
* Adapter selection and basic TTS execution (mocked)
* CLI argument parsing and error handling

> A `tests/` directory will be added with pytest-based tests for maintainability.

---

## 📦 TTS Engine Comparison

| Engine     | Quality            | Online | Best Use                   |
| ---------- | ------------------ | ------ | -------------------------- |
| elevenlabs | 🌟 Studio-quality  | ✅      | Professional audiobooks    |
| google     | ✅ Natural, free    | ✅      | Drafts, low-cost voiceover |
| pyttsx3    | ❌ Robotic, offline | ❌      | Testing, offline fallback  |

---

## 🛠 Tips for Publishing

* Export one `.mp3` per chapter
* Use consistent filenames like `01 - Chapter One.mp3`
* Normalize volume with tools like `ffmpeg` or [[Auphonic](https://auphonic.com/)](https://auphonic.com)
* Add intro/outro manually if needed (especially for Findaway or Spotify)
* Use `.zip` bundles where required

---

## 🆘 Troubleshooting

| Problem                | Solution                                          |
| ---------------------- | ------------------------------------------------- |
| Robotic voice          | Use `google` or `elevenlabs` instead of `pyttsx3` |
| ElevenLabs not working | Set `ELEVENLABS_API_KEY` in your environment      |
| Markdown sounds weird  | Check for leftover syntax or unsupported tags     |
| Figures still spoken   | Ensure figure cleanup regex is active             |

---

## 📎 Related Topics

* [Automatically Export Book](https://github.com/astrapi69/write-book-template/wiki/Automatically-Export-Book)
* [Generate Images](https://github.com/astrapi69/write-book-template/wiki/Generate-Images)
* [Translation CLI Shortcuts](https://github.com/astrapi69/write-book-template/wiki/Translation-CLI-Commands-Shortcuts)

---

Ready to bring your book to life? Use `generate-audiobook` to narrate your story with just one command.
