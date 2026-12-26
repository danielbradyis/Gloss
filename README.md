# Gloss 1.0.1 (Oscail Institute)

> **Important update from 1.0.0:** Gloss 1.0.1 fixes redaction edge cases (spaced-out headings, names split across page breaks, link addresses, cropped pages, spaced form answers, and project pack notes). **If you redacted a PDF or shared a project pack with Gloss 1.0.0, re-redact the original in Gloss 1.0.1 and replace the shared copy.** See [`Gloss-1.0.1-RELEASE-NOTES.md`](Gloss-1.0.1-RELEASE-NOTES.md).

**Free, offline, open-source PDF reader, note-taker, and redactor. One of the very first releases from the brand-new, independent Oscail Institute. No installer, no sign-in, no account, no adverts, and no subscriptions.**

- **No install, USB-ready:** Runs directly off your PC or a USB flash drive with no administrator rights needed, making it ideal for work, lab, or university computers that block software installation.
- **Zero data collection (the Oscail Institute mission):** We collect no data on you and retain no data, so there are no GDPR tracking or personal-data issues to worry about. Your PDFs never leave your computer. Collecting and selling user data is the exact opposite of the Oscail Institute mission and of every program we build.

## Features

- **Multi-document note-taking and export:** Highlight, underline, strikethrough, sticky notes, text boxes, shapes (with rotation and flip), freehand draw, and figure clipping. Export all notes and clips from a single PDF or across multiple open documents at once, grouped by document or automatically by section (Introduction, Methods, Results, Discussion), to Word (`.docx`), Markdown (`.md`), Spreadsheet (`.csv`), or Plain text (`.txt`).
- **Save project packs:** Bundle all open annotated PDFs together with your exported notes into a new folder or one `.zip` file (with optional compression for emailing).
- **True permanent redaction:** Permanently strips the underlying text and image pixels from the PDF (never just a black box drawn on top), verified with automated redaction and adversarial PDF security tests offline.
- **Built-in offline OCR (scanned PDFs):** Automatically recognises text on scanned pages on your computer so you can select, highlight, search, and copy from scans with zero cloud uploads.
- **Reduce file size:** Compresses images and removes unused data to shrink large PDFs and theses for email or submission.
- **Remove hidden information:** Inspects and strips hidden metadata, author details, and leftover document data before sharing.
- **Password protection and recovery key:** Encrypts PDFs with a password (including a built-in random passphrase generator) and a one-time recovery key.
- **Merge annotations into page:** Flattens floating notes, highlights, and drawings permanently into the page so they cannot be moved or altered.
- **Watermarks:** Add text watermarks (Confidential, Draft, Do not copy, or custom text) with adjustable size, angle, and opacity.
- **PDF/A archive copies:** Save long-term PDF/A archive copies for theses and permanent records.
- **Compare two versions side by side:** Highlights text additions, removals, and changes between two versions of a PDF with synchronised scrolling.
- **Sign PDFs:** Add handwritten signatures (with optional name, timestamp, and location) or cryptographic digital certificate signatures (`.p12`/`.pfx`).
- **Finalise in one pass:** Combine multiple Finalise steps (such as redact, remove hidden info, merge into page, watermark, and reduce file size) into one saved file in a single click.
- **Page management:** Reorder, rotate, delete pages with the Delete key, extract selected pages, insert blank pages, or insert pages from another PDF.
- **Reading and privacy:** Horizontal tabs, two pages or two PDFs side by side, Day/Night mode with page inversion, pinch-to-zoom, Anonymous mode (leaves your name off annotations), and 38 interface languages (plus UK/US English toggle).

## Download Gloss 1.0.1

Go to the [**Releases page**](https://github.com/danielbradyis/Gloss/releases/latest) to download:

- **Windows installer (recommended):** `Gloss-1.0.1-Windows-Setup.exe`
  Installs Gloss with Start Menu shortcut and `.pdf` file association (upgrades 1.0.0 in place).
- **Windows (portable, no install):** `Gloss-1.0.1-Windows-Portable.zip`
  Unzip to any folder or USB stick and double-click `Gloss.exe`.
- **macOS, Linux, and any browser (single offline file):** `Gloss-1.0.1-Mac-and-Web.html`
  Double-click to open in Safari, Chrome, Edge, or Firefox. Works completely offline after download.
- **Guides & Release Notes:**
  - [`Gloss-1.0.1-RELEASE-NOTES.md`](Gloss-1.0.1-RELEASE-NOTES.md) (what was fixed in 1.0.1)
  - [`READ_ME_FIRST.pdf`](READ_ME_FIRST.pdf) (first-time Windows walkthrough & portable guide)
  - [`Gloss-1.0.1-User-Guide.pdf`](Gloss-1.0.1-User-Guide.pdf) (visual how-to guide with screenshots for every feature)
  - [`How-to-make-Gloss-your-default-PDF-reader.pdf`](How-to-make-Gloss-your-default-PDF-reader.pdf) (Windows and macOS default reader instructions)
- **Checksums:** [`Gloss-1.0.1-SHA256SUMS.txt`](Gloss-1.0.1-SHA256SUMS.txt)

## Running Gloss anywhere (no install, portable & USB pen drive)

- **Portable, no installer, pen-drive ready:** Gloss has no installer and runs directly off your PC or a USB flash drive / pen drive without administrator rights. That makes it ideal to carry with you on a pen drive and perfect for work, lab, or university computers where IT blocks software installation.
- **Portable vs Desktop:** Keeping `portable.txt` beside `Gloss.exe` stores Gloss's settings in a `Gloss data` folder right next to it (perfect for a USB stick). If you copy `Gloss.exe` on its own to your Desktop, it still runs with no install and stores settings in your normal Windows user folder.
- **Your PDFs stay where you put them:** Your PDFs always save wherever you choose, never inside `Gloss data`.

## Opening Gloss on Windows (first time only)

Because both **Oscail Institute** and **Gloss 1.0.1** are brand new and independent, we have not yet paid for a commercial Microsoft Windows code-signing certificate. The very first time you open `Gloss.exe`, Windows Defender SmartScreen may show a blue **"Windows protected your PC"** screen.

**This warning only happens once.** After you click **More info** and **Run anyway**, Windows remembers your choice and Gloss opens straight away every time after that.

![Windows SmartScreen 2-step walkthrough: click More info, then click Run anyway](images/windows-smartscreen-walkthrough.png)

> **Help remove this warning in the next update:** Commercial Windows code-signing certificates cost several hundred euros per year. Once that fee is covered, the next update will be signed and this prompt will disappear for everyone. If Gloss saves you time, you can chip in at [oscail.app/support.html](https://oscail.app/support.html) or [ko-fi.com/oscailinstitute](https://ko-fi.com/oscailinstitute).

To make Gloss your default PDF reader on Windows or macOS, open [`How-to-make-Gloss-your-default-PDF-reader.pdf`](How-to-make-Gloss-your-default-PDF-reader.pdf) (also included inside the Windows zip).

## Help translate Gloss (Contributors recognised)

All contributors whose translations or verifications are included are recognised on the Oscail Institute Contributors list (which you can cite on your CV or resume). You do not need to finish the whole form: even verifying or translating a few strings helps.

Browse [`User-Contributions/`](User-Contributions) to download the fillable PDF form for your language (or the blank universal form for a new language), or visit [oscail.app/support.html](https://oscail.app/support.html).

## Privacy and licence

- 100% offline by default: no telemetry, no analytics, no automatic network requests.
- Open-source under the MIT License ([`LICENSE.txt`](LICENSE.txt)). Third-party library licences and Rust crate notices are included in [`THIRD_PARTY_LICENSES.txt`](THIRD_PARTY_LICENSES.txt) and [`THIRD_PARTY_NOTICES.txt`](THIRD_PARTY_NOTICES.txt).
