# Level Plain Pro — GitHub Pages Ready

Every HTML file is self-contained. No `assets/` folder needed. No CSS or JS
dependencies to break.

## Deploy to GitHub Pages (3 minutes)

### If your repo already exists (recommended)

1. Delete the current files in your `llp-complete` repo (keep the repo itself)
2. Upload every file from this folder to the repo root — including the hidden
   `.nojekyll` file
3. Wait ~30 seconds and hard-refresh your GitHub Pages URL (Cmd+Shift+R on Mac)

### The upload

- Go to your repo on github.com
- Click "Add file" → "Upload files"
- Drag every file from this folder into the upload area (all 20 files:
  19 HTML + README.md + .nojekyll)
- Commit changes

### Verify

Your homepage should now look styled — navy hero with gold "Start Your Claim"
button, forest-green results section, elegant Playfair Display headlines.

## Why this works when the modular version didn't

The modular version has a `<link rel="stylesheet" href="assets/styles.css">`
in each HTML file. That works locally but breaks when:
- The `assets/` folder didn't upload (most likely cause)
- Case sensitivity mismatch (Mac uploads `Assets/`, Linux GitHub serves `assets/`)
- Jekyll processing stripped the folder (fixed by `.nojekyll`)

This standalone version has no external file dependencies at all. All CSS is
inside `<style>` tags and all JS is inside `<script>` tags in each HTML file.
It cannot fail from missing assets.

## File count

20 files total: `index.html`, 6 service pages, `process.html`, `results.html`,
`about.html`, `contact.html`, `resources.html`, `blog.html` + 3 posts,
`legal.html`, `404.html`, `README.md`, `.nojekyll`.
