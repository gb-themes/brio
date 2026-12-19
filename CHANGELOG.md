# Changelog

Notable changes to Brio. Versions follow [semantic versioning](https://semver.org/); below 1.0, a minor version may include breaking changes, marked **Breaking**.

## 0.4.2

- README: points to Brio Admin, the admin theme in the same look

## 0.4.1

- Components: five example blocks without a title are plain `div`s instead of `section`s, which clears the HTML checker's "Section lacks heading" warnings

## 0.4.0

- **Breaking:** the look introduced in 0.3.0 is withdrawn; Brio looks as it did before
  - Gone again: the slate title band, the slate, deep and sky bands, the picture wall, title strip and round pictures, the zigzag blog, the work tiles and the charcoal side block (`gb-pagehead`, `gb-band-slate`, `gb-band-deep`, `gb-band-sky`, `gb-wall`, `gb-strip`, `gb-rounds`, `gb-zig`, `gb-work`, `gb-side`, `gb-open`)
  - Montserrat and `assets/fonts/` are gone; titles use the device's own fonts again
  - Back: the hero's side picture, lead line, point and slide dots (`gb-hero-art`, `gb-hero-lead`, `gb-hero-point`)
- The hero and accent bands also carry a plain background colour: they are painted with `border-image`, which contrast checkers do not read, so they reported light text on the page colour
- Green and red status colours are deeper, so success and error text, badges, buttons and progress bars pass AA contrast (the brighter Bootstrap defaults gave 2.8:1 to 4.4:1)
- Carousel dots sit 12px apart, which gives each one the room a touch target needs
- Components: the hidden loading skeleton no longer repeats `aria-hidden`

## 0.3.0

- **Breaking:** `typography.html`, `blocks.html` and `states.html` are merged into a new Components page (`components.html`: `#type`, `#boxes`, `#presets`, `#states`), which also shows every Bootstrap 6 element live, with the code to copy and motion examples.
- **Breaking:** the three hero animations and `assets/media/` are gone; the hero shows still pictures, and its pause button went with them.
- **Breaking, new look:** Brio is now built from full-width bands, with open content instead of cards
  - Every inner page opens with a slate title band (`gb-pagehead`) holding the breadcrumb, title and lead
  - New bands `gb-band-slate` and `gb-band-deep` beside the accent band; panels can sit open (`gb-open`)
  - Titles carry one accent phrase everywhere; blog titles lead with their category
  - Tabs are a row of buttons, the active one filled with the accent
  - The side column (`gb-side`) is one charcoal block that rises into the title band
  - Blog posts run in a zigzag (`gb-zig`); work is shown as picture tiles with a charcoal caption (`gb-work`)
  - Titles are set in Montserrat, served with the theme as one 38 kB file (`assets/fonts/`, Open Font License)
  - Home page: a headline strip with arrow buttons, a wall of accent-tinted pictures (`gb-wall`), a sky band (`gb-band-sky`) with a title strip and round pictures (`gb-strip`, `gb-rounds`), then the feature, "How we work", blog and contact bands
  - Buttons, tabs and arrows have a raised bottom edge; blog pictures have an extruded side
  - The hero's side picture, lead line, point and slide dots are gone (`gb-hero-art`, `gb-hero-lead`, `gb-hero-point`); the jump-link rail moved to the left edge
- New logo mark, drawn by hand: a four-point spark with a dot. Favicon and home-screen icon follow.
- New pages: newsletter, blog page 2, RSS feed; every link in the demo now leads somewhere
- Demo notice in the corner (`<html data-gb-demo>`; remove the attribute on a real site) and the cookie banner switched on
- Footer credit line links to the source on GitHub
- "Read more", "Learn more" and "Tell me more" links name their subject for screen readers and search engines
- Smaller photo copies for small screens and small slots (640 px)
- Work, archive and search no longer show page numbers that led nowhere
- **Breaking:** the unused `assets/images/members/member-09.svg` to `member-14.svg` drawings are removed

## 0.2.2

- Motion: reading bar, button and picture motion, staggered reveals; off for people who ask for less
- Photos, hero loops with a pause button, a new logo mark and a brand page
- Legal, services, work and project pages; euros and German number format by default

## 0.2.1

- Favicons, search and sharing tags
- Colour-mode switch moved to a strip on the right edge
- Theme-neutral CSS moved into the shared `gb-base.css`

## 0.2.0

- **Breaking:** Brio became a studio portfolio: work, case study and contact pages replace the community page

## 0.1.0

- First release
