# Personal Site Starter

This repo is a minimal, **static HTML/CSS** site. Drop in your own copy, edit a few text files, and deploy it from any static host (Vercel, Netlify, GitHub Pages, a plain S3 bucket, etc.).

## Structure

```
personal-website/
  public/
    index.html
    projects.html
    books.html
    cv.html
    projects/1/index.html
    projects/2/index.html
    styles.css
    resume.pdf
    avatar.png
    og-image.jpg
    favicon.ico
    robots.txt
  package.json
```

Everything inside `public/` is already static output. No build step is required unless you decide to add one later.

## Quick start

1. **Make it yours.**
   - Update the text in `public/index.html`, `public/projects.html`, `public/books.html`, and `public/cv.html`.
   - Replace `public/avatar.png` and `public/resume.pdf` with your own files.
   - Tweak shared colors or typography in `public/styles.css`.
2. **Preview locally** with any simple HTTP server, e.g. `npx serve public`.
3. **Create a Git repo** and push this folder.
4. **Deploy** by pointing your host at the `public/` directory.

## Notes

- The pages only use plain HTML/CSS, so you can edit them from any text editor.
- Remove any demo project folders you don't need or duplicate them for additional write-ups (`public/projects/*`).
- `.vercel/` and `node_modules/` are ignored so you can link this folder to your own Vercel account if you prefer that workflow later.
