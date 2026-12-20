# Roadmap

Typecase is a hobby project without commercial intent. It grows in phases, and each phase has to be solid before the next one starts. This page shows what is done, what is planned, and what Typecase deliberately will not do.

## Principles

These apply to every feature:

- **Your text is never lost.** Saves are atomic, and changes made by other programs never overwrite unsaved input.
- **Plain files.** Texts are ordinary `.md` files in a folder you choose. There is no database and no proprietary format, and everything stays readable without Typecase.
- **Private.** No telemetry, no accounts, no network access.
- **GNOME-native.** Typecase uses standard libadwaita widgets and patterns, and builds its own widgets only where no standard exists.
- **Accessible.** Everything works with the keyboard, the UI is translatable (English and German today), and screen readers are supported through GTK.

## Phase 1: Minimal usable app ✅

- [x] Main window with a library sidebar and an editor
- [x] Choose a library folder; subfolders are groups, `.md` files are sheets
- [x] Create, rename and delete sheets and groups (deleting uses the system trash)
- [x] Autosave, undo and redo
- [x] Light and dark style follow the system
- [x] Word and character count
- [x] Restore the last sheet and the window size on restart
- [x] Detect external changes without ever overwriting unsaved input
- [x] Common keyboard shortcuts

## Phase 2: Comfort ✅

- [x] Live Markdown styling in the editor, with dimmed syntax characters and highlighted code blocks
- [x] Focus mode: full screen with a centered text column, separate font settings, typewriter scrolling and dimmed surroundings
- [x] Full-text search across the library
- [x] Find and replace in the current sheet
- [x] Configurable font, size, line width and spacing
- [x] Move sheets and groups by drag and drop

## Phase 3: Organizing and publishing ✅

- [x] Writing goals per sheet (word count) with progress rings
- [x] Keywords on sheets and filtering by keyword
- [x] Sheet properties (title, subtitle, author, status, language) in YAML front matter, edited in a side pane
- [x] Formatting bar and shortcuts, so you can format without knowing Markdown syntax
- [x] Export to PDF, DOCX and HTML via Pandoc
- [x] Export templates as single `.typecase-template` files, imported in the preferences, with a [Claude skill](skills/typecase-template/) that builds them from a description
- [x] Template placeholders (title, author, date, any front-matter field)
- [x] Duplicate sheets (with their attachments) and whole groups
- [x] Combine the sheets of a group (subgroups included) into one text and export it, optionally with every subgroup on a new page
- [x] Group view: select a group to read and edit all of its sheets as one continuous text, while each sheet is still saved to its own file
- [x] Notes per sheet (in the front matter) and attachments (copies of files that move along with the sheet), in the properties pane
- [x] Editor themes with a light and a dark variant (Standard, Paper, Solarized, Calm, High Contrast), a separate theme for focus mode, and importing GtkSourceView style schemes

## Next

- [x] Manual ordering of sheets and groups (drag between rows, or Alt+Up and Alt+Down)
- [x] Spell checking while you type, offline, in the sheet's language; switched on and off with one click or F7, with its own setting for focus mode
- [x] English version of the template guide
- [x] Testing on Ubuntu and Fedora 44 (GNOME)
- [ ] Testing on Linux Mint (Cinnamon) and KDE Plasma
- [x] Screenshots and a first public release (0.9.0)
- [x] Version 1.0
- [ ] Publishing on Flathub
- [x] A project website with documentation and downloads: [kleinod.studio/typecase](https://kleinod.studio/typecase/)

## Later

Ideas for after 1.0:

- [x] A new sheet takes its first heading as its name (once, while it is still “Untitled”)
- [x] Card view for plotting: a group shows the notes of its sheets as cards, edited in place; dragging a card (or Alt+arrow keys) changes the order of the sheets
- [x] Clickable links: Ctrl+click (or the context menu) opens a link in the browser, and hovering shows its address; bare web addresses are recognized too
- [x] Links as attachments: besides files, a sheet can keep links to web pages (stored as Markdown links in its front matter), opened in the browser with a click, added by dragging them from the browser
- [x] Outline: the headings of a sheet, or of a whole group with its subgroups, in a list to jump to (Ctrl+Shift+O)
- [x] Table of contents, cover page and parts in the export: a table of contents from the headings (with page numbers in the PDF), a cover page, and the subgroups of a group as parts with their own heading or title page; PDFs get page numbers
- [ ] Bibliography: manage your sources (books, articles, web pages) in the library, or bring them in from a BibTeX or CSL JSON file, for example exported from Zotero; cite them in the text and get a list of references in the export, in a citation style of your choice
- [ ] Quote collection: keep quotes with their author, source and keywords as plain Markdown in the library, find them by search or keyword while writing, and insert one as a block quote with its source
- [x] Comments: select a passage and attach a comment to it, for notes to yourself while revising; comments stay in the sheet's plain `.md` file (as CriticMarkup) and are left out of the export, or kept in the margin of a Word document
- [x] Footnotes: written right in the text (`^[note]`), inserted with Ctrl+Alt+F or the formatting bar, styled in the editor and placed at the page bottom in PDF and Word exports
- [ ] Touch support for tablets, convertible laptops and Linux phones: test and refine dragging, context menus and text selection by touch, then list Typecase as adaptive in software centers ([testers wanted](https://github.com/kleinod-studio/Typecase/issues/4))
- [x] Template assistant: create an export template for PDF, Word and HTML from a starting point and a few settings, and change it later, without files or AI
- [x] Template fields: a template names the fields it needs (for a letter: sender, recipient, subject), and the properties pane shows them as input rows for sheets that use it; they are saved in the front matter and placed by the template on export, so the editor holds only the text. Fields can be added in the template assistant, and a built-in letter template follows DIN 5008 ([share your ideas](https://github.com/kleinod-studio/Typecase/issues/3))
- [ ] Preview of the export: a view beside the editor, shown and hidden with a button, that renders the text with the selected template, so you see what the PDF or Word document will look like before exporting
- [ ] Links between sheets: link from one sheet to another as a plain Markdown link and jump there with Ctrl+click, also after renaming or moving
- [ ] Import single Markdown files: open a `.md` file from anywhere, or drag it into the library, and it is copied in as a sheet
- [x] Custom icons and colors for sheets and groups in the library, chosen from the GNOME icons and the libadwaita accent colors
- [x] An Omarchy editor theme: on [Omarchy](https://omarchy.org/), the editor and window take the colors of the desktop's current theme and follow it when it changes
- [ ] Group templates that set up a writing space in one step (for example a novel with groups for manuscript, characters, places and research)
- [x] Images in the text: inserted as attachments, shown in the editor, with size, alignment, caption and alternative text that the export follows
- [x] Pills in the editor: images, links and footnotes fold their Markdown into a small colored pill with an icon, and unfold while the caret touches them
- [x] Markdown tables: columns line up on screen as you type, inserted with Ctrl+Shift+T, Tab moves between cells, rows and columns are added and removed from the context menu or the + buttons, and the export sets them with lines across, as in books
- [ ] Math formulas (LaTeX notation), shown in the editor and in the export
- [ ] Export as EPUB for e-readers, optionally straight into the library of [Endpaper](https://github.com/kleinod-studio/Endpaper)
- [ ] Import from PDF: the text and pictures of a PDF with a text layer become a sheet with attachments, guessing paragraphs, headings and footnotes; tidy it up, then export it again, for example as EPUB for Endpaper. PDFs with copy protection stay out
- [ ] Tagged PDFs: exported PDFs carry their structure and the alternative text of images, so that screen readers can read them well
- [ ] Optional grammar checking with LanguageTool, running locally on your computer; installed only if you ask for it in the preferences, as a separate third-party component
- [ ] Publish texts to WordPress and other platforms (opt-in: only this feature would connect to the internet, and only when you publish)

## Non-goals

Typecase stays a local writing place. Anything that needs an account, a server or a file format of its own is out of scope:

- No built-in cloud sync and no user accounts. Sync the folder with Nextcloud, Syncthing or similar instead.
- No real-time collaboration.
- No desktop publishing or page layout like a word processor; Markdown stays the format.
- No separate mobile app for Android or iOS.
- No plugin interface.
- No proprietary file format.

## Quality targets

- Starts in under two seconds.
- A library with 1,000 sheets stays fluid.
- Sheets of up to 50,000 words show no noticeable typing delay.
