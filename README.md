<p align="center">
  <img src="public/icons/logo-github.svg" width="120" alt="PaperKnife Logo">
</p>

# PaperKnife — by Shaurya

**PaperKnife is my own project — created and maintained by Shaurya ([@ershaurya0227](https://github.com/ershaurya0227)).**

A privacy-first PDF utility to merge, split, compress, sign and protect your documents. PaperKnife works 100% on your device and offline — no uploads, no servers, no trackers. Your files never leave your phone or computer.

[![License](https://img.shields.io/badge/license-AGPL--3.0-rose)](LICENSE)

---

## Why PaperKnife?

Most PDF tools ask you to upload private documents to someone else's server. PaperKnife takes the opposite approach: every operation runs locally, right where your files already are. If a document is sensitive enough to protect, it is sensitive enough not to upload.

## Features

- Merge and split PDFs
- Compress with quality presets
- Password-protect and unlock PDFs
- Convert PDF pages to images (JPG/PNG, 72-300 DPI)
- Draw, upload and reuse signatures
- Watermarks, page numbers and metadata cleaning
- Deep OCR text extraction (full version only)
- And more — all processing happens on your device

## Run it locally

Requirements: Node.js 22+ and git. Everything below runs on your own machine.

```bash
git clone https://github.com/ershaurya0227/PaperKnife-by-Shaurya.git
cd PaperKnife-by-Shaurya
npm ci
npm run dev
```

Notes:

- `npm run vendor:ocr` is optional — skip it and everything works except Deep OCR. The engine files (~30 MB) are never committed to git.
- `npm run build` produces a static `dist/` folder you can serve with any static host (`npm run preview` to check it locally). There is no server component — it is plain files.
- To build the Android APK yourself, you additionally need JDK 21 + Android SDK, then `npx cap sync android` after `npm run build`. The OCR files (if vendored) are bundled into the full APK automatically.

## Support

PaperKnife is a solo, open-source project by Shaurya — ad-free and tracker-free. If it saved you time or kept your data safe, please star this repository, share it with anyone who handles sensitive documents, and report bugs or ideas in [Issues](https://github.com/ershaurya0227/PaperKnife-by-Shaurya/issues).

## Licence

GNU AGPL v3 — free forever, auditable by anyone.

---

Made with care by **Shaurya** ([@ershaurya0227](https://github.com/ershaurya0227)).
