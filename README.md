# URLWorks — Every tool you need. One place.

20+ free online tools in one place. No sign-up, no payment, Hindi + English interface.

**Live site: https://urlworks.vercel.app/**

## Tools (26)

- [Web to Text Converter](https://urlworks.vercel.app/web-to-text/) — extract clean text or Markdown from any webpage.
- [Image Extractor](https://urlworks.vercel.app/image-extractor/) — find and bulk-download images and SVGs from a webpage.
- [Meta Tag & OG Preview Checker](https://urlworks.vercel.app/meta-preview/) — preview how a link looks on Google and social media.
- [Link Extractor](https://urlworks.vercel.app/link-extractor/) — collect every link from a page or text, with CSV/TXT export.
- [URL Cleaner & UTM Builder](https://urlworks.vercel.app/url-cleaner/) — strip tracking parameters or build clean campaign links.
- [URL Parser & Encoder](https://urlworks.vercel.app/url-parser/) — break a URL into its parts; encode and decode URLs and Base64.
- [QR Code Generator](https://urlworks.vercel.app/qr-code-generator/) — make QR codes for links, Wi-Fi, email and more.
- [Image Compressor](https://urlworks.vercel.app/image-compressor/) — shrink image file size right in your browser.
- [Image Converter](https://urlworks.vercel.app/image-converter/) — convert between JPG, PNG and WebP.
- [Strong Password Generator](https://urlworks.vercel.app/password-generator/) — generate secure passwords locally with crypto-grade randomness.
- [JSON Formatter & Validator](https://urlworks.vercel.app/json-formatter/) — format, validate and inspect JSON.
- [Word Counter](https://urlworks.vercel.app/word-counter/) — count words, characters, sentences and reading time.
- [Color Palette Extractor](https://urlworks.vercel.app/color-palette/) — pull a colour palette out of any image.
- [Favicon Extractor](https://urlworks.vercel.app/favicon-extractor/) — get any website's favicon.
- [Website Screenshot Tool](https://urlworks.vercel.app/website-screenshot/) — capture a screenshot of a webpage.
- [PDF to Text Converter](https://urlworks.vercel.app/pdf-to-text/) — extract text from a PDF.
- [Base64 Image Converter](https://urlworks.vercel.app/base64-image/) — convert images to and from Base64.
- [URL Shortener](https://urlworks.vercel.app/url-shortener/) — turn long links into short ones.
- [Broken Link Checker](https://urlworks.vercel.app/broken-link-checker/) — find dead links on a page.
- [Redirect Checker](https://urlworks.vercel.app/redirect-checker/) — trace where a URL redirects.
- [Domain Info & WHOIS Lookup](https://urlworks.vercel.app/domain-info/) — look up domain registration details.
- [My IP Address](https://urlworks.vercel.app/my-ip-address/) — see your public IP and location info.
- [Sitemap Generator](https://urlworks.vercel.app/sitemap-generator/) — build an XML sitemap for a site.
- [Robots.txt Generator](https://urlworks.vercel.app/robots-txt-generator/) — create a robots.txt file.
- [HTML Formatter & Beautifier](https://urlworks.vercel.app/html-formatter/) — format and clean up HTML.
- [Regex Tester](https://urlworks.vercel.app/regex-tester/) — test regular expressions live.

Every tool has its own page with a how-to guide and related tools. The interface switches between English and Hindi, supports dark mode, and every tool can be shared directly by link.

## Privacy — honestly

Most tools (parsing, cleaning, QR generation, formatting, image work, password generation) run entirely in your browser — your files never leave your device. When a tool needs to fetch a public webpage, the request goes through URLWorks' own API server, with a public archive copy as a fallback when a site blocks direct fetching. URLWorks does not store your links or files, and there is no account or login. Anonymous, cookieless pageview counting via Vercel Analytics shows which tools are used; no personal data is collected.

## Run locally

No build step needed to view the site. Clone the repo and open `index.html`, or serve the folder:

```bash
git clone https://github.com/anshsisodia/URLWorks.git
cd URLWorks
python3 -m http.server 8000
# open http://localhost:8000
```

Note: tools that fetch webpages call the hosted API, so they need an internet connection even when the pages are served locally.

## Tech

- Static HTML pages (home + one page per tool), Tailwind CSS compiled and inlined — no CDN scripts.
- Hosted free on Vercel: https://urlworks.vercel.app/
- Small FastAPI backend on Render for webpage fetching and PDF text extraction, with SSRF guards, rate limiting and a strict CORS allowlist.
- Security headers (CSP, frame protection, referrer policy) set via `vercel.json`.

## License

MIT — see [LICENSE](LICENSE).
