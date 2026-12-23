# Typecase

A calm, native Markdown writing app for Linux. Built with GTK 4, libadwaita and Python.

Your texts stay plain `.md` files in a folder of your choice: no database, no proprietary format, no account, no network access. Sync the folder with Nextcloud or Syncthing if you like.

> **Status:** 1.4.0. Typecase is stable for everyday writing; a release on Flathub is planned for later. See the [roadmap](ROADMAP.md) for what is done and what comes next, and the [changelog](CHANGELOG.md) for releases.

## Features

- **Library**: any folder becomes your library; subfolders are groups. Create, rename, duplicate, move (also by drag and drop) and delete sheets and groups, and sort them in your own order. Deleted items go to the system trash.
- **Group view**: select a group to read and edit all of its sheets as one continuous text; each sheet is still saved to its own file.
- **Your text is safe**: autosave with atomic writes. If another program or a sync tool changes a file, Typecase notices and never overwrites your unsaved text. On a conflict, both versions are kept.
- **Writing**: Markdown is styled as you type and code blocks are highlighted. Lists continue on Enter, and you can find and replace in a sheet.
- **Spell checking**: offline, in each sheet's language, with suggestions in the right-click menu; F7 or one click switches it on and off.
- **Formatting without syntax**: a floating formatting bar and keyboard shortcuts for bold, italic, headings, lists, links and more.
- **Images**: insert them with a button, by dragging or by pasting. They are shown in the editor, stored as attachments of the sheet, and have a size, an alignment, a caption and an alternative text.
- **Links and footnotes**: links open with Ctrl+click, and footnotes are written right in the text.
- **Tables**: Markdown tables line up their columns on screen as you type, without adding spaces to the text. Ctrl+Shift+T inserts one, Tab moves from cell to cell and adds a row at the end, and the context menu or the + buttons beside the table add and remove rows and columns. The export gives them a quiet look with lines across.
- **Comments**: select a passage and press Ctrl+Alt+M to leave yourself a note while revising. Comments fold into a pill, a speech bubble in the margin shows where they are, and Ctrl+Alt+Page Down jumps from one to the next. They are stored in the `.md` file as [CriticMarkup](https://github.com/CriticMarkup/CriticMarkup-toolkit), left out of the export, and can be kept in the margin of a Word document.
- **Pills**: images, links, footnotes and comments fold their Markdown into a small colored pill and unfold while the caret touches them, so the text stays easy to read.
- **Outline**: the headings of a sheet, or of a whole group with its subgroups, in a list to jump to (Ctrl+Shift+O).
- **Organize**: give sheets and groups an icon and a color, search the whole library, add keywords and filter by them, and edit sheet properties (title, author, status, language). Properties are stored as YAML front matter, which stays hidden in the editor.
- **Notes and attachments**: free notes per sheet (stored in the front matter), attached files and links to web pages, which move along with the sheet. Drag a file or a link from your browser onto the properties pane to attach it.
- **Writing goals**: set a word goal per sheet. Progress rings show how far you are, in the properties pane, in the library and as a small floating badge.
- **Focus mode**: full screen with only your text. Typewriter scrolling keeps the current line centered and the other paragraphs are dimmed. Focus mode can have its own font settings and theme.
- **Export**: PDF, Word (DOCX) and HTML via Pandoc, with optional table of contents and cover page, footnotes on their page and page numbers. A group can be exported as one document, with its subgroups as parts.
- **Export templates**: the template assistant creates a template from a starting point and a few settings. Templates can also be built by hand as single `.typecase-template` files ([how templates work](docs/templates.md)).
- **Editor themes**: Standard, Paper, Solarized, Calm and High Contrast, each with a light and a dark variant; the whole window takes on the theme's colors. Themes are GtkSourceView style schemes, so you can import your own ([how themes work](docs/themes.md)).
- **GNOME-native**: libadwaita look, light and dark style, fully usable with the keyboard. The UI is in English and German.

## Install

Typecase comes as a Flatpak, a format that runs on almost every Linux distribution.

### First time with Flatpak?

Fedora and Linux Mint come with Flatpak and Flathub already set up; you can skip this step. On Ubuntu, set it up once in a terminal:

```bash
sudo apt install flatpak
sudo apt install gnome-software-plugin-flatpak
sudo flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
```

The first command installs Flatpak (on other distributions, use their package manager, see [flatpak.org/setup](https://flatpak.org/setup/)); the second lets the Software app install Flatpak files; the third adds Flathub, where the GNOME runtime that Typecase needs comes from. Restart your computer afterwards, so that Flatpak apps appear in your app launcher. There is a [video](https://kleinod.studio/typecase/videos/#prepare-flatpak) of these steps.

### Install Typecase

Download the Flatpak bundle for your computer from the [latest release](https://github.com/kleinod-studio/Typecase/releases/latest) (most PCs: `x86_64`, ARM machines: `aarch64`) and double-click it: the Software app installs it. Or in a terminal:

```bash
sudo flatpak install ~/Downloads/Typecase-1.4.0-x86_64.flatpak
```

Bundles don't update by themselves; install the next release the same way. A release on Flathub is planned for later. There is a [video](https://kleinod.studio/typecase/videos/#install-typecase) of this too.

### Arch Linux and derivatives (without Flatpak)

On Arch, CachyOS and similar systems, Typecase can be built as a regular package that uses your system's libraries and takes little space. The package recipe is [`packaging/arch/PKGBUILD`](packaging/arch/PKGBUILD). Pandoc is no longer in Arch's official repositories, so install `pandoc-bin` from the AUR first (for example with `yay -S pandoc-bin`); `python-weasyprint` and the other dependencies come from the official repositories.

```bash
git clone https://github.com/kleinod-studio/Typecase.git
cd Typecase/packaging/arch
makepkg -si
```

An AUR package is planned, as soon as new AUR accounts can be registered again. Packages for Debian are on the list after that.

### Spell checking dictionaries

In the Flatpak, the dictionaries come from the GNOME runtime’s language packs, which Flatpak installs only for the languages it is set up for, usually your system's language. For more languages, add them (here German and English) and update:

```bash
sudo flatpak config --set languages "de;en"
sudo flatpak update
```

If you installed Typecase with `--user`, keep using `--user` without `sudo`: `flatpak config --user --set languages "de;en"` and `flatpak update --user`.

Outside the Flatpak, install Hunspell dictionaries from your distribution, for example `hunspell-de` and `hunspell-en_us`.

### Icon in Omarchy's theme colors

On [Omarchy](https://omarchy.org), Typecase's icon can follow the current theme like Omarchy's own app icons, in the Papercraft and Arcade icon sets. In a copy of this repository, run:

```bash
tools/omarchy-icon.sh install
```

The script puts two icon templates into `~/.config/omarchy/icons/`, and from then on Omarchy redraws the icon on every theme switch. The app itself doesn't change, and its About dialog keeps the normal icon. To go back to the normal icon everywhere, run `tools/omarchy-icon.sh remove`. Without Omarchy, the script changes nothing.

## Install from source (Flatpak)

You need `flatpak-builder` and the GNOME 51 runtime:

```bash
flatpak install flathub org.gnome.Platform//51 org.gnome.Sdk//51
```

Build and install for your user. Run the same command again later to update to the current state of the source tree:

```bash
flatpak-builder --user --install --force-clean build-dir studio.kleinod.Typecase.yml
flatpak run studio.kleinod.Typecase
```

The Flatpak includes Pandoc, so export works out of the box.

## Development

Requirements: Python 3, PyGObject, GTK 4, libadwaita and GtkSourceView 5. Export also needs Pandoc, PDF export needs WeasyPrint, and spell checking needs libspelling with Hunspell dictionaries (all included in the Flatpak).

Run Typecase from the source tree without building:

```bash
./run-dev.sh
```

If WeasyPrint is not installed system-wide, put it into a local virtual environment that still sees the system's PyGObject; `run-dev.sh` uses it automatically:

```bash
python3 -m venv --system-site-packages .venv
.venv/bin/python -m pip install weasyprint
```

Tests:

```bash
python3 -m unittest discover -s tests   # logic
python3 tests/gui_smoke.py              # drives the real UI, needs a desktop session
```

The UI test uses its own temporary library and configuration and never touches your data. To run it against the installed Flatpak:

```bash
flatpak run --env=TYPECASE_CODE=/app/share/typecase --env=LANGUAGE=en --command=python3 studio.kleinod.Typecase tests/gui_smoke.py
```

Project layout:

- `src/typecase/`: the application (Python package)
- `data/`: desktop file, AppStream metainfo, icon
- `po/`: translations (gettext, English source strings)
- `skills/typecase-template/`: a Claude skill that builds export templates from a description; `python3 skills/package.py skills/typecase-template` packs it into `dist/typecase-template.skill`
- `tools/video/`: explainer videos that play a script in the real app, record it and add an English narration (Kokoro, a speech synthesizer that runs locally) with English and German subtitles; `python3 tools/video/icons-and-colors.py` writes `dist/videos/icons-and-colors/`; `python3 tools/video/tour.py MUSIC.mp3` makes a short tour without narration, cut to a piece of music (not included)
- `docs/`: the template guide (`templates.md`; German: `vorlagen.md`) and the theme guide (`themes.md`)

## Translations

Typecase is available in English and German, and translations into other languages are very welcome. You don't need to know how to program: [CONTRIBUTING.md](CONTRIBUTING.md) explains how it works.

## Contributing

Translations, bug reports, ideas and code are all welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) and the [code of conduct](CODE_OF_CONDUCT.md). For security problems, see the [security policy](SECURITY.md), and for barriers, the [accessibility statement](ACCESSIBILITY.md).

## How Typecase is made

Typecase is developed with the help of AI. I decide what the app does and how it looks, and I try out every change myself. The code is written with [Claude Code](https://claude.com/claude-code), an AI coding assistant by Anthropic, and every change has to pass the automated tests before it is committed.

The AI is only used to build Typecase. The app itself has no AI features and never sends your texts anywhere. The optional [Claude skill](skills/typecase-template/) for export templates runs in Claude, not in the app, and only if you choose to use it.

## Privacy

Typecase has no telemetry and makes no network connections. The Flatpak has no network permission.

## License

Copyright © 2026 Sascha Wübbena ([kleinod.studio](https://kleinod.studio)).

Typecase is free software, licensed under the GNU General Public License, version 3 or later (GPL-3.0-or-later). See [LICENSE](LICENSE).

The Flatpak bundles [Pandoc](https://pandoc.org) (GPL-2.0-or-later) for exporting.
