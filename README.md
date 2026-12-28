# Indian Exam, PAN, Passport & PDF Upload Specifications (2027 Reference)

Quick technical specification table for portal uploads in India and globally (pixel dimensions, EXIF DPI headers, file size caps, and private browser-side conversion tools with zero cloud uploads).

| Portal / Document | Required Dimensions | DPI / Format | Max File Size | Offline Browser Tool |
| :--- | :--- | :--- | :--- | :--- |
| **UPSC CSE / IFoS 2027** | 350x350 to 1000x1000 px (Name + Date) | JPG | 20 KB - 300 KB | [UPSC Photo & Date Tool](https://auraframe-pro.auraframepro.workers.dev/upsc-photo-date-resize.html) |
| **UTI / NSDL PAN Photo** | 213 x 213 px | Exact 300 DPI JPG | Under 30 KB | [PAN 300/600 DPI Tool](https://auraframe-pro.auraframepro.workers.dev/uti-nsdl-pan-card-photo-signature-dpi.html) |
| **UTI / NSDL PAN Signature** | 4.5 x 2.0 cm | Exact 600 DPI JPG | Under 60 KB | [PAN 300/600 DPI Tool](https://auraframe-pro.auraframepro.workers.dev/uti-nsdl-pan-card-photo-signature-dpi.html) |
| **OJAS Gujarat Photo/Sign** | 120x150 px / 150x60 px | JPG | Under 15 KB | [OJAS 15KB Resizer](https://auraframe-pro.auraframepro.workers.dev/ojas-15kb-photo-signature.html) |
| **PDF Portal Upload (Tight)** | A4 / Original | PDF | Under 100 KB / 200 KB | [Exact-KB PDF Compressor](https://auraframe-pro.auraframepro.workers.dev/compress-pdf-under-200kb.html) |
| **Front + Back ID on A4** | A4 Print Layout | PDF / JPG | Standard | [ID Front-Back A4 Tool](https://auraframe-pro.auraframepro.workers.dev/aadhaar-front-back-one-page.html) |
| **Regional & Global OCR** | JPG / PNG / Scanned PDF | 13 Languages | Local Browser Worker | [Offline Multi-Language OCR](https://auraframe-pro.auraframepro.workers.dev/image-to-text-ocr-offline.html) |
| **Full 72-Tool Directory** | Global Passport, Visa, PDF & OCR | WebAssembly / Client-Side | Zero Server Upload | [All 72 Offline Tools](https://auraframe-pro.auraframepro.workers.dev/tools.html) |

## Why Offline Client-Side Processing Matters
Standard online converters upload government IDs, bank statements, and signatures to third-party cloud servers. All tools linked above execute locally inside your browser using WebAssembly and HTML5 Canvas so files never leave your device.
