# Base IDE

A lightweight, extensible PyQt6 IDE skeleton for building language-specific editors on top of a shared shell.

## Features
- Top menu bar (File, Edit, View, Theme, Help)
- Toolbar
- Left file browser with bookmarks (shown by folder name, not full path; right-click to remove) and a right-click New File/New Folder/Rename/Delete menu on the tree
- Tabbed editor area with line numbers, current-line highlight, and a syntax-highlighting hook
- Full Edit menu: Undo, Redo, Cut, Copy, Paste, Find/Replace (Ctrl+F), Indent/Dedent Selection,
  Comment Selection, and Preferences (Ctrl+,) for editor, console, and theme settings
- Console/terminal panel, clearly labeled, with an input line wired to the active language provider
- Status bar with cursor position
- Generic open/save workflow with error dialogs on failure
- Documentation pane (View → Toggle Documentation) for reference docs staged in `docs/`, and 16 built-in themes (Theme menu or Preferences → Theme)
- Window size, splitter layout, and theme persisted across restarts

## Run
```bash
cd /home/chuck/Dropbox/Programming/Languages_and_Code/Programming_Projects/Programming_Tools/IDES/Base_IDE
./run.sh
```
`run.sh` creates `venv/` and installs requirements automatically (via
`setup.sh`) on first run, then launches the app. Run `./setup.sh` directly
if you just want to (re)provision the environment without launching.

## Build a standalone binary
```bash
source venv/bin/activate
python build.py
```
Produces a self-contained app in `dist/<APP_NAME>/` via PyInstaller. When
forking this skeleton for a language IDE, update `APP_NAME` in `build.py`
and add `--add-data` entries for any icon/banner assets the fork bundles
(see LUNA/build.py for a worked example).

## Adding a language
Everything language-specific goes through `app/language.py`'s `LanguageProvider`
interface. To add a language:

1. Subclass `LanguageProvider` (see `PlainTextLanguageProvider` for the default, inert example):
   - `name` — display name shown as the editor's language label.
   - `file_extensions` — extensions this provider should be associated with.
   - `create_highlighter(document, syntax_colors)` — return a `QSyntaxHighlighter`.
     Subclass `RuleBasedHighlighter` in `app/syntax.py` for a quick regex-rule
     highlighter driven by the active theme's colors, or write your own.
   - `run(source, terminal)` — execute the active editor's contents (e.g. shell
     out to a compiler/interpreter) and write output via `terminal.write(...)`.
   - `handle_input(text, terminal)` — optional; handle a line typed into the
     console's input field (e.g. forward to a running REPL's stdin).
   - `create_toolbar_widget(parent)` — optional; return a `QWidget` appended to
     the toolbar (e.g. a runtime/backend picker when a language supports more
     than one interpreter or compiler — see BLADE/app/basic_language.py).
2. In `app/main_window.py`, replace `self.language_provider = PlainTextLanguageProvider()`
   with an instance of your subclass.

No other files need to change — the editor, terminal, and menus already call
through `self.language_provider` for execution, input handling, and highlighting.

`setup.sh` and `run.sh` need no changes when forking. In `build.py`, update
`APP_NAME` and add `--add-data` entries for any bundled icon/banner assets.

## Themes
UI themes are data, not code: each theme is a JSON file in `themes/`, loaded by
`app/themes.py` into a `UITheme` dataclass at startup. The Theme menu and the
Preferences dialog's Theme tab are both populated from whatever themes were
found — no code changes needed to add one.

To add a theme, drop a new `<slug>.json` file into `themes/` (see any existing
file for the full field list: background/foreground/panel/editor/terminal/
scrollbar/button/input colors plus a nested `"syntax"` object). Any field you
omit falls back to the built-in Dark theme's value, so a minimal file only
needs the handful of colors you actually want to change. The filename stem
(lowercased, `_` for spaces) becomes the theme's internal slug and its menu
label.

Users (or a future "Save as new theme" feature) can also drop theme files into
`~/.config/<app>_ide/themes/` — loaded after the bundled set, so a user file
with the same stem overrides the bundled theme of that name, and any other
stem adds a new one. When forking this skeleton, update `build.py`'s
`--add-data` entry (`themes{sep}themes`) only if you rename the folder.

## Documentation pane
A tabbed, "DOCUMENTATION"-labeled reader lives at the far right of the
window — its own top-level, always-full-height column (a sibling of the
file browser and the editor/console area, not nested inside either),
independently resizable and toggled from **View → Toggle Documentation**.

It loads every plain text (`.txt`), Markdown (`.md`/`.markdown`), or HTML
(`.html`/`.htm`) file already staged in `docs/` automatically the first
time it's shown, so there's nothing to hunt for. Double-clicking a specific
one in the file browser opens (or focuses) just that tab instead of the
normal editor; files outside `docs/`, or with an unsupported extension,
still open as ordinary editor tabs. If `docs/` is empty, a dialog says so
instead of opening a blank panel. See `app/doc_panel.py`'s `DocPanel`.

## Full List of IDEs (and Languages) built with BASE:

- **APPLE** (APL), **ASSEMBLE** (ASSEMBLY)
- **BANTER** (SMALLTALK), **BLADE** (BASIC), **BLAZE** (PASCAL), **BLISS** (EUPHORIA)
- **CAPSULE** (MODULA-2), **CLASP** (LOGO), **CLJDE** (CLOJURE), **CONS JOB** (SCHEME)
- **FABLE** (FORTH), **FORTE** (FORTRAN)
- **GEM** (RUBY), **GLOAT** (C)
- **HOPPER** (COBOL)
- **JOT** (HTML/CSS/JS/JSON/XML/MARKDOWN)
- **LITHP** (LISP), **LOVELACE** (ADA), **LUNA** (LUA)
- **PROOF** (PROLOG)
- **SQUEAL** (SQL), **STITCH** (FRANKIE)

## License
MIT — see [LICENSE](LICENSE).
