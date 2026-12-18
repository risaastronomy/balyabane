# Balyabane Camping — Static Website

Pure static HTML + CSS website for **Balyabane Camping** (Theralu Village, South Coorg, Karnataka) featuring owner photography, campsite & estate details, directions, direct host contact info, and the **Discover the Wonders of Coorg** weekend event hosted with **RiSa Astronomy**.

## Structure

- `index.html` — Single-page static site (zero JavaScript, no built-in booking engine)
- `styles.css` — Responsive stylesheet (desktop, tablet, mobile)
- `favicon.svg` — Site icon
- `assets/images/` — 27 web-optimized JPEG photos curated from owner photography

## Local Preview

Serve with any static file server:

```bash
python -m http.server 8765
```

Then open `http://localhost:8765`.

## Deployment

No build step is required. Upload the contents of this folder directly to any static host (GitHub Pages, Cloudflare Pages, Netlify, Vercel, or Amazon S3).
