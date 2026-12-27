# Siva Jenani S — portfolio

A single-page portfolio built from the editorial red/black references: huge display
type, hairline rules, small caps labels, flat colour (no gradients).

**Live:** https://portfolio-siva-jenani.vercel.app (Vercel, free tier)

## Files

- `index.html` — the whole site: markup, CSS and a small scroll-reveal script in one file.
  No build step, no dependencies beyond Google Fonts (Archivo), with a system sans fallback.

## Editing

- **Colour:** all colour lives in `:root` at the top of the `<style>` block — `--ink`,
  `--paper`, `--red`, `--line`, `--muted`. Swapping the palette is a five-value change.
- **Portrait:** the block marked `<!-- Portrait placeholder -->` in the hero holds an
  initials disc. Replace it with an `<img>` when there is a photo.
- **Projects:** each `<article class="project">` holds the number, title, description,
  stack chips and links.
- **Education:** no graduation years are shown yet; add them in the `#education` section.

## Content rules

Everything on the page is real: her name, college, course, three projects with their
repos, live links for TrackMate and NextStep AI, GitHub and LinkedIn. No invented
metrics, client counts or testimonials.
