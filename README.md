# Abiola Chat: Portfolio

A static portfolio site for Abiola Chat, built with vanilla HTML, CSS, and JavaScript. The homepage, responsive navigation, light/dark mode, project cards, case-study galleries, and contact form are contained in `index.html` and `assets/`.

## Vercel deployment

This is a static site with no dependency install or build step required.

- Framework Preset: **Other**
- Build Command: leave blank
- Output Directory: `.`, or leave the default for a root static site
- Install Command: leave blank

The repository root must contain `index.html` and `assets/`.

## Contact form

The contact form submits to the configured Formspree endpoint using POST and includes client-side validation, a loading state, success confirmation, and error handling. The endpoint is configured in `index.html`; no private credentials are stored in the repository.

## Project previews

Project screenshots are stored in `assets/screenshots/` and are rendered inside the existing browser-style frames. The portfolio currently includes previews for La Vista Event Centre, Lustre, La Vida Dorada, and the DoFor Me Business dashboard visual.
