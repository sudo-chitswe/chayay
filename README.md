# ChaYay (ချရေး)

<p align="center">
  <img src="chayay.png" width="96" height="96" alt="ChaYay logo">
</p>

**ChaYay** is a lightweight, local-first Markdown, LaTeX math, and Mermaid diagram desktop editor written in **Rust with Iced**. Release v0.3.0 replaces the embedded WebView preview with a pure-Rust native renderer, embedded STIX Two math typesetting, an interactive GPU-rasterized Mermaid lightbox, and isolated background PDF export.

---

## Screenshot

![ChaYay v0.3.0 split view showing Markdown editor, Myanmar heading, STIX Two LaTeX math, Mermaid diagram, GFM table, syntax-highlighted Rust code, and task list](screenshot.png)

---

## Downloads (v0.3.0 — Linux & Windows x86_64)

Download the latest packages from [GitHub Releases](https://github.com/sudo-chitswe/chayay/releases/tag/v0.3.0):

| Platform / Format | Filename | Install |
| :--- | :--- | :--- |
| **Linux AppImage** | `ChaYay-0.3.0-x86_64.AppImage` | `chmod +x ChaYay-0.3.0-x86_64.AppImage && ./ChaYay-0.3.0-x86_64.AppImage` |
| **Debian / Ubuntu** | `chayay-iced_0.3.0_amd64.deb` | `sudo apt install ./chayay-iced_0.3.0_amd64.deb` |
| **Linux Portable Tarball** | `chayay-iced-v0.3.0-linux-x86_64.tar.gz` | `tar -xzf chayay-iced-v0.3.0-linux-x86_64.tar.gz && ./chayay-iced-v0.3.0-linux-x86_64/install.sh` |
| **Linux Standalone Binary** | `chayay-iced-linux-x86_64` | `chmod +x chayay-iced-linux-x86_64 && ./chayay-iced-linux-x86_64` |
| **Windows Executable** | `ChaYay-0.3.0-windows-x86_64.exe` | `.\ChaYay-0.3.0-windows-x86_64.exe` |
| **Windows Portable Zip** | `ChaYay-0.3.0-windows-x86_64.zip` | `Expand-Archive ChaYay-0.3.0-windows-x86_64.zip -DestinationPath ChaYay; .\ChaYay\chayay.exe` |

> On Windows, editing, live Markdown preview, STIX Two LaTeX math, Mermaid diagrams, and interactive lightbox PNG/SVG export run natively. Background PDF export (`Ctrl+P`) is currently Linux WebKitGTK only.

Verify downloads with `sha256sum -c SHA256SUMS`.

Looking for the legacy Flutter Windows build? Download [ChaYay v0.2.6](https://github.com/sudo-chitswe/chayay/releases/tag/0.2.6).

---

## What's New in v0.3.0

See [CHANGELOG.md](CHANGELOG.md) for the full release history.

- Native Rust/Iced Markdown preview with syntax-highlighted code blocks, GFM tables, task lists, footnotes, and local images.
- Inline and display LaTeX math via `latex-rust` with embedded STIX Two Math font.
- Native Mermaid diagrams via `mermaid-rs-renderer` with interactive lightbox (zoom, pan, fit, 100%, PNG/SVG export).
- Isolated background PDF export (`--export-pdf-worker`) so exporting never blocks typing.
- Asynchronous coalesced session persistence and System/Dark/Light themes.

---

## Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Ctrl + N` | New tab |
| `Ctrl + O` | Open file |
| `Ctrl + S` | Save current document |
| `Ctrl + W` | Close active tab |
| `Ctrl + B` | Toggle Explorer sidebar |
| `Ctrl + P` | Export to PDF |
| `Ctrl + ,` | Font & editor settings |
| `Ctrl + Z` / `Ctrl + Shift + Z` | Undo / Redo |
| `Ctrl + +` / `Ctrl + -` / `Ctrl + 0` | Adjust or reset preview font size |
| `F2` / `Delete` | Rename or delete selected workspace item |
| `+` / `-` / `0` / `1` / `Esc` | Mermaid lightbox zoom, fit, 100%, close |

---

## GitHub Pages Deployment

This repository deploys automatically to GitHub Pages via `.github/workflows/deploy.yml` on every push to `master`. `.nojekyll` is included so static assets (`index.html`, `preview.png`, `screenshot.png`, `chayay.png`, `CHANGELOG.md`) are served directly.

---

## License

ChaYay is open-source software licensed under the MIT License.
