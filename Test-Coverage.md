🧪 Test Coverage – `pandoc_batch.py`
====================================

This page maps each **feature/use case** of the `pandoc_batch.py` script to the corresponding **unit tests**.  
Use it to verify coverage and quickly locate tests when a change is made.

* * *

1️⃣ Markdown Patching Logic
---------------------------

**Function:** `patch_markdown_text()`  
**Purpose:**

* Strip UTF-8 BOM if present.
    
* Normalize line endings to `\n`.
    
* Ensure a blank line follows any horizontal rule (`---`, `***`, `___`).
    

| Use Case | Test File | Test Function(s) |
| --- | --- | --- |
| BOM removal + newline normalization | `tests/test_patch_markdown_text.py` | `test_patch_strips_bom_and_normalizes_newlines` |
| No change when already correct | `tests/test_patch_markdown_text.py` | `test_patch_no_change_on_clean_text` |

* * *

2️⃣ Path and Command Building
-----------------------------

**Functions:** `rel_output_path()`, `build_cmd()`  
**Purpose:**

* Derive output file path while preserving folder structure.
    
* Assemble Pandoc command arguments with various options.
    

| Use Case | Test File | Test Function(s) |
| --- | --- | --- |
| Preserve directory structure in output | `tests/test_cmd_and_paths.py` | `test_rel_output_path_maps_structure` |
| Minimal build command generation | `tests/test_cmd_and_paths.py` | `test_build_cmd_basic` |
| Resource paths & extra Pandoc args | `tests/test_cmd_and_paths.py` | `test_build_cmd_resource_paths_and_extra` |

* * *

3️⃣ Single-File Processing
--------------------------

**Function:** `run_one()`  
**Purpose:**

* Patch file (in-place or via temp copy) and call Pandoc.
    
* Remove temp file after use.
    
* Return exit code and logs.
    

| Use Case | Test File | Test Function(s) |
| --- | --- | --- |
| Temp-file path when not in-place | `tests/test_run_and_main.py` | `test_run_one_uses_temp_when_not_inplace` |
| In-place patch modifies file | `tests/test_run_and_main.py` | `test_run_one_inplace_writes_back` |

* * *

4️⃣ End-to-End Runs (Main Function)
-----------------------------------

**Function:** `main()`  
**Purpose:**

* Discover `.md` files recursively.
    
* Apply Pandoc in parallel.
    
* Handle success/failure exit codes.
    

| Use Case | Test File | Test Function(s) |
| --- | --- | --- |
| Full run with pyproject defaults, test-only mode | `tests/test_run_and_main.py` | `test_main_end_to_end_test_only` |
| Failure handling with non-zero Pandoc return code | `tests/test_run_and_main.py` | `test_main_reports_failures` |

* * *

📊 Coverage Status
------------------

* **Core functions:** ✅ Fully covered by unit tests.
    
* **CLI parsing:** ✅ Covered indirectly through `main()` E2E tests.
    
* **Parallel execution:** ✅ Tested in E2E with multiple jobs.
    
* **Error handling:** ✅ Tested for missing files, Pandoc failures, and patch reporting.
    

* * *

🧪 Test Coverage — Image Generation → Injection Pipeline
========================================================

This page shows what’s covered by our test suite for the image pipeline:

* **Generator:** `scripts/generate_images_deepai.py`
    
* **Injector:** `scripts/inject_images.py`
    
* **Integration:** end-to-end flow from prompt → image file → Markdown injection
    

* * *

✅ How to run
------------

```bash
# from repo root
pytest -q
```

With coverage:

```bash
pytest -q \
  --cov=scripts/generate_images_deepai.py \
  --cov=scripts/inject_images.py \
  --cov-report=term-missing
```

Suggested `pytest.ini` (optional):

```ini
[pytest]
addopts = -q --cov=scripts/generate_images_deepai.py --cov=scripts/inject_images.py --cov-report=term-missing
```

Target: aim for **≥90% line coverage** on both modules, including edge/error paths.

* * *

1) `generate_images_deepai.py` — Use cases → Tests
--------------------------------------------------

| Use case | Test(s) |
| --- | --- |
| Loads character profiles (missing file returns `{}`) | `tests/test_generate_images_deepai.py::test_load_character_profiles_missing_returns_empty` |
| Prompt composition (single character + style) | `test_build_prompt_single_character_and_style` |
| Prompt composition (multiple characters, skip unknown) | `test_build_prompt_multiple_characters_and_missing` |
| Skip existing image unless `--overwrite` | `test_generate_image_skips_if_exists`, `test_overwrite_true_will_not_skip` |
| Handle DeepAI POST error (non-200) | `test_generate_image_handles_api_error` |
| Happy path: POST→`output_url`→GET→save | `test_generate_image_success_writes_file` |
| Missing `output_url` in response | `test_generate_image_missing_output_url` |
| CLI config guard: missing API key | `test_make_config_requires_api_key` |
| CLI “happy path”: full flow with monkeypatched network | `test_main_happy_path` |

**Extra/Edge coverage (recommended):**

| Edge case | Test(s) |
| --- | --- |
| Download GET fails / raises | `test_download_raises_http_error` |
| Invalid JSON files (prompts/characters) | `test_invalid_json_logged` |
| Missing prompt file | `test_make_config_missing_prompt_file` |
| `--api-key` flag overrides env var | `test_api_key_flag_overrides_env` |
| Prompt building trims commas / tuple keys | `test_prompt_building_edge_cases` |
| `main()` returns failure if any image fails | `test_main_returns_failure_if_any_generation_fails` |

* * *

2) `inject_images.py` — Use cases → Tests
-----------------------------------------

| Use case | Test(s) |
| --- | --- |
| Load prompts: **flat** (`{"prompts":[...]}`) | `tests/test_inject_images.py::test_load_prompts_flat_ok` |
| Load prompts: **nested** (`{"chapters":[{"prompts":[...]}]}`) | `test_load_prompts_nested_ok` |
| Invalid JSON / missing file | `test_load_prompts_invalid_json`, `test_load_prompts_missing_file` |
| Extract chapter key from filenames (`01-…`, `chapter_2-…`, etc.) | `test_chapter_key_from_filename` (parametrized) |
| Build mapping key→filename | `test_build_filename_map_collects_two_digit_keys` |
| Detect existing image by **basename** (avoid double insert) | `test_link_already_present_detects_by_basename` |
| Insert after first `# H1` and don’t duplicate | `test_inject_image_after_h1_and_not_duplicate` |
| Insert at top when no H1 (no blank line first) | `test_inject_image_at_top_when_no_h1` |
| Compute correct **relative path** from chapter → image | `test_compute_relative_path` |
| End-to-end injection (2 chapters, 2 images) | `test_process_injects_when_available` |
| Skip when link already present | `test_process_skips_if_already_present` |
| Count **missing prompt** and **missing image** correctly | `test_process_counts_missing_prompt_and_image` |
| `--dry-run` doesn’t write files | `test_dry_run_does_not_write` |

* * *

3) 🔗 Integration: Generator ↔ Injector
---------------------------------------

These tests simulate the full pipeline without network:

| Scenario | What it checks | Test(s) |
| --- | --- | --- |
| Happy path | Generator writes image files; injector inserts correct relative links; composed prompts include profiles + global style | `tests/test_images_integration.py::test_integration_generate_then_inject_happy_path` |
| Skips | Generator skips existing images; injector skips if link already present | `test_integration_skip_existing_and_skip_injection_if_present` |
| Partial failure | One image fails generation → injector counts `missing_image` | `test_integration_partial_failure_in_generation_reflected_in_inject` |
| Overwrite stability | `--overwrite` rewrites image without duplicating injected link | `test_integration_overwrite_true_regenerates_file_but_injection_stable` |

* * *

4) Troubleshooting
------------------

* **`No API key provided`** during generator tests  
    Set `DEEPAI_API_KEY` in env or pass `--api-key`. Our tests usually monkeypatch this.
    
* **`FileExistsError`** in integration test helpers  
    Use `exist_ok=True` when creating shared `scripts/data/` dir (fixed in `mk_project_tree`).
    
* **Top insert added blank line**  
    Fixed: when inserting at top, we don’t prepend an empty line (see `inject_image()`).
    

* * *

5) Quality Gates (suggested)
----------------------------

* **Line coverage:** ≥90% for both modules
    
* **Branches (critical paths):** POST/GET errors, missing `output_url`, duplicate detection, YAML front matter & H1 insertion
    

* * *

6) Related Files
----------------

* `scripts/generate_images_deepai.py`
    
* `scripts/inject_images.py`
    
* `tests/test_generate_images_deepai.py`
    
* `tests/test_inject_images.py`
    
* `tests/test_images_integration.py`
    

* * *


🧪 Test Coverage Map (Use Cases → Tests)
========================================

Below you’ll find a quick index of what we test and exactly **which test functions** cover each use case. Use it to jump from a requirement to the corresponding tests.

* * *

1) Image Path Conversion (Markdown/HTML)
----------------------------------------

### 1.1 `convert_to_absolute.py`

| Use case | Test file | Test(s) |
| --- | --- | --- |
| Relative → Absolute (happy path) | `tests/test_convert_to_absolute.py` | `test_converts_relative_image_to_absolute` |
| Keep already-absolute, skip missing | `tests/test_convert_to_absolute.py` | `test_keeps_already_absolute_and_skips_missing` |
| Preserve title, handle angle brackets | `tests/test_convert_to_absolute.py` | `test_preserves_title_and_handles_angle_brackets` |
| Skip fenced & inline code | `tests/test_convert_to_absolute.py` | `test_skips_inside_code_blocks_and_inline_code` |
| Walk multiple directories | `tests/test_convert_to_absolute.py` | `test_directory_walk_multiple_dirs` |
| No write on no change | `tests/test_convert_to_absolute.py` | `test_no_write_when_no_change` |
| Dot / dotdot relatives | `tests/test_convert_to_absolute_extra.py` | `test_relative_with_dot_and_dotdot` |
| Ignore protocol/data URLs | `tests/test_convert_to_absolute_extra.py` | `test_protocol_and_data_urls_are_ignored` |
| Mixed multiple images per line | `tests/test_convert_to_absolute_extra.py` | `test_multiple_images_same_line_mixed` |
| Title quoting (single/double) | `tests/test_convert_to_absolute_extra.py` | `test_single_quoted_title_is_preserved` |
| Mixed convertible & nonconvertible | `tests/test_convert_to_absolute_extra.py` | `test_mixed_convertible_and_nonconvertible` |
| Walk three default dirs (mixed) | `tests/test_convert_to_absolute_extra.py` | `test_walk_three_default_dirs_with_mixed_content` |
| Fuzz: spaces & parentheses | `tests/test_convert_to_absolute_fuzz.py` | `test_fuzz_relative_images_with_parentheses_and_spaces` |
| Fuzz: bare URL with parentheses | `tests/test_convert_to_absolute_fuzz.py` | `test_bare_url_with_parentheses_and_no_angle_brackets` |
| Fuzz: title after bare URL | `tests/test_convert_to_absolute_fuzz.py` | `test_title_single_or_double_quotes_following_bare_url` |

### 1.2 `convert_to_relative.py`

| Use case | Test file | Test(s) |
| --- | --- | --- |
| Absolute → Relative (Markdown) | `tests/test_convert_to_relative.py` | `test_markdown_image_absolute_to_relative` |
| HTML `<img src>` and `<a href>` | `tests/test_convert_to_relative.py` | `test_html_img_and_a_tags` |
| Skip URLs, anchors, non-assets | `tests/test_convert_to_relative.py` | `test_skip_urls_anchors_and_non_assets` |
| Idempotency (re-run safe) | `tests/test_convert_to_relative.py` | `test_idempotency` |

### 1.3 Round-trip consistency (Abs → Rel)

| Use case | Test file | Test(s) |
| --- | --- | --- |
| `convert_to_absolute` then `convert_to_relative` restores relative paths (including titles, spaces/parentheses) | `tests/test_convert_round_trip.py` | `test_convert_absolute_then_back_relative_round_trip` |

* * *

2) Book Export (`full_export_book.py`)
--------------------------------------

### 2.1 `full_export_book.py`

| Use case | Test file | Test(s) |
| --- | --- | --- |
| Pre/compile/post execution order | `tests/test_full_export_pipeline.py` | `test_pipeline_runs_in_order`, `test_skip_images_skips_pre_and_post` |
| Language resolution (CLI vs metadata) | `tests/test_full_export_pipeline.py` | `test_language_from_cli_overrides_metadata`, `test_language_from_metadata_used_when_cli_missing` |
| Running external scripts (success + error) | `tests/test_full_export.py` | `test_run_script_success`, `test_run_script_failure` |
| Output folder cleanup & backup | `tests/test_full_export.py` | `test_prepare_output_folder_moves_existing_to_backup_and_creates_new` |
| Compile book basic pandoc call | `tests/test_full_export.py` | `test_compile_book_calls_pandoc` |

✅ **Notes:**

* Current tests cover **happy paths** and **basic error propagation** for subprocess calls.
    
* Format-specific flags, fallback paths (e.g., missing metadata, missing `pyproject.toml`), and multi-format handling are **not yet covered** — see **Test Coverage Gaps** section for improvement ideas.
    

* * *

3) Image Tag Helper (`convert_img_tags.py`)
-------------------------------------------

| Use case | Test file | Test(s) |
| --- | --- | --- |
| To-absolute converts relative, leaves absolute as-is | `tests/test_convert_img_tags.py` | `test_to_absolute_converts_relative_and_leaves_abs` |
| To-relative only within `assets/` | `tests/test_convert_img_tags.py` | `test_to_relative_only_under_assets` |
| No write when no change | `tests/test_convert_img_tags.py` | `test_no_write_when_no_change` |
| Preserve other attrs, normalized order | `tests/test_convert_img_tags.py` | `test_preserves_other_attributes_and_normalizes_order` |

* * *

4) Links-to-Plain-Text Converter (print-safe)
---------------------------------------------

| Use case | Test file | Test(s) |
| --- | --- | --- |
| Basic link → text conversion | `tests/test_convert_links_to_plain_text.py` | `test_basic_link_conversion` |
| Skip images & anchors | `tests/test_convert_links_to_plain_text.py` | `test_skip_images_and_anchor_links` |
| Skip links inside code (inline & fenced) | `tests/test_convert_links_to_plain_text.py` | `test_skip_links_in_code` |
| File-level + batch conversion | `tests/test_convert_links_to_plain_text.py` | `test_file_and_many_conversion` |
| Multiple links same line | `tests/test_convert_links_to_plain_text_extra.py` | `test_multiple_links_same_line` |
| Drop title, preserve label | `tests/test_convert_links_to_plain_text_extra.py` | `test_title_is_dropped_and_label_preserved` |
| Angle-brackets + parentheses in URL | `tests/test_convert_links_to_plain_text_extra.py` | `test_angle_brackets_with_parentheses_in_url` |
| Query & fragment handling | `tests/test_convert_links_to_plain_text_extra.py` | `test_query_and_fragment` |
| Protocol-relative URL (`//cdn`) | `tests/test_convert_links_to_plain_text_extra.py` | `test_protocol_relative_url` |
| `mailto:` and `tel:` | `tests/test_convert_links_to_plain_text_extra.py` | `test_mailto_and_tel` |
| Relative link verbatim | `tests/test_convert_links_to_plain_text_extra.py` | `test_relative_link_is_converted_verbatim` |
| Anchor-only skip | `tests/test_convert_links_to_plain_text_extra.py` | `test_anchor_only_is_skipped` |
| Code blocks untouched (multi) | `tests/test_convert_links_to_plain_text_extra.py` | `test_inline_code_and_fenced_code_with_multiple_links_untouched` |
| File round-trip (write/read) | `tests/test_convert_links_to_plain_text_extra.py` | `test_file_roundtrip` |
| Note: URL with parentheses, no angle-brackets | `tests/test_convert_links_to_plain_text_extra.py` | `test_url_with_parentheses_without_angle_brackets_note` |

* * *

5) Project Hygiene & Utilities
------------------------------

### 5.1 Git cache cleaner

| Use case | Test file | Test(s) |
| --- | --- | --- |
| Calls git commands in correct order | `tests/test_clean_git_cache.py` | `test_clean_git_cache_calls_commands_in_order` |
| Propagates git command errors | `tests/test_clean_git_cache.py` | `test_clean_git_cache_propagates_errors` |
| Non-aggressive mode flags | `tests/test_clean_git_cache.py` | `test_clean_git_cache_non_aggressive` |

### 5.2 Sanitize script

| Use case | Test file | Test(s) |
| --- | --- | --- |
| Replace invisibles, map spaces | `tests/test_sanitize.py` | `test_sanitize_replaces_invisibles_and_maps_spaces` |
| Remove BOM & controls | `tests/test_sanitize.py` | `test_sanitize_removes_bom_and_controls` |
| Newline normalization & trailing newline | `tests/test_sanitize.py` | `test_newline_normalization_and_trailing_newline` |
| Process file writes + backup | `tests/test_sanitize.py` | `test_process_file_writes_and_backup` |
| No change → no backup | `tests/test_sanitize.py` | `test_process_file_no_change_no_backup` |
| Main dry-run & excludes | `tests/test_sanitize.py` | `test_main_dry_run_and_excludes` |
| Main actual write | `tests/test_sanitize.py` | `test_main_actual_write` |

### 5.3 Init script

| Use case | Test file | Test(s) |
| --- | --- | --- |
| Writes nested ISBN, updates files | `tests/test_init_book_project.py` | `test_init_writes_nested_isbn_and_updates_files` |

### 5.4 Image conversion (high-level)

| Use case | Test file | Test(s) |
| --- | --- | --- |
| Convert Markdown images to absolute (scenario) | `tests/test_image_conversion.py` | `test_convert_markdown_images_to_absolute` |

* * *

6) Chapter File Generator (`create_chapters.py`)
------------------------------------------------

| Use case | Test file | Test(s) |
| --- | --- | --- |
| Default dir, explicit start, default pattern | `tests/test_create_chapters.py` | `test_creates_files_in_default_dir` |
| Custom project dir + custom pattern | `tests/test_create_chapters.py` | `test_respects_project_dir_and_custom_pattern` |
| Autodetect next number with custom pattern | `tests/test_create_chapters.py` | `test_autostart_after_existing_with_custom_pattern` |
| Ignores nonmatching files during autodetect | `tests/test_create_chapters.py` | `test_autostart_ignores_nonmatching_files` |
| Dry-run mode | `tests/test_create_chapters.py` | `test_dry_run_with_pattern_creates_nothing` |
| Validation: total must be ≥ 1 | `tests/test_create_chapters.py` | `test_invalid_total_raises` |
| Validation: start must be ≥ 1 | `tests/test_create_chapters.py` | `test_invalid_start_raises` |
| Validation: name-pattern must contain `{num}` | `tests/test_create_chapters.py` | `test_missing_num_placeholder_raises` |

* * *

7) End-to-End Scenarios (What this all guarantees)
--------------------------------------------------

* **Pre-export normalization**: All image paths become absolute so Pandoc can resolve assets.
    
* **Post-export restoration**: Source files are returned to clean relative paths.
    
* **Robust parsing**: Spaces, parentheses, angle brackets, titles are handled correctly.
    
* **Safe editing**: No changes inside code blocks; idempotent transformations.
    
* **Config fidelity**: Language setting respects CLI > metadata > default.
    
* **CI safety**: Subprocess failures bubble up; no silent skips.
    
* **Chapter creation**: Works for any `{num}`-based pattern, auto-detects last number, supports dry-run previews.
    

* * *

7) Emoji Replacement (replace_emojis.py)

Use case                                        | Test file                          | Test(s)
----------------------------------------------- | ---------------------------------- | ---------------------------------------------
Replace emojis in plain text (count & order)    | tests/test_replace_emojis_text.py  | test_replace_basic, test_replace_handles_overlap_order, test_replace_no_change_on_empty
Overwrite file in place only when changed       | tests/test_replace_emojis_io.py    | test_process_file_overwrite
Copy mode creates -final.md only when changed   | tests/test_replace_emojis_io.py    | test_process_file_copy_only_if_changed
Skip *.md.bak; walk sections                    | tests/test_replace_emojis_walk_and_cli.py | test_iter_md_files_skips_bak
CLI dry-run + report (no writes)                | tests/test_replace_emojis_walk_and_cli.py | test_cli_dry_run_reports_and_writes_only_when_not_dry
CLI overwrite with external map module          | tests/test_replace_emojis_walk_and_cli.py | test_cli_overwrite

8) Link Stripping (strip_links.py)

Use case                                       | Test file                      | Tests
---------------------------------------------- | ------------------------------ | ---------------------------------------------
Inline links -> plain text                     | tests/test_strip_links_text.py | test_basic_link_to_text, test_multiple_links
Do not touch images ![alt](url)                | tests/test_strip_links_text.py | test_does_not_touch_images
Skip inline code `...`                         | tests/test_strip_links_text.py | test_skips_inline_code
Skip fenced code blocks ``` / ~~~              | tests/test_strip_links_text.py | test_skips_fenced_code_blocks_triple_backticks, test_skips_fenced_code_blocks_tildes
Overwrite only when changed                    | tests/test_strip_links_io.py   | test_process_overwrite
Copy mode creates -nolinks.md only if changed  | tests/test_strip_links_io.py   | test_process_copy_only_when_changed, test_process_copy_when_changed
CLI: missing file, dry-run, copy, overwrite    | tests/test_strip_links_cli.py  | test_cli_missing_file_returns_1, test_cli_dry_run_reports_and_writes_nothing, test_cli_copy_mode_writes_suffix, test_cli_overwrite


9) Export Validators (validate_format.py)

Use case                                | Test file                         | Tests
--------------------------------------- | --------------------------------- | ----------------------------------------------
EPUB valid via epubcheck                | tests/test_validate_epub.py       | test_epub_success
EPUB has issues (nonzero rc)            | tests/test_validate_epub.py       | test_epub_issues
EPUB: epubcheck missing                 | tests/test_validate_epub.py       | test_epub_missing_binary
EPUB: timeout                           | tests/test_validate_epub.py       | test_epub_timeout
EPUB: missing file                      | tests/test_validate_epub.py       | test_epub_missing_input
PDF valid via pdfinfo                   | tests/test_validate_pdf.py        | test_pdf_success
PDF failure (stderr reported)           | tests/test_validate_pdf.py        | test_pdf_failure
PDF: pdfinfo missing                    | tests/test_validate_pdf.py        | test_pdf_no_pdfinfo
PDF: timeout                            | tests/test_validate_pdf.py        | test_pdf_timeout
PDF: missing file                       | tests/test_validate_pdf.py        | test_pdf_missing
DOCX ZIP structure valid                | tests/test_validate_docx_and_md.py| test_docx_valid
DOCX invalid structure                  | tests/test_validate_docx_and_md.py| test_docx_invalid_structure
DOCX corrupted                          | tests/test_validate_docx_and_md.py| test_docx_corrupted
DOCX missing                            | tests/test_validate_docx_and_md.py| test_docx_missing
Markdown: non-empty                     | tests/test_validate_docx_and_md.py| test_md_nonempty
Markdown: empty                         | tests/test_validate_docx_and_md.py| test_md_empty
Markdown: missing                       | tests/test_validate_docx_and_md.py| test_md_missing
CLI: autodetect by extension (md)       | tests/test_validate_cli.py        | test_cli_autodetect_md
CLI: forced type overrides extension    | tests/test_validate_cli.py        | test_cli_forced_type_overrides_extension


