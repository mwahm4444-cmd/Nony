# Happy Birthday Noor 💖

A single-file cinematic birthday website — a pink galaxy intro where you tap
a glowing planet to warp into a paper-cartoon styled birthday experience.

## How to deploy on GitHub Pages

1. Create a new repository on GitHub (e.g. `noor-birthday`).
2. Upload `index.html` to the **root** of the repository (not inside a folder).
   The filename must be exactly `index.html` (lowercase).
3. Go to the repo's **Settings → Pages**.
4. Under "Build and deployment", set **Source: Deploy from a branch**,
   Branch: `main` (or `master`), Folder: `/ (root)`. Save.
5. Wait ~1 minute, then your site will be live at:
   `https://<your-username>.github.io/<repo-name>/`

That's it — everything (HTML, CSS, JS) is in this one file, so there's
nothing else to upload.

## Notes

- No external files are required. Background music is left empty on purpose —
  if you want music, add a `<source src="yourfile.mp3" type="audio/mpeg">`
  inside the `<audio id="bgMusic">` tag near the top of the file.
- The Google Font (Baloo 2) loads from Google Fonts automatically when the
  page is opened with an internet connection — no setup needed.
