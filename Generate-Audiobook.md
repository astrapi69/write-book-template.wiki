# Generate Audiobook from Markdown or EPUB

Turn your book chapters into a high-quality audiobook with a single command. This tool converts `.md` chapter files or
`.epub` books into `.mp3` audio using modular Text-to-Speech (TTS) engines.

## Overview

This script processes your existing manuscript (Markdown chapters or EPUB files) and turns them into spoken-word audio.
It supports multiple engines and languages, cleans up Markdown/HTML formatting for natural narration, respects your
book's section order, and outputs clean MP3 files per chapter.

## Features

- Converts Markdown chapters and EPUB files to `.mp3`
- Cleans Markdown and HTML (removes images, formatting, code, links, `<figure>` tags)
- Supports multiple TTS engines: `edge` (recommended), `google`, `pyttsx3`, `elevenlabs`
- Configurable section order (consistent with `full_export_book.py`)
- CLI-ready via Poetry (`generate-audiobook`)
- Language, voice, and speech rate configurable
- Optional `voice-settings.json` for reusable configuration
- Output per chapter, numbered in book order, ready for publishing

## Project Structure

```text
scripts/
├── generate_audiobook.py        # Main CLI entry point
├── tts/
│   ├── base.py                  # Abstract TTSAdapter
│   ├── edge_tts_adapter.py      # Edge TTS neural voice adapter (recommended)
│   ├── pyttsx3_adapter.py       # Offline adapter (robotic)
│   ├── gtts_adapter.py          # Google TTS adapter
│   └── elevenlabs_adapter.py    # ElevenLabs neural voice adapter
```

## Supported Input Formats

| Format             | Description                                                                       |
|--------------------|-----------------------------------------------------------------------------------|
| Markdown directory | A folder containing `front-matter/`, `chapters/`, `back-matter/` with `.md` files |
| EPUB file          | A single `.epub` file (chapters are extracted automatically in reading order)     |

## Installation

```bash
# Core dependency (lightweight, no heavy ML libs)
poetry add edge-tts

# For EPUB support
poetry add ebooklib beautifulsoup4

# Optional: other TTS engines
poetry add gTTS           # Google TTS
poetry add pyttsx3        # Offline TTS
poetry add elevenlabs     # ElevenLabs API
```

## Quick Start

### Edge TTS with German voice (recommended)

```bash
poetry run generate-audiobook \
  --input manuscript \
  --output output/audiobook/de \
  --settings config/voice-settings.json
```

With a `config/voice-settings.json`:

```json
{
  "language": "de",
  "voice": "de-DE-ConradNeural",
  "section_order": [
    "front-matter/foreword.md",
    "front-matter/preface.md",
    "chapters",
    "back-matter/epilogue.md",
    "back-matter/glossary.md",
    "back-matter/acknowledgments.md",
    "back-matter/about-the-author.md"
  ]
}
```

### From EPUB

```bash
poetry run generate-audiobook \
  --input my-book.epub \
  --output output/audiobook/de \
  --engine edge \
  --lang de
```

### English with specific voice

```bash
poetry run generate-audiobook \
  --input manuscript/en \
  --output output/audiobook/en \
  --engine edge \
  --voice en-US-GuyNeural
```

### With Google TTS (free, online)

```bash
poetry run generate-audiobook \
  --input manuscript/de \
  --output output/audiobook/de \
  --engine google \
  --lang de
```

### With pyttsx3 (offline)

```bash
poetry run generate-audiobook \
  --input manuscript/en \
  --output output/audiobook/en \
  --engine pyttsx3 \
  --voice "english" \
  --rate 180
```

## Command-Line Options

| Option            | Description                                                     |
|-------------------|-----------------------------------------------------------------|
| `--input`         | Input folder with Markdown files OR a single `.epub` file       |
| `--output`        | Output folder for `.mp3` files                                  |
| `--engine`        | TTS engine: `edge` (default), `google`, `pyttsx3`, `elevenlabs` |
| `--lang`          | Language code (e.g. `en`, `de`, `es`, `fr`, `el`)               |
| `--voice`         | Voice name or ID (depends on engine)                            |
| `--rate`          | Speech rate (pyttsx3 only)                                      |
| `--settings`      | Path to a `voice-settings.json` file with reusable settings     |
| `--section-order` | Path to a JSON file defining section order for Markdown input   |

## Voice Settings Configuration

Instead of repeating CLI options, provide a reusable `voice-settings.json`:

```json
{
  "language": "de",
  "voice": "de-DE-ConradNeural",
  "section_order": [
    "front-matter/foreword.md",
    "front-matter/preface.md",
    "chapters",
    "back-matter/epilogue.md",
    "back-matter/glossary.md",
    "back-matter/acknowledgments.md",
    "back-matter/about-the-author.md"
  ]
}
```

You can still override any field via CLI:

```bash
--voice "de-DE-KatjaNeural" --lang de
```

## Section Order

When using Markdown input, the script respects a configurable section order to produce audio files in correct book
sequence. This is consistent with `full_export_book.py`.

The default order is:

```python
DEFAULT_SECTION_ORDER = [
    "front-matter/toc.md",
    "front-matter/foreword.md",
    "front-matter/preface.md",
    "chapters",
    "back-matter/epilogue.md",
    "back-matter/glossary.md",
    "back-matter/acknowledgments.md",
    "back-matter/about-the-author.md",
    "back-matter/bibliography.md",
    "back-matter/imprint.md",
]
```

Each entry is either a relative path to a specific `.md` file or a directory name (e.g. `chapters`) whose files are
included sorted. Files or directories that don't exist in the project are silently skipped.

Output files are numbered for correct playback order:

```
01_foreword.mp3
02_preface.mp3
03_chapter-01.mp3
04_chapter-02.mp3
...
08_about-the-author.mp3
```

For EPUB input, the reading order comes directly from the EPUB spine, so no section order configuration is needed.

## Available Edge TTS Voices

List all available voices:

```bash
edge-tts --list-voices
```

Filter by language:

```bash
edge-tts --list-voices | grep de-
edge-tts --list-voices | grep en-
edge-tts --list-voices | grep es-
```

### German Voices

| Voice                | Gender | Variant     |
|----------------------|--------|-------------|
| `de-DE-KatjaNeural`  | Female | Germany     |
| `de-DE-ConradNeural` | Male   | Germany     |
| `de-AT-IngridNeural` | Female | Austria     |
| `de-AT-JonasNeural`  | Male   | Austria     |
| `de-CH-LeniNeural`   | Female | Switzerland |
| `de-CH-JanNeural`    | Male   | Switzerland |

### English Voices

| Voice               | Gender | Variant |
|---------------------|--------|---------|
| `en-US-JennyNeural` | Female | US      |
| `en-US-GuyNeural`   | Male   | US      |
| `en-GB-SoniaNeural` | Female | UK      |
| `en-GB-RyanNeural`  | Male   | UK      |

### Other Languages

| Voice                   | Language        |
|-------------------------|-----------------|
| `es-ES-ElviraNeural`    | Spanish         |
| `fr-FR-DeniseNeural`    | French          |
| `el-GR-AthinaNeural`    | Greek           |
| `it-IT-ElsaNeural`      | Italian         |
| `pt-BR-FranciscaNeural` | Portuguese (BR) |

## Markdown Cleanup

The system automatically cleans your `.md` and HTML files before conversion:

- Removes images: `![alt](url)`
- Strips links: `[text](url)` becomes `text`
- Strips bold/italic formatting: `**text**`, `*text*`, etc.
- Removes code blocks and inline code
- Removes tables and HTML tags
- Removes entire `<figure>` blocks (including `<img>` and `<figcaption>`, multiline)
- Removes YAML front matter
- Collapses multiple empty lines
- Unescapes HTML entities

## TTS Engine Comparison

| Engine     | Quality        | Online | German  | Best Use                      |
|------------|----------------|--------|---------|-------------------------------|
| edge       | High (neural)  | Yes    | Yes     | Recommended for all languages |
| google     | Good (free)    | Yes    | Yes     | Drafts, low-cost voiceover    |
| elevenlabs | Studio-quality | Yes    | Yes     | Professional audiobooks       |
| pyttsx3    | Low (robotic)  | No     | Limited | Testing, offline fallback     |

## Tips for Listening in the Car

- Use Edge TTS default speed (no adjustment needed, natural pacing)
- Choose a clear, articulate voice (`de-DE-ConradNeural` for German male)
- After generation, normalize audio volume for consistent loudness:

```bash
ffmpeg -i input.mp3 -af loudnorm=I=-16:TP=-1.5:LRA=11 -ar 44100 -b:a 192k output.mp3
```

- Use MP3 format for maximum car stereo compatibility

## Tips for Publishing

- Export one `.mp3` per chapter
- Use consistent filenames (the script numbers them automatically)
- Normalize volume with tools like `ffmpeg` or [Auphonic](https://auphonic.com)
- Add intro/outro manually if needed
- Note: Audible/ACX currently does not accept AI-narrated audiobooks
- Platforms accepting AI narration: Google Play Books, Kobo, Findaway/Spotify (with disclosure)

## Troubleshooting

| Problem                | Solution                                             |
|------------------------|------------------------------------------------------|
| No audio generated     | Check internet connection (Edge TTS requires online) |
| Wrong chapter order    | Configure `section_order` in `voice-settings.json`   |
| EPUB chapters missing  | Some EPUBs have non-standard structure, check output |
| Voice sounds unnatural | Try a different voice from `edge-tts --list-voices`  |
| ElevenLabs not working | Set `ELEVENLABS_API_KEY` in your environment         |
| Markdown sounds weird  | Check for leftover syntax or unsupported tags        |

## Related Topics

- [Automatically Export Book](https://github.com/astrapi69/write-book-template/wiki/Automatically-Export-Book)
- [Generate Images](https://github.com/astrapi69/write-book-template/wiki/Generate-Images)
- [Translation CLI Shortcuts](https://github.com/astrapi69/write-book-template/wiki/Translation-CLI-Commands-Shortcuts)