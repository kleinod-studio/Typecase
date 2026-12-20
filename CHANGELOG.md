# Changelog

All notable changes to Typecase are listed here. Versions follow [semantic versioning](https://semver.org).

## 1.4.0 – 2026-12-20

Tables, comments and template fields, with a built-in letter after DIN 5008.

- Tables: Markdown tables line up their columns on screen as you type, without adding spaces to the text. Ctrl+Shift+T inserts one, Tab and Shift+Tab move from cell to cell (a new row starts after the last cell), and the context menu or the + buttons beside the table add and remove rows and columns. “Tidy Table” pads the cells in the file. In PDF, Word and web page exports, tables are set with lines across, as in books, and follow the alignment of the separator row.
- Comments: select a passage and press Ctrl+Alt+M to leave yourself a note. A comment folds into a pill, and a speech bubble in the margin shows where it is. Ctrl+Alt+Page Down and Ctrl+Alt+Page Up jump from one to the next, and the context menu removes one. Comments are stored in the `.md` file as CriticMarkup, left out of every export, or, with “Keep Comments”, kept in the margin of a Word document.
- Template fields: a template can name the fields it needs, for example sender, recipient and subject of a letter. Sheets that use it show them as input rows in the properties pane and store them in the front matter; the template places them on export, so the editor holds only the text. The template assistant can add fields, and the export dialog preselects the sheet's template.
- A new built-in template, Letter (DIN 5008), for business letters in window envelopes, with sender, recipient, place, date and subject as fields.
- The `typecase-template` Claude skill and the template guide explain fields.
- Besides files, a sheet can keep links to web pages as attachments, stored as Markdown links in its front matter and opened with a click. You can drag them in from the browser. The notes tab in the properties pane is now called “Context”.
- On Omarchy, the editor and the window take the colors of the desktop's current theme and follow it when it changes.
- After leaving the group view for a single sheet, the header showed 0 words; it shows the sheet's counts again.

## 1.3.0 – 2026-11-20

Icons and colors for sheets and groups in the library, a notice for missing images after an export, and an app icon that follows the Omarchy theme.

- Sheets and groups can have an icon and a color in the library: “Icon and Color…” in the context menu offers 28 icons and the nine libadwaita accent colors. A sheet keeps them in its front matter (`icon`, `color`), a group in its folder file, so they move along with it.
- On Omarchy, the app icon can follow the current theme like Omarchy's own icons, in the Papercraft and Arcade icon sets: `tools/omarchy-icon.sh install` sets it up, `remove` brings the normal icon back.
- After an export, a notice says how many images were not found, so a missing picture no longer goes unnoticed.
- In web pages and PDFs, a missing image or one without a description gets an empty alternative text, so screen readers skip it instead of reading out its file name.

## 1.2.1 – 2026-11-14

Bug fixes for narrow windows and exports with missing images, translated software center texts, and a check against the current GNOME platform.

- Software centers can show links for helping with translations and for contributing.
- The description in software centers and the entry in the app launcher are translated now, so Typecase appears in German there too and can be found by German search terms. Release notes stay in English.
- If an image's file is missing, PDF, Word and web page exports show its caption once, instead of its description and then the caption again.
- In a narrow window, an open properties pane now overlays the text like the library does, instead of making the window wider than the screen. The find bar fits into a window 360 pixels wide, as on a phone.
- Two deprecated GTK functions were replaced, for the context menu in the library and for images in the editor. Nothing changes in use.

## 1.2.0 – 2026-11-05

Images in the text, colored pills that tidy up the Markdown, footnotes, an outline, and a much stronger export.

- Links open in the browser with Ctrl+click, or from the context menu while the caret is in a link. Hovering over a link shows its address. Bare web addresses and addresses in angle brackets are styled as links too, and underscores in them no longer turn into italics.
- Footnotes: Ctrl+Alt+F or the new button in the formatting bar inserts a note right in the text (`^[note]`). Notes are set smaller and dimmed in the editor, PDF and Word exports put them at the bottom of their page; web pages collect them at the end. Classic `[^1]` footnotes are styled too.
- Outline: a new button in the header bar (or Ctrl+Shift+O) lists the headings of the sheet, indented by level, with the current one selected. Choosing one jumps there. In a group, it starts with the group's name and shows each subgroup, such as the parts of a novel, with the headings of its sheets below.
- PDFs are now laid out by WeasyPrint instead of being printed by WebKit. They look as before, with text at exactly the size the template sets (WebKit printed it slightly larger), and real pages make footnotes, page numbers and a table of contents possible.
- Export options for a table of contents and a cover page. The table of contents lists two levels of headings as links, with page numbers in PDFs; in Word files the page numbers appear once the table is updated. The cover page puts title, subtitle, author and date on a page of their own.
- Exporting a group with subgroups treats them as parts: each subgroup's name becomes a heading above its sheets, whose headings move one level down. Parts can run on, start on a new page, or get a title page of their own.
- The built-in template numbers its pages at the bottom centre, in PDF and Word. The cover stays without a number, and in PDFs so do the title pages of parts.
- Template assistant: under Preferences → Templates → New…, choose a starting point (plain text, manuscript, thesis, novel, report), adjust paper, margins, fonts and spacing, and the template is ready for PDF, Word and HTML. Templates made this way can be changed later.
- Images: the new button in the formatting bar (or Ctrl+Alt+I), dragging a file into the text, or pasting a screenshot puts an image into the sheet. The file becomes one of its attachments, and the image is shown in the editor. Its Markdown folds into a small pill and unfolds when the caret is on its line. A double-click on the image, its edit button, or the context menu sets its size, alignment, caption and alternative text. PDF, Word and web page exports follow these settings; a web page contains its images, so it stays a single file. Renaming or duplicating a sheet keeps its images linked, and a group's export finds the images of all its sheets.
- Pills bring order to the editor: images (yellow), links (blue) and footnotes (green) fold their Markdown into a small pill with an icon that shows their text, and unfold while the caret touches them. References like `[^1]` show what they stand for on hover. In focus mode, all pills stay gray.
- Focus mode centers the current line as soon as it starts, not only after the first key press.
- The keyword filter uses the icon theme's own tag icon where there is one, and an outline icon of its own otherwise, so it matches the other icons.

## 1.1.2 – 2026-11-01

- The keyword filter button shows its icon on every system. It used an icon that the default Adwaita theme lacks, so the button was empty unless another icon theme filled the gap. Thanks to Akash Mondal for reporting it ([#1](https://github.com/kleinod-studio/Typecase/issues/1)).

## 1.1.1 – 2026-10-31

- Wrapped lines of a list item line up with its text, instead of starting under the bullet or number. This works for nested items, numbers of any length and task boxes too.
- A window that is closed stops watching files at once.

## 1.1.0 – 2026-10-30

A first feature update.

- Card view for plotting: a switch in the header bar (or Ctrl+Alt+C) shows the sheets of a group as cards with title, status, keywords, notes and word count. Notes are edited right on the card, and dragging a card or pressing Alt+arrow keys changes the order of the sheets. Each group remembers whether it shows text or cards.
- A new sheet takes its first heading as its name as soon as you leave the heading line, but only while it is still called “Untitled”; renaming by hand works as before.

## 1.0.0 – 2026-10-27

The first stable version. Typecase is complete for everyday writing; the submission to Flathub follows.

- Fuller description for software centers, with the supported input devices and the smallest usable window size
- New screenshots of the editor, writing goals, focus mode and preferences, in light and dark style
- A manifest for Flathub that builds Typecase from a release tag

## 0.10.0 – 2026-10-25

### Library
- Your own order for sheets and groups: drag between rows, or Alt+Up and Alt+Down
- Duplicate sheets (with their attachments) and whole groups
- Group view: selecting a group shows all of its sheets one after another, directly editable; each sheet is still saved to its own file, subgroups are marked with their names, and the arrow keys move across sheets

### Writing
- Spell checking while you type, offline, in each sheet's language, with suggestions in the right-click menu; a button in the formatting bar and F7 switch it on and off, and focus mode has its own setting
- Notes per sheet, stored in the front matter, and attachments: copies of files that move along with the sheet
- Editor themes: Standard, Paper, Solarized, Calm and High Contrast, each with a light and a dark variant; focus mode can have its own theme, and the window takes on the theme's colors
- Import GtkSourceView style schemes as themes, or save a built-in one as a starting point ([guide](docs/themes.md))

### Export
- Export a whole group (subgroups included) as one document, with a title, optionally with every subgroup on a new page
- The export dialog says right away when PDF export is not possible (WebKitGTK missing outside the Flatpak)

### Fixes and details
- Dragging an entry in the library no longer leaves the pointer stuck on Wayland
- Screen readers: progress rings, group view sections and subgroup titles are announced properly
- The preferences gather editor, focus mode and themes on one "Writing" page

## 0.9.0 – 2026-10-25

First public release. Typecase is usable day to day; 1.0 will follow together with the release on Flathub (see the [roadmap](ROADMAP.md)).

### Library
- Any folder becomes your library; subfolders are groups, `.md` files are sheets
- Create, rename, move (also by drag and drop) and delete sheets and groups; deleted items go to the system trash
- Full-text search across the library
- Keywords on sheets and filtering by keyword
- Progress rings next to sheets with a writing goal

### Writing
- Live Markdown styling with dimmed syntax characters and highlighted code blocks
- Floating formatting bar and keyboard shortcuts for bold, italic, underline, headings, lists, quotes, links and code
- Lists continue on Enter; Tab and Shift+Tab indent and outdent list items
- Find and replace in the current sheet
- Word and character count; writing goals per sheet with a progress ring in the properties pane and a floating badge
- Optional underline caret

### Focus mode
- Full screen with only your text, with its own font settings
- Typewriter scrolling keeps the current line centered; surrounding paragraphs are dimmed

### Organize
- Sheet properties (title, subtitle, author, status, language, keywords) stored as YAML front matter, which stays hidden in the editor

### Export
- Export to PDF, Word (DOCX) and HTML through Pandoc (bundled in the Flatpak)
- Export templates as single `.typecase-template` files, imported in the preferences; a built-in "Text" template
- A [Claude skill](skills/typecase-template/) that builds templates from a description, and a [guide](docs/templates.md) for building them by hand

### Safety and privacy
- Autosave with atomic writes; changes made by other programs never overwrite unsaved input, and conflicts keep both versions
- No telemetry, no accounts, no network access

### Desktop
- GNOME-native interface with libadwaita, light and dark style, fully usable with the keyboard
- English and German user interface
