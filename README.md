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
banner (TOP BAR, HERO, THREE OFFERINGS, SERIES, NOTEBOOKS, UPCOMING COURSES, CONSULTANCY,
ABOUT, FOOTER). Brand colours are defined once at the top of `style.css`.

## Course notification form

The form in UPCOMING COURSES sends each answer to the Google Form
`20261213_Cursos_BshGenPip` of the brand Google account, and the answers are stored
in the spreadsheet linked to that form. The visitor stays on the page. The
`name` of each field (`entry.584885195` for the email address and
`entry.263040358` for the courses) is the internal name of the corresponding
question, and the `value` of each checkbox must match the text of the option
in the Google Form exactly.

## Publication

The site is served with GitHub Pages from a public repository that contains the
files of this folder at its root, with `reproduciblebio.com` as custom domain.
