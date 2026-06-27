# Birthday Card Website — Deployment Guide

This repository contains a single-page birthday card and a ready-to-publish `code/` folder that makes it simple to include media (images, video, audio) when you push to GitHub Pages or Netlify.

## What I added
- A `code/` folder containing a copy of your site (`code/index.html`), three media folders (`code/images/`, `code/videos/`, `code/audio/`), and a helper script `code/add_media.ps1` to copy files from your PC into the correct folder.

## Quick workflow (recommended)
1. In the browser open your site, choose the photos/videos/audio and click **Unduh Website** to create a standalone HTML file `ucapan-ulang-tahun-naya.html` (this file embeds the media).
2. Put that file into `code/` (rename to `index.html` if you want it to be the repository root page), or copy your original media files into `code/images`, `code/videos`, `code/audio`.

## Using the helper script (PowerShell)
From PowerShell, change to the `code` folder and run:

```powershell
# copy specific files into the correct folders (example)
.\add_media.ps1 "C:\Users\Muhammad Zubair\Pictures\foto1.jpg" "C:\Users\Muhammad Zubair\Music\lagu.mp3"
```

The script detects extensions and copies images to `images/`, videos to `videos/`, and audio to `audio/`.

## Publish to GitHub Pages
1. Create a GitHub repository (do not initialize with a README if you plan to push).
2. From `C:\Users\Muhammad Zubair\birthday-card-website\code` run:

```bash
git init
git add .
git commit -m "Publish birthday card site with media"
git remote add origin https://github.com/<your-username>/<repo-name>.git
git branch -M main
git push -u origin main
```

3. In GitHub → Settings → Pages choose `main` and `/ (root)` then wait for the site to appear.

## Publish via Netlify
Use Netlify drop and upload `ucapan-ulang-tahun-naya.html` or a ZIP of the `code/` folder.

## Notes
- If you want to keep the site file as the repository root, rename `code/index.html` to `index.html` at the repo root before pushing.
- Files placed in `code/images`, `code/videos`, and `code/audio` will be pushed to GitHub and served by Pages.

If you want, I can create a ZIP of the `code/` folder ready to upload, or wait for you to run the PowerShell script and then perform the `git` commands locally. Let me know which you prefer.