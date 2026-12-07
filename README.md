# Mendim Eshrefi — academic website

Public site: https://mnedimi.github.io/

- Edit the introduction, interests, and research links in `index.html`.
- Edit `cv/mendim-eshrefi.tex` to update the public CV. From the repository root, run `latexmk -pdf -outdir=/tmp/mendim-cv cv/mendim-eshrefi.tex`, copy `/tmp/mendim-cv/mendim-eshrefi.pdf` to `assets/mendim-eshrefi-cv.pdf`, and update the date in the CV section.
- Replace `assets/portrait.webp` to update the homepage portrait. Use a vertical crop with metadata removed and update the image description and dimensions in `index.html`.
- Edit styles.css for layout and typography.

Preview locally with python3 -m http.server 8000, then open http://localhost:8000.
GitHub Pages publishes the root of main. Changes merged into main update the site automatically.
