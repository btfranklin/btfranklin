# Site Source

This folder contains the editable Eleventy source for `btfranklin.info`.

## Workflow

Run these commands from the repository root:

```bash
npm install
npm run build
npm run validate
python3 -m http.server 9000 --directory docs
```

The site still deploys from committed files in `docs/`, so run `npm run build` before committing site changes.

## Project Checks

Install the native [Perfect Doc executable](https://github.com/btfranklin/perfect-doc#build-and-install)
and put it on your `PATH`. On supported systems, use:

```sh
brew install btfranklin/tap/perfect-doc
```

Run the documentation check from the repository root after Markdown changes:

```sh
npm run check:docs
```

This runs `perfect-doc check . --offline --no-banner` with [perfect-doc.toml](../perfect-doc.toml).
The check scans maintained Markdown, including site content and resume sources. It checks document structure
and local references. It does not check facts, code behavior, or external link availability.
Site links start at `docs/`. Sources can be outside this web root. Eleventy supplies some headings, so the
check allows Markdown fragments and does not require a first heading level or consecutive heading levels.

Run `npm run build` before `npm run validate`. The full validation command includes the documentation check,
HTML validation, and the existing site checks.

## Content

- Shared layouts and partials live in `_includes/`.
- Site data lives in `_data/`.
- Project cards on the home page are individual Markdown files under `projects/active/` and `projects/archived/`.
- Writing lives under `writing/` and is rendered through the writing collection.
- Practical notes and cheat sheets are surfaced in the Notes section of the Creations page.
- Static assets live under `assets/` and are passed through to `docs/`.

Resume source remains in `../resume/`; the root build regenerates the resume web include, the full-resume DOCX/PDF
exports, and the PDF-only application resume.
