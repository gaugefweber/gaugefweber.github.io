# Gauge Weber — Portfolio 6.5 | 2026 final

Static website for GitHub Pages. No dependencies, JavaScript, frameworks, or build step.

## Publish
Unzip the archive. Upload the **contents** of this folder (not the enclosing folder) to the root of the GitHub Pages repository, replacing previous files. The entry point is `index.html`. Keep all included image and PDF files beside it. The legacy `pci.html` redirects to the experience section; it is not a separate portfolio page.

## Edit later
- Replace `resume.pdf` to update both resume links.
- `index.html`: all content. In VS Code, search `EDIT: PROJECTKEY` to jump to the existing editable fields; copy a full `#region` article for a new project and give it a unique ID. A concise planned article uses only its description.
- `styles.css`: the single shared stylesheet. The palette is at the top, and the mobile rules are at the end.
- Photos and PDFs: place the file beside the HTML, use its exact filename in the image or link, and update its caption and alt text.
- Keep `noindex, nofollow` in the HTML if you do not want search engines to index the portfolio. This does not make a public GitHub Pages website private.

You can open index.html locally to preview changes before uploading.
