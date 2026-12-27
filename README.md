# Siva Jenani S — portfolio

A single-page portfolio built from the editorial red/black references: huge display
type, hairline rules, small caps labels, flat colour (no gradients).

**Live:** https://sivajenani.github.io/portfolio/

## Files

- `index.html` — the whole site: markup, CSS and a small script in one file.
  No build step, no dependencies beyond Google Fonts (Archivo), with a system sans fallback.

## Sections

1. Hero — name, role, availability, contact strip
2. Ticker — a marquee of skills and status
3. About — who she is, plus three "what I do" rows
4. Selected work — RankArc, TrackMate, NextStep AI with live and repo links
5. Work process — discover / design / build / ship
6. Education and skills — UCE Panruti, then a four-card skills grid
7. Contact — a mailto form plus GitHub, LinkedIn and email

## How the motion works

Content is visible by default in CSS. The script only adds a short fade-and-rise to
`[data-anim]` elements as they scroll into view, using the Web Animations API, and it
skips everything when the visitor prefers reduced motion or the browser lacks support.
If the script never runs, the page looks complete. The ticker is pure CSS and pauses on
hover and under reduced motion.

## Editing

- **Colour:** every colour lives in `:root` at the top of the `<style>` block — `--ink`,
  `--paper`, `--red`, `--line`, `--muted`. Swapping the palette is a five-value change.
- **Portrait:** the block marked `<!-- Portrait placeholder -->` in the hero holds an
  initials disc. Replace it with an `<img>` when there is a photo.
- **Projects:** each `<article class="project">` holds the number, title, description,
  stack chips and links.
- **Contact form:** a `mailto:` form; the script fills in the subject and body. The
  address appears in the form's `action`, the script and the contact links.
- **Education:** no graduation years are shown yet; add them in the `#education` section.

## Content rules

Everything on the page is real: her name, college, course, three projects with their
repos, live links for TrackMate and NextStep AI, GitHub and LinkedIn. No invented
metrics, client counts or testimonials.
