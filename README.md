# Reproducible Bio website

Static one-page site for `reproduciblebio.com`.

Author: Alejandra Rougon
Date: 2026-12-12

## Contents

| File | Purpose |
|---|---|
| `index.html` | All text and structure of the page |
| `style.css` | Colours, fonts and layout |
| `fonts/` | Fraunces, Inter and Space Grotesk (SIL Open Font License) |
| `images/` | Portrait and browser icon |

## Preview

Open `index.html` in a web browser. No server or installation is required.

## Editing

Text is edited directly in `index.html`. Each section starts with a comment
banner (TOP BAR, HERO, THREE OFFERINGS, SERIES, UPCOMING COURSES, CONSULTANCY,
ABOUT, FOOTER). Brand colours are defined once at the top of `style.css`.

## Course notification form

The form in UPCOMING COURSES has an empty `action`. While it is empty, the form
opens an email to `info@reproduciblebio.com` with the selected courses. When a
mailing-list service is chosen, its form address goes in `action`.

## Publication

The site is served with GitHub Pages from a public repository that contains the
files of this folder at its root, with `reproduciblebio.com` as custom domain.
