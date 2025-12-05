# Personal Site — LLM Cheat Sheet

Drop this README into any LLM/chat so it immediately knows how the repo is organized and what to edit.

## At a glance

- **Stack:** plain HTML + CSS (no frameworks, no build step).
- **Entry point:** `public/index.html` loads `public/styles.css`.
- **Extra pages:** projects (`public/projects.html` + detail pages in `public/projects/*`), books (`public/books.html`), CV (`public/cv.html`).
- **Assets:** avatar.png, resume.pdf, favicon, OG image all live in `public/`.
- **Scripts:** `package.json` only defines `npm start` → `npx serve public` for local previewing.

## File map

```
public/
  index.html           # Home page hero + nav links
  projects.html        # Project list page
  projects/1/index.html
  projects/2/index.html
  books.html           # Book list
  cv.html              # Link to resume PDF
  styles.css           # Shared typography + colors
  resume.pdf           # CV
  avatar.png           # PFP
  og-image.jpg, favicon.ico, robots.txt
package.json           # npm metadata + start script
```

## Customize checklist

1. Replace placeholder text + links inside all HTML files.
2. Swap in your own `avatar.png` and `resume.pdf`.
3. Adjust colors/spacing inside `public/styles.css` if desired.
4. Run `npm install` (optional) then `npm start` to preview via `npx serve public`.
5. Deploy by uploading the `public/` folder to any static host (Vercel, Netlify, GitHub Pages, etc.).

## Notes for assistants

- No backend or API routes; everything is static.
- Safe to duplicate any HTML file for more content pages.
- `.vercel/` and `node_modules/` are gitignored.
