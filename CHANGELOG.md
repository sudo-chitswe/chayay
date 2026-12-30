# Changelog

All notable changes to ChaYay (ချရေး) are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.3.0] - 2026-12-30

Native Iced preview architecture, LaTeX math, interactive Mermaid lightbox, and background PDF export.

### Added
- **Pure-Rust Native Preview (`src/native_preview/`):** Complete Markdown preview rendered natively with Iced widgets — no embedded WebView overhead.
- **Native LaTeX / KaTeX Math Rendering:** Inline `$...$` and display `$$...$$` equations parsed and typeset with `latex-rust` and the embedded STIX Two Math font, rendered to cached SVGs.
- **Native Mermaid Diagrams & Interactive Lightbox:** Flowcharts, sequence diagrams, class diagrams, ER diagrams, and state diagrams rendered via `mermaid-rs-renderer`. Click any diagram to open a GPU-rasterized lightbox with smooth zoom/pan, fit (`0`), 100% (`1`), zoom (`+`/`-`), `Esc` close, and one-click PNG/SVG export.
- **Background PDF Export (`src/pdf_export.rs`):** Isolated `--export-pdf-worker` subprocess using offscreen WebKitGTK so exporting documents to PDF never blocks the editor UI and disables audio probes.
- **Rich Markdown Elements:** Syntax-highlighted fenced code blocks (`iced::highlighter`), native GFM table widget, inline math + styled text flow layout, task lists, footnotes, and local image rendering (`png`, `jpeg`, `webp`, `gif`, `svg`).
- **Keyboard & Display Controls:** Preview font scaling (`Ctrl+=` / `Ctrl+-` / `Ctrl+0`), Explorer sidebar toggle (`Ctrl+B`), Font Settings dialog (`Ctrl+,`), and System/Dark/Light theme selector.
- **Self-Contained Export Tests:** Replaced hardcoded local file paths in `tests/export_test.rs` with inline math and Mermaid fixtures.

### Changed
- **Removed Embedded WebView Preview:** Dropped `wry` and `iced_wry` dependencies from the main UI window to eliminate WebView resize/focus flicker and cut memory usage.
- **Streamlined Top Bar & Menus:** Consolidated navigation into `Explorer`, `File`, `Workspace`, `View`, and `Help` menus with `Editor`, `Split`, and `Preview` view mode controls.
- **Centralized Release Metadata:** Unified v0.3.0 versioning in `src/config.rs` and updated release links and packaging metadata to `https://github.com/sudo-chitswe/chayay`.

### Performance
- **Asynchronous Coalesced Session Persistence:** `save_session_async` writes session snapshots on a dedicated background worker thread and coalesces rapid edits so typing never blocks on disk I/O.
- **GPU-Rasterized Lightbox & Render Caches:** Pre-rasterizes diagram SVGs inside a single GPU atlas layer and caches rendered math, Mermaid, and local image outputs across edits.

### Packaging
- Automated Linux `x86_64` release build via `./build-release.sh` producing:
  - `ChaYay-0.3.0-x86_64.AppImage`
  - `chayay-iced_0.3.0_amd64.deb`
  - `chayay-iced-v0.3.0-linux-x86_64.tar.gz` (with user-local `install.sh`)
  - `chayay-iced-linux-x86_64` (standalone stripped binary)
- Automated Windows `x86_64` release build via GitHub Actions (`.github/workflows/build-windows.yml`) producing:
  - `ChaYay-0.3.0-windows-x86_64.exe` (standalone GUI executable; background PDF export is currently Linux-only)
  - `ChaYay-0.3.0-windows-x86_64.zip` (portable archive with `chayay.exe`, `README.md`, and `CHANGELOG.md`)
- Combined `SHA256SUMS` covering all Linux and Windows release artifacts.

## [0.2.6] - 2026-08-08

Legacy Flutter Desktop release.

### Added
- Standalone Linux `x86_64` AppImage alongside portable Windows `x64` zip release.
- HarfBuzz-backed Myanmar script shaping for PDF export.
- Mermaid diagram preview and GitHub-style callout support.

## [0.2.5] - 2026-06-15

Legacy Flutter Desktop release.

### Added
- Microsoft Fluent Design UI for Windows 10/11 with adaptive dark and light themes.
- Live split-view Markdown preview, single-file and stitched PDF export, and workspace file explorer.

## [0.1.0] - 2026-11-04

### Added
- Initial ChaYay Rust + Iced desktop Markdown editor prototype with multi-tab editing, workspace browsing, live preview, and session restoration.
