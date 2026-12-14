# Clipwell

A lightweight Windows clipboard history manager — runs in the system tray, pops up instantly via a global hotkey (default `Win + V`), and pastes back to the previous window with a single click.

This repository hosts **release downloads only**. Grab the latest build from the [Releases](https://github.com/denphon/clipwell/releases) page.

## Download & install

1. Open the [Releases](https://github.com/denphon/clipwell/releases) page.
2. Choose how to install:
   - **Installer**: download `Clipwell-<version>-Setup.exe` and run it (adds Start menu / desktop shortcuts and an uninstall entry).
   - **Portable**: download `Clipwell-<version>-portable.zip`, extract it anywhere, and run `Clipwell.exe` (data stays next to the exe).

Requires the **WebView2 Runtime**, which ships with Microsoft Edge on Windows 10/11 (already present on most systems).

## Features

- Tracks clipboard history for **text, images, and files/folders**.
- **Rich text (HTML/RTF)** is captured and restored, with a formatted preview in the list and a "paste as plain text" option.
- Images use the lossless **PNG** format (transparency preserved) and export as `.png`.
- **Smart recognition** for plain text: color values show a swatch preview, HTTP and HTTPS links are highlighted, and code is shown in a monospace block.
- **Markdown rendering**: text recognized as Markdown is rendered as rich text in both the list and the preview, and a rich paste pastes the rendered result.
- **Preview window**: open an entry's full content in a separate resizable window (centered, text selection, rich/plain toggle, clickable links); close it with Escape. A find box highlights matches in every mode (Enter / Shift+Enter to step through), and the structured tree can filter to matching entries. Images are shown at their real physical size (DPI-aware) and support scroll-to-zoom, drag-to-pan and middle-click reset. **First / Previous / Next / Last** buttons (and `Home` / `PageUp` / `PageDown` / `End` keys) step through the currently visible (filtered/searched) list of entries.
- **Structured preview**: JSON / YAML / XML / HTML and **JWT / JWE tokens** (including a `Bearer <token>` prefix) are shown as a collapsible, syntax-highlighted tree (expand/collapse all via `Ctrl+=` / `Ctrl+-`, hide empty fields, **copy as JSON** via `Ctrl+Shift+C`). Captured-log line labels like `[OUTGOING]` / `[INCOMING]` are preserved so the direction stays visible.
- **Copy individual nodes** in structured previews: hover over any node and click Copy. Strings are copied verbatim, objects/arrays as formatted JSON, and numbers/booleans/null as their values. Copying respects hide-empty/filter settings and keeps collapsed or shortened values complete, with success feedback and localized error messages.
- **Robust content detection**: structured data and Markdown ignore leading/trailing Unicode whitespace and invisible/control characters, including WebSocket record separators. JSON parsing also ignores literal dots (`.`) at either edge, including JSON Lines / WebSocket frames and the **Pretty JSON** tool, while preserving stored content and internal characters.
- **Encode/Decode tools** in the preview: Base64 / Base64Url / URL / Hex / Quoted-Printable, MD5, SAML, Pretty JSON, UTF16 and FILETIME decode, with one-click copy.
- **Click an entry to paste** it into the previously active window.
- **Ctrl+click a link in the history list** to open it in the default browser without pasting the entry. This works for HTTP and HTTPS links in plain text, HTML, and Markdown.
- **Paste the latest entry** directly into the active application with `Win + Shift + V`, without opening the history list. Supports text, rich text / Markdown, images, and files, uses the full entry and default rich/plain paste format, and ignores search filters and pinned display order.
- **Paste / Copy as Markdown or HTML**: from an entry's right-click menu, convert rich content to Markdown source or a Markdown entry to HTML, and either paste it into the active window or copy it to the clipboard. All conversions use the full stored entry, independent of the history list preview limit, including default Markdown copy/paste.
- System tray icon with a global hotkey to open the history window (default `Win + V`, customizable).
- A circular floating button at the bottom-right of the history window opens the same menu as the system tray without reserving a separate footer row.
- Independently customizable history and paste-latest hotkeys in Settings, with validation to prevent conflicting combinations.
- Edge-style dark/light themes, grouping tabs (All / Text / Image / Files / Pinned), live search/filtering as you type, pin, notes, and save-as-file.
- Configurable history size, paste/preview format, auto-save interval, export path, UI language, and theme.
- Single-instance, Per-Monitor DPI Aware, zero-latency popup.
- **Portable mode**: place an empty `portable` file next to the exe to store all data under `<exe dir>\data\`.
- **Built-in updates** use the configured proxy and automatically fall back to public release pages on GitHub API HTTP 403/429, avoiding shared-network rate limits without requiring a GitHub token.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for release notes.

## License

[MIT](LICENSE)
