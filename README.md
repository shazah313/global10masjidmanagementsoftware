# global10masjidmanagementsoftware

Top 10 masjid / mosque management software — static comparison site (Netlify).

**Live:** [https://top10masjidmanagementsoftware.netlify.app/](https://top10masjidmanagementsoftware.netlify.app/) (after you set this site name in Netlify).

**Stack:** HTML, CSS, Three.js (CDN). Publish root: repository root (see `netlify.toml`).

## Deploy on Netlify

1. [Import from Git](https://app.netlify.com/) → connect this repo.
2. Build command: *(leave empty)*
3. Publish directory: **`.`** (root)

Or use [Netlify Drop](https://app.netlify.com/drop) with this folder.

## Google Search Console

After deploy, confirm the verification file is live:

`https://top10masjidmanagementsoftware.netlify.app/google789210ea7f18428e.html`

Then in [Search Console](https://search.google.com/search-console) → **Verify**. Submit sitemap: `/sitemap.xml`.

## Files

- `index.html` — main site  
- `llms.txt` — plain summary for AI tools  
- `robots.txt`, `sitemap.xml` — SEO  
- `google789210ea7f18428e.html` — Google ownership verification (root only; do not rename)  
- `netlify.toml` — headers & publish path  
