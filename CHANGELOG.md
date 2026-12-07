# Changelog

All notable changes to this project are documented here.

## Unreleased

- Fixed HTTP 414 failures on large font collections (issue #2) by splitting recognized Scribd font stylesheet bundles by complete URL length before fetching. Both linked and metadata-generated bundles are covered; every font code is retained and failed stylesheet requests still stop the export.

## 1.4.9 - 2026-11-06

- Fixed missing selectable text in merged previews declaring more than 32 font subsets, including the 67-page Vietnamese document `718119075`. All declared subsets are now considered instead of silently truncating the decoder.
- Removed document-wide face/glyph cutoffs: identical subset bytes share data, inference yields between font groups, and character blocks/reference profiles resolve on demand. Per-font table, cmap-entry, and outline-complexity bounds remain in place.
- Expanded local reference signatures across public Unicode entries in all selected reference-font collection faces. Added explicit coverage metadata and options for additional local fonts or directory scanning. This is multilingual reference coverage, not a universal language/font decoder. Original document fonts still supply every visible glyph; no OCR, uploads, or bundled font files.
- Retained clearly separated, geometry-verified identity matches in unchanged character blocks without accepting ambiguous matches.
- Fixed repeated shadow letters and positioning spaces in the invisible copy layer; NBSP/narrow NBSP copy as ordinary spaces, without altering visible text or genuine repeated letters.
- Added large-document, late-anchor, CJK/supplementary-Unicode, ambiguity, and copy-cleanup regressions plus an opt-in PDF.js check of the affected document. Unverified private-use or mathematical symbols may remain visual-only.
- Verified 57 JavaScript and 3 Python tests, nine local multilingual font samples, the existing English/Polish regressions, and selectable text on all 67 affected Vietnamese pages. The corrected heading copies without doubled letters or NBSP; all page images remain unchanged. One successfully fetched image was replayed in memory to avoid an intermittent local test-proxy error during the full-pipeline check.

## 1.4.8 - 2026-10-14

- Restored persisted rendering/completion/error progress after Manifest V3 worker restarts; a fresh idle timestamp no longer hides session state.
- Serialized first-time offscreen renderer creation so simultaneous document requests both reach the queue. Failed creation remains retryable.
- Kept popup preparation errors visible across status polls until another download attempt.
- Revoked PDF blob URLs immediately on canceled/failed saves or failed messaging, while retaining delayed cleanup for successfully started downloads.
- Preferred complete geometry-backed font decoding over a uniquely ordered but incorrect glyph-ID permutation.
- Rejected solid CSS fills, visible borders/outlines, and shadows as unsupported painted content rather than silently exporting them as blank white pages.
- Reused existing font-width variants across identical repeated-character fragments, preventing needless embedded-font growth and quadratic subset searches for those fragments.
- Added regression coverage for all seven audit findings plus creation retries and successful-download cleanup. All 46 automated tests pass; the actual Polish-font and prior English copy checks still pass.

## 1.4.7 - 2026-10-14

- Fixed issue #1: a genuine blank Scribd page no longer aborts the whole export. Blank pages remain white at their original dimensions and position in the PDF.
- Retained error handling for missing/invalid page containers, visible error text, unsupported media, CSS images, and failed downloads; these are not silently converted to blank pages.
- Added a mixed three-page export regression with a blank middle page and rejection checks, including class-based CSS images and generated pseudo-text. All 37 automated tests pass; a real-browser synthetic export preserves an entirely white middle page and rejects a CSS image page.

## 1.4.6 - 2026-10-14

- Added an offline vector-signature fallback for older scrambled TrueType subsets with shuffled glyph IDs. Compact bundled reference-glyph profiles recover a consistent 16-entry permutation; conflicting or insufficient evidence fails closed. No OCR, recognition service, font-file bundling, or document-specific replacement table.
- Added character-block checks to distinguish scrambled Latin/Polish text and punctuation from unchanged blocks. Original Scribd fonts still render every visible glyph.
- Verified readable selectable text across all 10 pages of `492478137/tkanki-zwierzęce`, including the previously missing page-4 paragraphs and Polish diacritics. One unsupported arrow symbol remains visual-only.
- Fixed selection bounds for exceptionally wide layout spaces by lowering coordinate resolution only for affected copy-font subsets, without changing their em scale or visible page images.
- Verified 12,452 selection boxes, correct Polish copy output in PDF.js 3/PDFium/pypdf, and unchanged image streams. The prior 22-page English copy regression still passes.
- Added bounded outline parsing, synthetic shuffled-font/conflict regressions, opt-in actual-font checks, and a development-time reference-signature generator. All 33 automated tests pass.

## 1.4.5 - 2026-10-14

- Fixed missing visible text on pages with multiple stacked `text_layer` containers. The exporter now loads fonts and extracts positioned text from every layer instead of only the first.
- Verified all 92 text fragments on page 4 of `492478137/tkanki-zwierzęce`; the previously absent lower paragraphs now render.
- Added a two-layer extraction regression and generalized the opt-in browser export runner for other document URLs and single-page checks. All 27 automated tests pass.
- This release fixes missing visual text only. This Polish document's older scrambled fonts are still unsupported for readable copying; unresolved mappings remain omitted from the copy layer rather than producing gibberish.

## 1.4.4 - 2026-10-05

- Fixed copied gibberish from supported Scribd scrambled subset fonts: supplied font cmap/glyph-order metadata now recovers a unique document-specific ASCII permutation. No OCR, external recognition service, or hardcoded document key.
- Kept original encoded strings for visual rendering and wrote decoded Unicode into the separate invisible PDF copy layer.
- Fixed selection bounds using measured per-character preview ranges and a tiny embedded geometry-only font for the invisible layer, preventing viewer fallback fonts from expanding or shifting highlights. Visible Scribd fonts/images are unchanged.
- Fixed extra spaces such as `Pre pare d b y` in older PDF.js viewers. Character widths now use font advance metrics at a stable em scale; incompatible widths use separate reusable subsets, and collapsed spaces retain sensible nominal metrics. Verified with PDF.js 3 and 6, PDFium, and pypdf.
- Added bounded SFNT cmap format 4/12 parsing; ambiguous, conflicting, unsupported, and private-use mappings fail closed instead of yielding guessed text.
- Added popup counts for decoded pages and warnings for unresolved custom-font fragments.
- Verified readable headings, paragraphs, and numeric sequences in the complete 22-page `507619928/B-tree-dbms` export. All rendered image streams are unchanged; normal and cold/zoomed PDFs match exactly. Unresolved symbol glyphs remain visual-only.
- Added decoder/parser regressions and an opt-in real-PDF text/appearance verification command.

## 1.4.3 - 2026-10-04

- Fixed the remaining visible gibberish in documents such as `507619928/B-tree-dbms`: the export job now carries the font-family rules that Scribd generates from `docManager.addFont(...)`, not just the font files.
- Discovers the document font stylesheet from built-in metadata even before the live preview loads it. No OCR or external font substitution.
- Removes live-preview zoom from export coordinates and preserves source font sizes, letter spacing, and word spacing.
- Cleans up offscreen layout nodes even when font loading fails.
- Verified the complete 22-page document through the real preparation/render/PDF pipeline with six workers. Cold-start/zoomed and normal exports are byte-identical; all pages were visually inspected.
- Added preparation-path regression tests and an opt-in browser integration runner, alongside the existing queue and timeout tests.

## 1.4.2 - 2026-10-04

- Fixed garbled or missing English on previews that use Scribd's document-specific embedded fonts.
- Added explicit font loading before page rasterization and switched font-bearing pages to a DOM canvas that shares the loaded browser font set.
- Avoided exposing Scribd's font-encoded glyph strings as incorrect selectable Unicode when the source does not provide a real Unicode mapping.
- Added regression coverage for stylesheet discovery, relative font URLs, font readiness, DOM-canvas selection, and encoded text layers.

## 1.4.1 - 2026-09-28

- Fixed downloads that could remain stuck at `Rendering 0 / N pages` when a Scribd asset response stalled.
- Added the official same-origin embedded-preview flow as a fallback for Scribd document pages.
- Reused page DOM already rendered by Scribd to avoid unnecessary page-data requests.
- Added bounded page/image downloads, image-decode timeouts, and regression coverage for stalled assets.
- Kept the Download button locked with immediate preparation feedback, preventing repeat clicks while the page list and token are loading.
- Added a deduplicated FIFO document queue so different previews can be added during a download and rendered one at a time.

## 1.4.0 - 2026-09-28

- Added a custom violet-and-blue extension logo selected from six concepts.
- Added optimized transparent PNG icons at 16, 32, 48, and 128 pixels.
- Added the logo to the extension manifest, toolbar action, and README hero.

## 1.3.1 - 2026-09-28

- Documented and surfaced support for previews opened through `scribdvdownloader.com`.
- Clarified that embedded-preview support does not require additional access to the outer website.

## 1.3.0 - 2026-09-28

- Added official `scribd.com/doc/...` and `scribd.com/document/...` support.
- Replaced the separate visible progress tab with a hidden offscreen renderer.
- Added persistent global progress in the toolbar popup.
- Preserved Scribd-provided Unicode text layers in generated PDFs.
- Added automatic detection of embedded Scribd previews.
- Added concurrent page loading, retry handling, and clipped sprite reconstruction.

## 1.2.0 - 2026-09-28

- Added selectable Unicode text-layer support using Scribd's built-in text data.
- Added text/vector page rendering without OCR.

## 1.1.0 - 2026-09-28

- Added a toolbar download button and automatic iframe detection.
- Removed the need for manual scrolling.

## 1.0.0 - 2026-09-28

- Initial image-page reconstruction and PDF export.
