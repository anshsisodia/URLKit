# URLWorks — Smart URL Tools in One Place

8 free browser-based URL utilities. Zero signup.

**Live demo:** https://urlworks.vercel.app/

## Tools

- **Web to Text** — Convert any webpage or raw HTML into clean plain text or Markdown, with live stats and export.
- **Image Extractor** — Extract, filter, and bulk ZIP-download images & SVGs from websites, PDFs, Office docs, and ZIPs.
- **Video Downloader** — Save videos, Reels, Shorts, and MP3 audio from direct links and supported platforms. Please only download content you own or have permission to download.
- **Meta & OG Preview** — Audit title length, meta descriptions, and Open Graph tags with live Google & social share cards.
- **Link Extractor** — Collect, deduplicate, and categorize internal, external, and contact links with CSV/TXT export.
- **URL Cleaner & UTM** — Strip tracking parameters like `fbclid` & `utm_*`, or build clean campaign UTM links.
- **URL Parser & Encoder** — Dissect protocol, host, path, and query pairs, plus URL and Base64 encoding/decoding.
- **QR Code Generator** — Generate high-resolution, custom-colored QR codes and export as PNG.

## Privacy — honestly

Most tools (parsing, cleaning, QR generation, formatting) run directly in your browser. When a tool needs to fetch a public webpage, the request goes through URLWorks' own API server (with a public archive copy as fallback when a site blocks direct fetching). URLWorks does not store your links or files.

## Run locally

No build step. Clone the repo and open `index.html` in a browser, or serve it:

```bash
git clone https://github.com/anshsisodia/URLKit.git
cd URLKit
python3 -m http.server 8000
# open http://localhost:8000
```

## Tech

Single-file HTML app using Tailwind CSS (CDN), QRCode.js, and JSZip.

## License

MIT — see [LICENSE](LICENSE).
