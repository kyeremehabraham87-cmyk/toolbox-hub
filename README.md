# Toolbox Hub — Full-stack starter

A responsive utility website with an Express backend and a static frontend.

## Included tools
- **File to PDF:** PNG/JPG/WEBP images, TXT, and DOCX.
- **Article to PDF:** article text or a supported URL. Extraction can fail on websites that block automated access.
- **Passport Photo Maker:** crop/resize to 35×45 mm-equivalent pixels, 2×2 inches, or 600×600 pixels. This is not a guarantee of official compliance; requirements vary by country.
- **YouTube Script Extractor:** available captions/transcripts through the optional `youtube-transcript-api` Python package.
- **Facebook Video Downloader:** route is disabled by default. Optional yt-dlp support must be configured by the site owner and used only for content the operator/user is authorized to download. It does not bypass private access.

## Requirements
- Node.js 20+
- Python 3 for optional YouTube transcript support
- Optional: `youtube-transcript-api` Python package
- Optional: vetted `yt-dlp` executable for Facebook public-video download attempts

## Run locally
```bash
cp .env.example .env
npm install
# Optional transcript support:
python3 -m pip install youtube-transcript-api
# Optional Facebook downloader: set YTDLP_PATH in .env to your yt-dlp executable path.
npm start
```
Open `http://localhost:3000`.

## Production checklist
1. Deploy behind HTTPS on a Node-compatible host.
2. Add rate limiting and request logging/monitoring.
3. Add malware scanning for uploaded files, strict upload quotas, and automated cleanup policies.
4. Restrict article fetching with a production-grade SSRF protection layer that resolves and blocks private/link-local IPs after DNS resolution and re-validates redirects.
5. Keep upload limits small and do not store user files longer than needed.
6. Add terms, privacy policy, copyright reporting, and clear usage limits.
7. Configure a domain and error monitoring.
8. Run security testing before making the service public.

## API routes
- `GET /api/health`
- `POST /api/file-to-pdf` — multipart `file`
- `POST /api/article-to-pdf` — `url`, `text`, optional `title`
- `POST /api/passport-photo` — multipart `file`, optional `size`
- `POST /api/youtube-transcript` — `url`
- `POST /api/facebook-download` — `url` (disabled unless `YTDLP_PATH` is configured)

This is a runnable starter, not a deployed public website. Before production, finish security hardening and test the integrations on the target host.
