# Amended Traverse Brief: Rivadeneira v. Gramp, Warden

D.N.J. Civil Action No. 21-01455

This folder is a complete, self-contained website. Open `index.html` to read the brief. Every highlighted record cite opens that page of the record, and the page numbers in the Table of Contents and Table of Authorities jump to that page of the brief.

Everything the page needs is in this folder, including its own copy of the PDF viewer (`vendor/pdfjs`), so it does not depend on Claude or on any account.

## Putting it on GitHub Pages

1. On GitHub, create a new **public** repository (for example `traverse-brief`). Leave it empty: no README, no license.
2. Upload the **contents** of this folder to the top level of the repository, so `index.html` sits at the top, next to the `brief`, `record` and `vendor` folders. Keep the folder structure exactly as it is. Include the hidden `.nojekyll` file.
   - From a computer with git: `git init`, `git add .`, `git commit -m "Traverse brief"`, then push to the new repository's `main` branch.
   - Through the GitHub website: "Add file" > "Upload files" and drag in everything. Every file is under 10 MB, so the website upload works, but GitHub limits how many files go up at once, so upload a few folders at a time if it complains.
3. In the repository, go to **Settings > Pages**. Under "Build and deployment", set Source to **Deploy from a branch**, Branch to **main**, folder **/ (root)**, and save.
4. After a minute or two, the site is live at `https://<username>.github.io/<repository-name>/`.
5. Open that address in a private or incognito window and test it: click a few highlighted cites and a few Table of Contents page numbers.

## What's in here

- `index.html` - the page
- `brief/traverse.pdf` - the brief
- `record/pa/` - Petitioner's Appendix, books 1-7
- `record/ra/` - Respondent's Appendix
- `record/t/` - transcripts 1T-12T
- `record/ex/` - Exhibit Book, Exhibits A-E
- `vendor/pdfjs/` - the PDF viewer the page uses (pdf.js 4.10.38, Apache 2.0 license)
