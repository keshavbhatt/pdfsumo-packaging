# Changelog

All notable changes to PDFsumo are listed here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the version numbers follow
[Semantic Versioning](https://semver.org/).

## [1.0.2] - 2026-12-25

PDFsumo now works with pictures the same way on every Linux system.

### Changed

- **JPEG pictures**: PDFsumo reads and saves them with its own copy of the library it uses,
  instead of the one the system happens to have.

## [1.0.1] - 2026-12-13

A tidier look in every tool, easier Chains, and a fix for bookmarks.

### Changed

- **Empty pages**: every tool opens on one empty page shaped like the list it becomes, with
  its buttons where they stay and your recent files under it.
- **Use these files in another tool** asks in a sheet over the results, with a search.
  Cancel keeps you on the results.
- **Chains**: Add a step opens a sheet with a search that fits a small window, every action
  has its own button, and Run says why it waits.

### Fixed

- **Bookmarks**: a bookmark that points to no page no longer stops the file from saving.
- **Chains**: New chain keeps the chain it makes, and a run starts once its files are read.
- Taking a damaged or locked file out of a one-file tool no longer leaves its card behind.
- **Redact**, **PDF/A** and **PDF to PowerPoint** no longer risk closing the app while they
  save.
- **Menus** open right under their button, the main menu included.
- **Every tool**: the title, the file's name and its details stand on one line, and the side
  panels fit a small window without cutting anything.
- **Page views** (Watermark, Page numbers, Header and footer, Redact, Sign, Crop): the page
  sits in the middle above the page bar, and one page bar looks the same everywhere.
- **Edit PDF**: the tabs and tools run across the top, and "Open another..." folds to its icon
  in a narrow window.
- **Organise**: the reason a button is grey fits on one line; in a small window the size slider
  gives way to its two buttons.
- **Page grids** fill their card, and Rotate and Remove blank pages wait while they read.
- **Inspect** shows every share of the file's size and wraps long font names.
- **Home**: a badge sits after the tool's name, and no description is cut.
- Notes in the panels carry their info mark throughout.

## [1.0.0] - 2026-12-13

The first version: PDF tools that work on your computer, without a connection.

### Added

- **Merge**: join PDFs into one, in the order you choose (drag the files, or move them with
  Alt+Up and Alt+Down), with page ranges for each file.
- **Split**: cut a PDF into parts of a few pages each, or at the pages you name.
- **Organise**: see every page and drag them into order, turn, delete, duplicate or reverse them,
  add pages from another PDF or a blank page, look at a page large with Space, and undo any step.
  What changed is listed under the pages, where you save.
- **Compress**: make PDFs smaller, from lossless to strong, or under a size you set.
- **Rotate**: turn pages left, right or upside down, on all pages or the ones you choose.
- **Images to PDF**: put JPG, PNG and other pictures into one PDF or one each.
- **Protect**: add a password to open PDFs, with AES-256, and choose whether people may print,
  copy or change them.
- **Extract pages** and **Delete pages**: pick pages on a grid or type them; bookmarks and form
  fields of the pages kept stay with them.
- **PDF to images**: pages as JPG, PNG or WebP at the resolution you choose, in a folder or a
  zip file.
- **PDF to text**: all the text in reading order, or with columns kept side by side, with page
  breaks.
- **Metadata**: see and change the title, author, subject, keywords and dates of one file or
  many at once, or remove them all.
- **Page numbers**: number the pages top or bottom, left, centre or right, in the style you
  pick ("Page 1 of 12", "- 1 -", roman or your own), from any page and starting at any number,
  mirrored for printed books, with the page shown as it will look.
- **Header and footer**: text at the top and bottom of the pages in six places, with the page
  number, the date, the file name or the author filled in, and a warning when it would cover
  the page's text.
- **Watermark**: stamp text or a logo on the pages, at any size, opacity and angle, in one of
  nine places or repeated across the page, over the text or behind it, on all, odd, even or
  chosen pages, with the page shown as it will look.
- **Flatten**: make form answers, comments and highlights, and layers part of the page, each by
  choice; sticky notes become small boxes with their text, only the layers shown now are kept,
  and a signed file says so before it runs.
- **Crop**: cut the margins by dragging a box on the page or typing them, or let the margins be
  found from the content; the same box for all pages, mirrored for odd and even pages of a
  scanned book, or one page only.
- **Repair**: rebuild a damaged PDF and save every page that can be read, including files cut
  off at the end; pages that still fail can be saved as pictures.
- **Unlock**: take the password and the limits on printing and copying off PDFs you can open.
- **Redact**: find names, numbers and words, or email addresses and phone numbers, and draw
  areas on the page; every mark is listed with the words around it to keep any that should
  stay. What is marked is removed from the file, not covered, and the saved copy is read again
  to check that no marked text remains.
- **Clean before sharing**: see what the files carry besides their pages (author and program,
  comments, attached files, hidden text and layers, scripts, links, form fields), with counts and
  examples, and remove what is ticked; each new file is checked again afterwards.
- **Inspect**: everything about a PDF on one page: pages and sizes, fonts and whether they are
  embedded, pictures and their resolution, password and permissions, the program that made it;
  why the file is the size it is, what would help, Open in Compress, and Copy report.
- **Bookmarks**: edit the contents as a tree: add, rename, drag, nest with Tab, and point each
  bookmark at the page shown beside it; or make the tree from the headings or the page labels.
- **Fill form**: type into the form's own fields on the page, with every field listed beside it
  and the required ones still empty marked; Next empty field, Tab between fields, flatten when
  saving. Add fields turns any PDF into a form: drag text boxes, checkboxes and dropdowns onto the
  page.
- **Sign**: draw a signature, type it in one of six handwriting styles, or take it or a company
  stamp from a photo (the paper is taken out); or make a stamp from twelve ready-made ones
  (Approved, Paid, Received, Confidential and more) or your own words, in red, green, blue or
  grey, with the day of signing and a name under it. Keep as many as you like, each under its
  own name, rename or remove them; Sign opens with the one you used last. Place it on the page:
  drag to move, the handles to size it, the arrow keys to nudge it. On this page, on every page
  in the same place, or on the pages listed, and every page that will carry it is marked; the
  date under it and initials on the other pages if wanted. Zoom in to place it precisely.
- **Certificate signing**: sign with a digital ID (.p12 or .pfx) that anyone can check. The
  password opens it on this computer and is not kept; the card says whose it is and until when
  it is valid. Place the visible box like a signature, or sign without one; the new file is
  checked straight away. Its tile sits next to Sign, and Sign links to it.
- **Edit PDF**: change the PDF's own words in
  place, in its own font when it has the letters, or find and replace them across the file; add
  text, ticks and crosses, pictures, rectangles, ellipses, lines and arrows, freehand drawing,
  highlights, underlines, strike-outs, sticky notes, comments and whiteout, on one page or many.
- **Chains and watch folders**: run several tools one after the other on the same files, each
  working on what the one before it made, and watch a folder so new files are done as they
  arrive; on the command line with `pdfsumo --chain-file steps.json` or a saved chain by name
  with `--chain`.
- **Viewer**: read a PDF with its pages at the side, scroll through them as one column, zoom,
  and find words with the next and
  previous match lit on the page. It opens where you left off, and takes you to any tool with the
  file in one click. A PDF opened from the file manager opens here; Read a PDF on the home page
  too.
- Drop files anywhere in the window to start; recent runs can run again with the same files.
- A tool opened before any file shows where to drop or open files, with the last files used with that
  tool one click away; its options can be set first.
- Every grid of pages or pictures has the same Select all, with Odd and Even on pages.
- Opening another file asks first when the changes to the one open are not saved: keep working,
  discard them, or save and then open.
- A file with a certificate signature is pointed out before a tool makes a changed copy of it, and
  in the results: the copy cannot keep the signature valid, while the original keeps it.
- A locked or damaged file says so the same way in every tool, with its password field or a way
  to repair it; Compare says it as soon as the first version is added.
- Every tool also runs from the command line: `pdfsumo --list-tools`.
- Light and dark themes, or the same as the desktop, and a size of text and controls from 100 to
  150 percent, in Settings under Appearance.
