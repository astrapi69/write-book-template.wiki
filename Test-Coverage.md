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

2) Full Export Pipeline (`full_export_book.py`)
-----------------------------------------------

| Use case | Test file | Test(s) |
| --- | --- | --- |
| Calls conversion scripts in correct order (abs → img-abs → compile → rel → img-rel) | `tests/test_full_export_pipeline.py` | `test_pipeline_runs_convert_scripts_in_correct_order` |
| `--skip-images` disables both conversions | `tests/test_full_export_pipeline.py` | `test_skip_images_flag_skips_pre_and_post` |
| CLI `--lang` overrides `metadata.yaml` | `tests/test_full_export_pipeline.py` | `test_language_resolution_cli_overrides_metadata` |
| Fallback to metadata language if CLI not provided | `tests/test_full_export_pipeline.py` | `test_language_resolution_uses_metadata_when_cli_missing` |
| Subprocess failures bubble up | `tests/test_full_export_pipeline.py` | `test_run_script_bubbles_up_subprocess_errors` |
| `run_script` success/failure basics | `tests/test_full_export.py` | `test_run_script_success`, `test_run_script_failure` |
| Output folder prep (backup/clean) | `tests/test_full_export.py` | `test_prepare_output_folder_moves_and_recreates_output` |
| Compile call plumbing (no Pandoc exec needed) | `tests/test_full_export.py` | `test_compile_book` |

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
| Validation: total must be >= 1 | `tests/test_create_chapters.py` | `test_invalid_total_raises` |
| Validation: start must be >= 1 | `tests/test_create_chapters.py` | `test_invalid_start_raises` |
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
