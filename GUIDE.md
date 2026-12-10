# PDFsumo guide

## Getting started

### The home screen

PDFsumo opens on all its tools, in six groups: Organise, Optimise, Convert, Secure, Fill, sign
and stamp, and Review. Type in the search box at the top (Ctrl+K) to find a tool by what you
want to do: "merge", "smaller", "password". Right-click a tool to pin it to the top. Recent runs
are listed too: **Run again** opens the tool with the same files and options.

### Picking a tool and adding files

- **Drop files anywhere in the window.** Dropped on the home screen, PDFsumo suggests the tools
  that fit them (join them, make them smaller, cut into parts, turn pages upright, put pictures
  into a PDF), with every other tool one click away.
- **Open a tool first** and it shows where to drop or open files, with the last files used with
  that tool one click away. **Add files** (Ctrl+O) and **Add folder** work too; a folder adds
  every file in it the tool can read. You can set the options before adding files.
- Tools that work on many files apply the same options to each. Where the order matters, as in
  Merge, drag the files to change it.
- A file locked with a password asks for it in place. The password is used while PDFsumo is
  open and never stored. A damaged file offers to open it in Repair.

Options with good defaults are shown first; the rest are under **More options**.

### Running a tool and where results are saved

Press the tool's button, or Ctrl+Enter. A long run shows its progress and can be paused. When it
finishes, each result has **Open** and **Show in folder**, and you can send the new files on to
another tool, or run the same files again with a changed option.

PDFsumo never writes over the files you open: each tool makes new files. By default they are
saved next to the originals, named after them (for example `report-compressed.pdf`). The tool
page shows where the file will go, and Settings, General, **Save new files** can send every
result to one folder instead. When a name is taken, a number is added, unless you choose
**Replace** in Settings.

A file with a certificate signature is pointed out before a tool changes it: the new copy
cannot keep the signature valid, while the original keeps it.

## Organise

- **Merge** joins PDFs into one, in the order you set, with page ranges for each file. **One
  after another** puts each file's pages in turn; **Alternate pages** mixes two files page by
  page, for double-sided scans, with **Read the second file backwards** (on by default) and
  **Repeat the shorter file's last page**. Also: a bookmark for each file, keep links and form
  fields, and a blank page after a file with an odd number of pages, so each file starts on a
  new sheet when printed on both sides.
- **Split** cuts a PDF into parts: **By ranges** (the pages of each part, a comma between parts,
  `41-` runs to the end), **Every N pages**, **By size** (each part under a size, for email
  limits; a page is never cut), **By bookmarks** (chapters, or chapters and sections, named
  after their bookmarks), or **Where a text appears**, with only near the top of the page and
  match case. The parts go in a new folder named after the file unless you turn that off.
- **Organise** shows every page. Drag them into order, turn, delete, duplicate or reverse them,
  insert pages from another PDF or a blank page, and look at a page large with Space. Every
  step can be undone, and what changed is listed beside the pages, where you save.
- **Extract pages** and **Delete pages**: pick pages on a grid or type them. Extract makes one
  PDF with the pages, or one PDF per page. Bookmarks and form fields of the pages kept stay
  with them.
- **Rotate** turns pages left, right or upside down. Which pages: **Sideways pages** (found from
  the direction of the text or lines), all pages, odd or even pages, or chosen pages.
- **Crop** cuts the margins: drag a box on the page or type the top, bottom, left and right
  margins in millimetres, or let **Find the margins** find them from the content. Apply the same
  box to all pages, to odd and even pages separately (for a scanned book), or to one page only.
- **Remove blank pages** finds pages with less ink than you set (a share of the page), ignores
  specks and the scanner's edge, and can keep a blank page that is the back of a printed page.
  The pages found are listed; type pages to remove other ones.
- **N-up and booklet** puts 2 pages per sheet (side by side, on a landscape sheet), 4 per sheet,
  or makes a booklet to print on both sides and fold in the middle, on A4, A3 or Letter, with an
  optional thin line between pages. Pages are scaled to fit; nothing is cut.

## Optimise

- **Compress** makes PDFs smaller. **Pick a level**: Lossless (same quality; only removes
  waste), Balanced or Strong. Or **Under a size**: each file under the size you set. Before you
  start, each level shows about how much smaller it will make the files. More options: image
  quality (chosen for each image, high, medium or low), keep print colours (CMYK and spot
  colours, for a print shop), remove hidden details (title, author, dates, the program that made
  it, page thumbnails). The original is kept if the result is not smaller.
- **OCR** makes scanned PDFs searchable. The pages look exactly the same; text you can search,
  select and copy is added under each page. Pick every language the pages use (fewer is faster).
  English comes with PDFsumo; other languages are a download, checked before use, or a
  `.traineddata` file you already have. Pages that already have text are skipped, sideways
  pages are turned upright, and **Straighten tilted scans** is there when you want it (it changes
  how the pages look). The result is a searchable PDF, or a PDF and a text file.
- **Repair** rebuilds a damaged PDF and saves every page that can be read, including files cut
  off at the end. Pages that still fail can be rebuilt as pictures.
- **Flatten** makes form fields, comments and highlights, and layers part of the page, each by
  choice.
- **Greyscale** turns pages into shades of grey, with text and lines in pure black (crisper when
  printed) unless you turn that off.
- **Rasterise** turns pages into pictures at 150 or 300 dpi, in colour or grey, with a picture
  quality. **Keep the text searchable** runs OCR on the pictures, in the languages you pick.

## Convert

- **Images to PDF** reads JPG, PNG, HEIC, WebP, TIFF, BMP and GIF.
  - **Images**: each picture as a page. Page size like the image, A4, Letter, or A3, A5 or
    Legal; the image fitted, filling the page, or at its actual size; no, small or large
    margins; pages turned to match each image. One PDF for all, or one PDF per image. More
    options: resolution for images that do not give their own, JPG quality, and shrinking very
    large photos.
  - **Scan to PDF**: photos of paper, straightened and cut to the paper, in colour, grey or
    black and white (the smallest, for text), with **Make text clearer** to even out shadows and
    paper colour. Page size A4, Letter or like the paper, 150, 300 or 600 dpi, in the order the
    photos were taken, by name, or as added.
- **PDF to images**: JPG, PNG or WebP, at the resolution you choose, all pages or chosen ones,
  in a folder or a zip file per PDF. Names follow a pattern (`{name}-p{page}` by default), with
  page numbers padded so they sort.
- **PDF to text**: **Markdown** (headings, paragraphs, bold and italic, lists, and tables as
  Markdown tables, with optional rules between pages and the pictures saved alongside) or
  **Plain text**, in reading order or with columns kept side by side, with page breaks.
- **Extract images** saves every picture as it is (no quality lost), all as PNG, or all as JPG,
  skipping images smaller than 100 px (icons and bullets) unless you turn that off. You can pick
  pictures by number.
- **PDF to Word**, **PDF to Excel** and **PDF to PowerPoint** work best on documents made on a
  computer; scans need OCR first.
  - Word: **Editable text** (paragraphs, headings, lists, tables and pictures that flow) or
    **Exact layout** (each page looks the same, text in positioned boxes).
  - Excel: one sheet per table found, or one sheet per page; numbers and dates as numbers.
  - PowerPoint: one slide per page, text as editable text boxes, and the page as a picture behind
    the text (turn it off for a clean slide).
  - All pages, or chosen pages.
- **PDF/A** makes PDF/A-2b files for long-term archiving. Each file is checked first, and the
  list says which can be converted and why not. **Only check, change nothing** lists what keeps
  each file from being PDF/A-2b.

## Secure

- **Protect** adds a password to open, with AES-256 encryption, and sets what people may do
  after opening: print (on by default), copy text and images, change the document. Most PDF
  apps respect these limits, but some ignore them; only the password to open really keeps a file
  closed. Keep the password somewhere safe: nobody, PDFsumo included, can open the files
  without it or recover it.
- **Unlock** takes the password and the limits on printing, copying and editing off PDFs you can
  open. One password for several files? Type it once and use **Try on all**.
- **Redact** erases private details. Find names, numbers and words, email addresses and phone
  numbers, or draw areas on the page (R). Every mark is listed with the words around it, so you
  can keep any that should stay. What is marked is removed from the file, not covered, and a
  black box is drawn where it was; the saved copy is read again to check that no marked text
  remains. **Turn marked pages into pictures** is there for pages where removing is not enough.
- **Clean before sharing** shows what the files carry besides their pages, with counts and
  examples, and removes what is ticked: author, program and dates, comments and highlights,
  attached files, hidden text, hidden layers, scripts, page thumbnails and links to other files
  are ticked by default; form fields and links to websites are not. Each new file is checked
  again afterwards.
- **Check signatures** gives each digital signature in a PDF a verdict in plain words: who
  signed, when, whether the file changed after the signature, and whether the certificate comes
  from an authority this computer knows. You can save the version as it was signed, and copy
  the summary for an email. Checking reads the file and changes nothing. **Check online**, only
  when you click it, asks the certificate's issuer whether it was revoked.

## Fill, sign and stamp

- **Sign** places a signature on the page. Draw it, type it in a handwriting style, or take it
  or a company stamp from a photo or scan (the paper is taken out). Or make a stamp from
  ready-made words (Approved, Paid, Received, Confidential and more) or your own, with the date
  and a name under it. Keep as many signatures and stamps as you like, each under its own name.
  Drag to move, use the handles to size, the arrow keys to nudge. Place it on this page only, on
  all pages in the same place, or on the pages you list, with the date under it (long, short or
  ISO) and initials on the other pages if wanted.
- **Certificate signing** signs with a digital ID (.p12 or .pfx) that anyone can check. The
  password opens it on this computer and is not kept. Place a visible signature box or sign
  without one, add a reason, location and contact, a time stamp server if you have one, and lock
  the file after signing if no more changes should be made. The new file is checked straight
  away.
- **Fill form** types into the form's own fields, with every field listed beside the page and
  the required ones still empty marked. **Next empty field**, Tab and Shift+Tab move between
  fields, and the form can be flattened when saving. **Add fields** turns any PDF into a form:
  drag text boxes, checkboxes and dropdowns onto the page. Forms drawn with XFA cannot be
  filled yet.
- **Edit PDF** changes the PDF's own words in place (in its own font when it has the letters),
  finds and replaces text (Ctrl+H), and adds text, ticks and crosses, pictures, rectangles,
  ellipses, lines and arrows, freehand drawing, highlights, underlines, strike-outs, sticky
  notes, comments and whiteout. Every change is listed and can be undone. Several files can be
  open at once; each keeps its own changes, undo and save.
- **Watermark** stamps text or a picture (a PNG or JPG; a logo with a clear background works
  best). Font, colour and size for text, width for a picture, then opacity, angle, one of nine
  positions or repeated across the page, over the text or behind it, on all, odd, even or
  chosen pages. The page is shown as it will look.
- **Page numbers**: top or bottom, left, centre or right; style "Page 1 of 12", "1", "1 / 12",
  "- 1 -", roman numerals, or your own text with `{page}` and `{pages}`; start at any number,
  from any page; mirrored on facing pages for printed books; font, size and distance from the
  edge.
- **Header and footer**: text in six places, left, centre and right at the top and bottom, with
  `{page}`, `{pages}`, `{date}` (today), `{name}` (the file's name) and `{author}` filled in. On
  all pages, all but the first, or chosen pages, with size and distance from the edge. It warns
  when the text would cover the page's own text.

## Review

- **Find in PDFs** searches the text of many PDFs at once: files you pick, or every PDF in a
  folder and its subfolders. Find the words together as a phrase, all the words, or any of
  them, with match case and whole words. Each match shows its page; F3 goes to the next. A
  scanned file with no text is pointed out, with a way to open it in OCR.
- **Compare** shows every change between two versions of a PDF. Add the old version first, then
  the new one. Changes in the words are listed and marked side by side; **Also compare pictures
  and layout** lays the pages over each other and marks the pixels that differ. Spacing and line
  breaks are ignored by default; upper and lower case can be too. **Save a PDF of the changes**
  makes one PDF with both versions side by side, every change marked and listed.
- **Inspect** shows everything about a PDF on one page: pages and sizes, fonts and whether they
  are embedded, pictures and their resolution, password and permissions, the program that made
  it, and why the file is the size it is. **Open in Compress** and **Copy report** are on the
  page.
- **Metadata**: see and change the title, author, subject, keywords and dates of one file or
  many, remove the program name and dates, or remove all details.
- **Bookmarks**: edit the contents as a tree. Add, rename, drag, nest with Tab, and point each
  bookmark at the page shown beside it. Or make the tree from the headings on the pages or from
  the page labels, or remove every bookmark.

## The viewer

Choose **Read a PDF** in the menu, or the Viewer on the home screen. A PDF opened from the file
manager opens here too. Pages are listed at the side and scroll as one column; zoom, fit the
width, go to a page (Ctrl+G), and find words (Ctrl+F) with each match lit on the page. A file
opens where you left off. **Use this file in** sends it to any tool in one click.

## Chains and watch folders

In the menu, **Chains and watch folders**:

- A **chain** runs several tools one after the other on the same files, each working on what the
  one before it made, under a name you choose. Add steps, set each step's options, and run it on
  files.
- A **watch folder** runs a chain, or a single tool, on each new file that arrives in a folder.
  Results go inside the watched folder or where you choose, and each original can be moved to a
  "Done" folder inside, so nothing runs twice. Folders are watched while PDFsumo is open; files
  that arrive while it is closed are done when it opens again.

A step that needs a password asks for it each time; it is never saved.

## Keyboard shortcuts

Press F1 for the shortcuts of the page you are on.

| Anywhere | |
|---|---|
| Ctrl+K | Find a tool |
| Ctrl+O | Open files |
| Ctrl+Shift+O | Open a folder |
| Alt+Home | All tools |
| Ctrl+, | Settings |
| F10 | Main menu |
| F1 | Keyboard shortcuts |
| Ctrl+Q | Quit |

| On a tool page | |
|---|---|
| Ctrl+Enter | Run the tool |
| Ctrl+O | Add files |
| Alt+Left, Alt+Right | Previous file, next file |
| Ctrl+N | Start again with other files |
| Del | Remove the file chosen in the list |
| Ctrl+A, Esc | Select every page or picture in a grid, clear the selection |

| Organise | |
|---|---|
| Space, Esc | Show the page large, back to all pages |
| Ctrl+[, Ctrl+] | Turn left, turn right |
| Alt+Left, Alt+Right | Move the pages earlier, later |
| Ctrl+D | Duplicate the pages |
| Ctrl+R | Reverse the order |
| Del | Delete the pages |
| Ctrl+Z; Ctrl+Shift+Z or Ctrl+Y | Undo; redo |
| Ctrl++, Ctrl+- | Larger pages, smaller pages |

| Viewer | |
|---|---|
| Ctrl+G | Go to page |
| Ctrl+F | Find in this file |
| F3, Shift+F3 | Next match, previous match |
| Ctrl++, Ctrl+- | Zoom in, zoom out |
| Ctrl+0 | Fit the page |
| Home, End | First page, last page |
| PgUp, PgDown | Previous page, next page |

| Edit PDF | |
|---|---|
| V | Select |
| E | Edit text |
| T | Add text |
| I | Image |
| P | Freehand |
| R, O, L, A | Rectangle, ellipse, line, arrow |
| H | Highlight, underline, strike out |
| N | Sticky note |
| C | Text box comment |
| W | Whiteout |
| K | Tick and cross |
| Ctrl+Z; Ctrl+Shift+Z or Ctrl+Y | Undo; redo |
| Del | Delete |
| Ctrl+C, Ctrl+V | Copy, paste |
| Ctrl+Shift+V | Paste where the pointer is |
| Ctrl+D | Duplicate |
| Ctrl+L | Lock or unlock |
| Ctrl+], Ctrl+[ | Bring forward, send backward |
| Ctrl+B, Ctrl+I, Ctrl+U | Bold, italic, underline |
| Ctrl+H | Find and replace |
| F3, Shift+F3 | Next match, previous match |
| Ctrl++, Ctrl+- | Zoom in, zoom out |
| PgUp, PgDown | Previous page, next page |
| Ctrl+Tab, Ctrl+Shift+Tab | Next file, previous file |
| Ctrl+W | Close the file |

| Other tools | |
|---|---|
| Ctrl++, Ctrl+-, Ctrl+0 | Sign: zoom in, zoom out, fit the page |
| Ctrl+B | Bookmarks: add a bookmark after the one chosen |
| Tab, Shift+Tab | Bookmarks: move in a level, move out a level |
| Del | Bookmarks: remove the bookmark |
| F3, Shift+F3 | Compare and Find in PDFs: next one, previous one |
| R | Redact: draw an area to remove |
| Alt+Up, Alt+Down | Chains: move the step up, down |
| Del | Chains: remove the step |

## Settings

Open Settings from the menu, or with Ctrl+,.

- **General**: theme (system, dark or light) and language (takes effect after a restart). Where
  new files are saved (next to the originals, or a folder you choose), what happens when the
  name exists (add a number, or replace), whether each tool remembers its options and the files
  left in it, a notification when a run finishes while PDFsumo is in the background, and
  What's new after each update.
- **OCR languages**: the languages on this computer, more to download, or a `.traineddata` file
  to add. Language files come from the Tesseract project on GitHub and are checked before use.
- **Performance**: how many files are worked on at a time (more is faster with many files and
  needs more memory), and how many pages OCR reads at a time (each takes about 200 MB of memory).
- **Privacy**: what goes online and when, the list of recent runs (turn it off, or clear it), and
  the temporary files, which you can delete.

## Command line

Every tool runs without a window, with the same options as on its page. The examples are for
Linux, where the command is `pdfsumo`.

```sh
pdfsumo --list-tools                     # every tool: its id, name and what it does
pdfsumo --tool <id> --help               # a tool's options, their values and defaults
pdfsumo --tool compress --opt level=strong -o smaller/ *.pdf
pdfsumo --tool compress --opt mode=size --opt "target=1 MB" scan.pdf
pdfsumo --tool merge -o "Lease pack.pdf" lease.pdf annex.pdf
pdfsumo --tool split --opt mode=ranges --opt "pages=1-3, 4-10, 11-" book.pdf
pdfsumo --tool ocr --opt languages=eng scans/
```

- `--opt key=value` sets an option; repeat it for more. On and off options take `on` or `off`,
  sizes are written like `2 MB` or `500 kB`.
- `-o` (or `--output`) names the output file, or a folder for several results. Without it, new
  files are saved next to the originals. A folder given as input adds the files in it and its subfolders.
- `--password` opens locked input files. `--threads N` sets how many files are worked on at a
  time. `--json` prints the tools or the results as JSON.
- Chains: `--list-chains` lists the chains saved in the app, `--chain "<name>"` runs one, and
  `--chain-file steps.json` runs a chain from a file shaped like
  `{"steps": [{"tool": "compress", "options": {"level": "strong"}}, {"tool": "protect"}]}`.
  `--opt 2.level=strong` sets an option of step 2 only.
- Exit codes: 0 when everything worked, 1 when some files failed, 2 for a mistake in the
  command, 3 when the run was cancelled.

Without `--tool` or a chain, `pdfsumo` opens the window; PDFs and pictures named after it are
opened. `--profile <name>` uses a separate set of settings, data and cache, and `--version`
prints the version.

## Privacy and where things are

Your files never leave your computer. PDFsumo reads files where they are and writes new files
where you choose. No file, file name, page or text is ever sent, and nothing is uploaded; every
tool works offline. Settings, Privacy lists the few things that go online and when, such as an
OCR language download, which happens only when you click Download, and the online signature
check, only when you click Check online.

While a tool works, temporary copies sit in PDFsumo's own folder and are deleted when it
finishes. The only history is the list of recent runs, which you can turn off or clear in
Settings, Privacy. Passwords you type to open files are used while PDFsumo is open and never
stored. Settings, chains and saved signatures stay in your user profile on this computer.

## Troubleshooting and reporting a bug

- **A file is locked**: type its password where the tool asks. **Unlock** takes the password off
  for good.
- **A file cannot be read**: open it in **Repair**, which can often get its pages back into a new
  copy.
- **Find or copy finds no text**: the file is a scan. Run **OCR** first.
- **A form cannot be filled**: forms drawn with XFA cannot be filled yet; open them in a web
  browser.
- **A file was skipped after PDFsumo closed during a run**: it is skipped once, so the same file
  cannot stop the next run too.
- **The snap cannot see files on a USB drive or a second disk**: run
  `sudo snap connect pdfsumo:removable-media`.

To report a bug, choose **Report a bug** in the menu: it opens a new issue at
https://github.com/keshavbhatt/pdfsumo-packaging/issues in your browser. In **About PDFsumo**,
the **Diagnostics** tab has the PDFsumo and Qt versions and a line about your system, with no
file names and no personal data: **Copy** it into the report. **Open the log folder** is there too. Say what you did, what
you expected and what happened; attach a PDF only if it holds nothing private.
