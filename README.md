# Sifr — sifr.tech

Static site for the Sifr collective. No build step, no external dependencies.

## Files

- `index.html` — single-page site (About / Work / Contact)
- `style.css` — all styling

## Preview locally

```bash
cd sifr
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploy

Any static host works (Netlify, Vercel, Cloudflare Pages, GitHub Pages, or nginx).

To replace the existing Ghost blog at sifr.tech: point the domain at this folder's contents
(the current Ghost site runs on Ghost 6.x; this is a drop-in static replacement). You can also
serve it behind any reverse proxy that serves `index.html` at the site root.

## Editing

- Text lives in `index.html` (hero, about, work, contact sections).
- Colors / fonts / spacing live in the `:root` variables at the top of `style.css`.
