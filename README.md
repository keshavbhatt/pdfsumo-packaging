<p align="center"><img src="screenshots/banner.png" alt="PDFsumo, every PDF tool, offline"></p>

# PDFsumo: offline PDF tools to merge, split, compress, OCR and sign, for Linux and Windows

PDFsumo is a PDF toolbox for the desktop: merge, split, compress, convert, OCR, sign, protect,
redact and more, on one file or hundreds at once. Every file is processed on your own computer:
your files never leave it, nothing is uploaded, and every tool works offline.

<p align="center">
  <img src="screenshots/badges/snap-store.png" alt="Snap Store: coming" height="56">
  <img src="screenshots/badges/flathub.png" alt="Flathub: coming" height="56">
  <img src="screenshots/badges/microsoft-store.png" alt="Microsoft Store: coming" height="56">
</p>

<!-- screenshots:lead:begin -->
![Every PDF tool in one app](screenshots/store/01-home.png)

<p align="center">Every PDF tool in one app, from merge and split to OCR, sign and redact. Your files stay on your computer.</p>
<!-- screenshots:lead:end -->

## Install

PDFsumo is not released yet. It is coming to the Snap Store, Flathub and the Microsoft Store
(Windows 10 and 11), and as an AppImage. This page will say when each one is ready.

On Linux, once it is in the Snap Store, it will install on any distribution with
[snap](https://snapcraft.io/docs/installing-snapd) with:

```sh
sudo snap install pdfsumo
```

Then start it from the applications menu, or run `pdfsumo`.

### AppImage

For a distribution without snap, download `pdfsumo-<version>-x86_64.AppImage` from the
[latest release](https://github.com/keshavbhatt/pdfsumo-packaging/releases/latest) once there is
one, then:

```sh
chmod +x pdfsumo-*-x86_64.AppImage
./pdfsumo-*-x86_64.AppImage
```

It needs nothing installed and runs on distributions from 2022 on (x86_64). It does not update
itself: download the new file when a release appears.

## Features

- **Organise pages:** merge PDFs into one, with page ranges for each file, and split a PDF by
  pages, every few pages, by size, by bookmarks or where a text appears. Rearrange, extract,
  delete, rotate and crop pages, and remove blank pages. N-up and booklet: two or four pages per
  sheet, or a booklet ready to fold.
- **Make PDFs smaller and better:** compress, from lossless to strong, or under a size you set.
  OCR makes scanned PDFs searchable, with pages turned upright and tilted scans straightened;
  English is built in and other languages can be added. Repair damaged PDFs, flatten forms and
  comments, turn pages greyscale, or rasterise them.
- **Convert:** images to PDF (JPG, PNG, HEIC and other pictures, or photos of paper cleaned up
  as a scan), PDF to images (JPG, PNG, WebP), PDF to text or Markdown, extract every image, PDF
  to Word (DOCX), Excel (XLSX) and PowerPoint (PPTX), and PDF/A-2b for long-term archiving, with
  a check of any PDF.
- **Secure:** protect PDFs with an AES-256 password and choose what people may do, or unlock
  PDFs you can open. Redact private details for good, so they are removed and not just covered.
  Clean before sharing: remove metadata, comments, attachments, scripts, hidden text and layers
  in one go. Check the digital signatures in a PDF.
- **Fill, sign and stamp:** sign with a drawn, typed or photographed signature, a stamp, or a
  certificate (.p12 or .pfx). Fill in forms, or add fields to make one. Edit PDFs: change the
  text, add pictures, shapes, highlights, comments and sticky notes. Add a watermark, page
  numbers, or a header and footer.
- **Review:** a viewer with find, find words across many PDFs and folders, compare two PDFs word
  by word and page by page, inspect what is inside a PDF and why it is the size it is, and edit
  metadata and bookmarks.
- **Many files at once:** drop files anywhere in the window to start, run any recent task again,
  join tools into chains, and watch a folder so new files are done as they arrive.

<!-- screenshots:begin -->
| | |
|---|---|
| ![Edit PDFs and mark them up](screenshots/store/03-edit.png)<br>Edit PDFs: change the text, add pictures, shapes, highlights, comments and sticky notes. | ![Compress PDFs, many at once](screenshots/store/02-compress.png)<br>Compress many PDFs at once and see about how much smaller each level will make them. |
| ![Rearrange PDF pages](screenshots/store/04-organise.png)<br>Rearrange, rotate, delete and duplicate pages, or bring in pages from another PDF. | ![Sign PDFs with your own signature](screenshots/store/06-sign.png)<br>Sign with a drawn, typed or photographed signature, and add the date under it. |
| ![Compare two PDFs](screenshots/store/05-compare.png)<br>Compare two versions of a PDF and see every change, word by word, side by side. | ![Read PDFs and find any word](screenshots/store/07-viewer.png)<br>Read PDFs, find any word in them, and send them to any tool in one click. |
<!-- screenshots:end -->

![The keyboard shortcuts of PDFsumo](screenshots/store/08-shortcuts.png)

<p align="center">Every keyboard shortcut, one press of F1 away, searchable by word or by key.</p>

## Command line

Every tool also runs from the command line, with the same options as in the window:

```sh
pdfsumo --list-tools                                   # every tool and its id
pdfsumo --tool compress --help                         # a tool's options and their defaults
pdfsumo --tool compress --opt level=strong -o smaller/ *.pdf
pdfsumo --tool merge -o "Lease pack.pdf" lease.pdf annex.pdf
pdfsumo --tool split --opt mode=every --opt everyN=10 book.pdf
```

Without `-o`, new files are saved next to the originals. `--json` prints the results as JSON,
and `--chain` or `--chain-file` runs several tools one after the other. The
[guide](GUIDE.md#command-line) has the details.

## Privacy

Your files never leave your computer. PDFsumo reads them where they are and writes new files
where you choose. No file, file name, page or text is sent anywhere, nothing is uploaded, and
every tool works offline. Settings, Privacy lists the few things that do go online and when,
such as downloading another OCR language when you click Download.

## Help and bugs

- [Guide](GUIDE.md): the home screen, every tool and its options, the viewer, shortcuts,
  settings and the command line.
- [Changes](CHANGELOG.md)
- Found a bug or miss something? [Open an issue](https://github.com/keshavbhatt/pdfsumo-packaging/issues).
  Report a bug in the app's menu opens one for you.

## Licence

PDFsumo is free to download and use. It is proprietary software: see [LICENSE](LICENSE). It is
built on open-source components, listed in the app under About, Open-source notices.
