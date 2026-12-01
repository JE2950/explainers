# Explainer Videos

A GitHub Pages site that lists explainer videos. Uploads made on the page commit straight to this repository, so every video is permanent.

## Files

- `index.html` – the site
- `videos.json` – the list of videos (title, subject, description, file path). The page edits this for you.
- `videos/` – the video files
- `.nojekyll` – tells GitHub Pages to serve files as they are

## Setup (once)

1. Create a public repository called `explainers` and upload these files.
2. Settings → Pages → Source: **Deploy from a branch**, branch `main`, folder `/ (root)`. Save.
3. Make a token: GitHub → Settings → Developer settings → Personal access tokens → **Fine-grained tokens** → Generate.
   - Repository access: **Only select repositories** → `explainers`
   - Permissions → Repository → **Contents: Read and write**
   - Set an expiry date you are happy with.
4. Open the site (`https://<username>.github.io/explainers/`), click **Teacher**, paste the token.

## Uploading

Click **+ Upload video**, drop in the file, add a title and subject, and press Upload. The page commits the video and the updated `videos.json` in one commit. The public site shows it after GitHub Pages rebuilds, usually within a minute or two.

Edit and Delete buttons appear on each video while signed in.

## Limits

- GitHub rejects any single file over 100 MB. Export at 1080p or 720p H.264 MP4 to stay under it.
- Keep the whole repository under about 1 GB (GitHub's soft limit for Pages sites).
- The token lives only in the browser you signed in on. Click **Sign out** on shared machines.
