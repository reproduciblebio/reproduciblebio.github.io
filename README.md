# Reproducible Bio website

Static site for `reproduciblebio.com`.

Author: Alejandra Rougon
Date: 2026-12-12

## Contents

| File | Purpose |
|---|---|
| `index.html` | Main page |
| `notebooks.html` | Complete list of notebooks, grouped by series |
| `products.html` | Products page |
| `style.css` | Colours, fonts and layout |
| `fonts/` | Fraunces, Inter and Space Grotesk (SIL Open Font License) |
| `images/` | Portraits and browser icon |

## Preview

Open `index.html` in a web browser; the other pages are reached from the top menu. No server or installation is required.

## Editing

Text is edited directly in the `.html` files. Each section starts with a comment
banner (TOP BAR, HERO, THREE OFFERINGS, SERIES, NOTEBOOKS, UPCOMING COURSES, CONSULTANCY,
ABOUT, ACADEMIC COLLABORATORS, FOOTER). Brand colours are defined once at the top of `style.css`. The
stylesheet link in every page carries a version (`style.css?v=9`) that is raised
in all pages whenever `style.css` changes.

## Notebooks

`notebooks.html` lists every notebook in one block per series. `index.html`
shows only the three most recent. A new notebook is added as an `<article>` in
the block of its series in `notebooks.html` and at the top of the NOTEBOOKS
section of `index.html`, where the oldest of the three is removed.

## Course notification form

The form in UPCOMING COURSES sends each answer to the Google Form
`20261213_Cursos_BshGenPip` of the brand Google account, and the answers are stored
in the spreadsheet linked to that form. The visitor stays on the page. The
`name` of each field (`entry.584885195` for the email address,
`entry.263040358` for the courses and `entry.1919698765` for the language) is the internal name of the corresponding
question, and the `value` of each checkbox must match the text of the option
in the Google Form exactly.

## Publication

The site is served with GitHub Pages from a public repository that contains the
files of this folder at its root, with `reproduciblebio.com` as custom domain.
