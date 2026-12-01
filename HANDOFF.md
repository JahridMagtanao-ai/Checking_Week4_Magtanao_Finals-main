# Project Handoff: Pickleball Fun

**Student:** Magtanao
**Project:** Pickleball Fun: A Simple Website for Pickleball Beginners
**Live site:** https://jahridmagtanao-ai.github.io/Checking_Week4_Magtanao_Finals/index.html
**Pages:** `index.html` (Home), `about.html` (About), `services.html` (Rules), `media.html` (Gallery), `contact.html` (Ask Us)


* **Design Choice:** I utilized **CSS Grid for the primary layout** and **Flexbox for the components inside it**, because each tool fits the shape of the content it arranges.
  * **Grid** handles anything with rows and columns together. The whole page is a Grid (`.page`) with five rows: `auto auto 1fr auto auto` for header, divider, main, divider and footer. The `1fr` row takes all leftover height, so the footer stays at the bottom of the window on short pages without any height hacks. Grid also drives the home hero, the Ask Us layout, the split Listen and Watch area, and the card, gallery, video and form-row grids.
  * **Flexbox** handles content that flows in one direction: the header (logo left, menu right, wrapping on small screens), the nav link list, the inside of a card (title above text), the form (fields stacked), the radio choices, the lightbox controls and the audio block. Flexbox lets these items size to their own content and wrap when space runs out, which is what menus and form rows need.
  * I chose Grid over Flexbox for the card, gallery and video collections because a Grid track list is defined once on the container, so every item lines up in columns and rows. With wrapped flex items the last row stretches or misaligns. The collections use `repeat(auto-fit, minmax(min(100%, <size token>), 1fr))`, so the number of columns comes from the available width and not from fixed widths.
  * **Full-width sections with centered content:** each `.section` and the header use `padding-inline: max(var(--space-3), (100% - var(--size-container)) / 2)`. Backgrounds run edge to edge while the text stays inside a 68rem column. I need no extra wrapper `<div>` in the HTML for this.
* **Structural Flow:** Every page uses the same skeleton, so the outline reads the same from header to footer:
  1. **Skip link** (`.skip-link`) is the first focusable element. It is hidden above the screen until focused, then jumps to `<main id="main">`.
  2. **`<header class="site-header">`** holds the logo link and `<nav aria-label="Primary">` with the five page links. The current page has `aria-current="page"`.
  3. **Divider** (`<hr class="divider">`) separates the header from the content.
  4. **`<main class="page__main">`** holds `<section>` blocks, each named by its heading with `aria-labelledby`. Repeated items are `<article>` (cards, video cards). Images with captions are `<figure>` and `<figcaption>`. The Rules page is a real `<table>` with a `<caption>` and `scope` attributes, because the rules are tabular data.
  5. **Divider and `<footer class="site-footer">`** close the page with the copyright line.
  * Headings never skip a level: one `<h1>` per page, `<h2>` for sections, `<h3>` for items inside a section.

---

## 2. Design Token System (Exam Criteria: 12 pts)

* **Color Palette:** declared in `:root` at the top of `css/style.css`.
  * **Brand:** `--color-primary` `#177a42` (court green), `--color-primary-dark` `#12633a`, `--color-primary-light` `#e6f4ec`, `--color-accent` `#f5d90a` (pickleball yellow), `--color-accent-dark` `#d4ba00`.
  * **Surface:** `--color-bg` `#ffffff`, `--color-surface` `#ffffff`, `--color-surface-alt` `#f6faf7`, `--color-surface-dark` `#12633a` (header, footer, table head), `--color-border` `#cfe3d6`, `--color-border-input` `#6b7f73`, `--color-overlay` (the gallery pop-up backdrop).
  * **Text and state:** `--color-text` `#1f2a24`, `--color-text-muted` `#55655b`, `--color-text-inverse` `#ffffff`, `--color-error` `#b3382c`, `--color-focus` `#0b4f9c`.
  * **Why these values:** the original green `#1b8a4b` measured 4.39:1 on white, which fails the 4.5:1 WCAG AA minimum for normal text. I darkened it to `#177a42` (5.39:1). Headings use the darker `#12633a` (7.31:1), and body text `#1f2a24` is 14.84:1.
* **Typography:** `--font-family: system-ui, -apple-system, "Segoe UI", Roboto, Arial, sans-serif`. This stack uses the font already built into the visitor's device, so nothing has to download and text appears immediately, and Arial is the named fallback. Sizes are in `rem`, so they follow the visitor's browser font setting. The scale is `--fs-sm` 0.875rem, `--fs-base` 1rem, `--fs-md` 1.25rem, and three **fluid** sizes that grow with the viewport using `clamp()`: `--fs-lg` (1.25rem to 1.5rem), `--fs-xl` (1.375rem to 1.75rem) and `--fs-2xl` (1.75rem to 2.5rem). Fluid headings shrink on a phone and grow on a desktop with no media query. Line height uses `--lh-tight` 1.15 for headings and `--lh-normal` 1.6 for body text, plus `--tracking-tight` for heading letter spacing and `--fw-bold` for weight.
* **Spacing:** a scale from `--space-0` (0) through `--space-1` (0.25rem), `--space-2` (0.5rem), `--space-3` (1rem), `--space-4` (1.5rem) and `--space-5` (2rem). `--space-6` is fluid: `clamp(1.5rem, 1rem + 1.5vw, 2rem)`. It sets section padding, so sections get roomier as the screen widens.
* **Sizes and shape:** layout dimensions are tokens too: `--size-container` 68rem, `--size-prose` 65ch (readable line length), `--size-card` 16rem, `--size-thumb` 11rem, `--size-profile`, `--size-lightbox`, `--size-border`, `--size-border-thick` and `--size-focus`. Shape and motion tokens are `--radius-sm/md/pill/round`, `--shadow-sm/md`, `--transition` and `--lift`.
* **System Proof:** All styles are linked to these variables. Every colour, type size, space, radius, shadow, size and motion value in the component rules reads from `:root` through `var()`. Changing one token in `:root` updates every component that reads it, on all five pages at once:
  * `--color-primary` recolors links, the nav hover state, the divider stripe, the form choice border and the selected choice.
  * `--color-primary-dark` recolors headings, and `--color-surface-dark` recolors the header, footer, table head and video backgrounds.
  * `--color-accent` recolors the call-to-action button, the Ask Us menu button, the Close buttons and the card underline.
  * `--font-family` changes the typeface on every page, and `--space-*` and `--fs-*` change the rhythm and scale.
  * The two breakpoint values are documented as `--bp-sm` and `--bp-md`. CSS cannot read `var()` inside a media query, so the two `@media` rules repeat those values by hand, and a comment marks which token each mirrors.

---

## 3. Responsive Fluidity (Exam Criteria: 12 pts)

My layout is mostly **intrinsic**: Grid tracks use `minmax()` with `auto-fit`, text sizes use `clamp()`, and the content column is capped by `--size-container`. Because of that, most of the page adapts continuously and only two breakpoints are needed. `36rem` (576px) and `48rem` (768px) mark the two points where my content actually needs a different structure, not device names.

* **Mobile Breakpoint:** [< 768px] One column. The hero, Ask Us and split areas stay single column because their track is `minmax(0, 1fr)`. At `36rem` and below, the header stacks the logo above a centered menu, and the table text gets smaller. Cards, gallery tiles, videos and form fields flow by `auto-fit`: with `min(100%, size)` inside `minmax()`, a track can never be wider than the screen, so a 320px phone gets a single column and tiles move to two across as soon as two fit. The rules table scrolls sideways inside `.table-wrap` (`overflow-x: auto`, keyboard focusable), so the page itself never scrolls sideways.
* **Tablet Breakpoint:** [768px - 1024px] From `48rem` the hero, Ask Us layout and the Listen and Watch split become two equal columns (`repeat(2, minmax(0, 1fr))`), and the split's inner padding is recalculated so its outer edges still line up with the 68rem container. The card, gallery and video grids add columns on their own as the width allows.
* **Desktop Breakpoint:** [> 1024px] I did not add a third breakpoint. The tablet layout continues, and `--size-container` (68rem) keeps the content column a readable width while backgrounds stretch to the screen edges. The fluid `clamp()` sizes reach their maximum values, and `--size-prose` (65ch) keeps paragraphs from stretching across a wide screen.
* **Fluidity Check:** The site maintains design integrity without horizontal scrollbars. The safeguards are `minmax(0, 1fr)` and `min-width: 0` on grid children so long content cannot force a track wider, `max-width: 100%` and `height: auto` on images (the HTML also gives each image `width` and `height` attributes, so space is reserved before loading), `overflow-wrap: break-word` on `body`, and the table wrapper. I tested all five pages at 320, 360, 414, 576, 640, 768, 900, 1024, 1280, 1366, 1600 and 1920px and found no horizontal scrollbar at any width.

---

## 4. Accessibility & Performance (Exam Criteria: 12 pts)

* **Lighthouse Score:** **100/100 Accessibility** on the live GitHub Pages URL (the same run scored Performance 100, Best Practices 96 and SEO 100).
* **Compliance:**
  * **Skip link:** `<a class="skip-link" href="#main">` lets keyboard and screen-reader users bypass the menu. `<main>` has `tabindex="-1"` so focus really moves there.
  * **Landmarks:** one `<header>`, `<nav>`, `<main>` and `<footer>` per page, with `<nav aria-label="Primary">`.
  * **`aria-current="page"`** marks the active menu link, and an underline shows it visually, so the state is not conveyed by color alone.
  * **`aria-labelledby`** names every `<section>` after its heading and names the table region after its caption.
  * **`role="region"` with `tabindex="0"`** on the table wrapper makes the scrollable table reachable by keyboard.
  * **`aria-describedby`** connects each form field to its hint (name length, reply email, message length).
  * **Forms:** every field has a visible `<label>`. The Question or Request choice is a `<fieldset>` with a `<legend>`. Required fields use `required`, and name and email use `autocomplete`. Invalid fields get an error border only after the visitor interacts (`:user-invalid`).
  * **`aria-label="Close photo"`** on the gallery pop-up backdrop, which is removed from the tab order (`tabindex="-1"`) so keyboard users reach the real Close button.
  * **Tables:** a `<caption>`, `scope="col"` on column headers and `scope="row"` on row headers.
  * **Alt text strategy:** every `<img>` has descriptive alt text that says what the picture shows, for example "Two players ready for the ball during a doubles game" and "Two pickleball paddles and two yellow balls on a court". Video thumbnails describe what the link does: "Watch on YouTube: Doubles game video".
  * **Focus visibility:** a 3px `--color-focus` outline (`#0b4f9c`, 8.04:1 on white) on every focusable element, switched to the yellow accent inside the dark header and footer (5.16:1 on `#12633a`).
  * **Contrast (WCAG AA):** body text 14.84:1, muted text 6.18:1, green links 5.39:1 on white and 4.75:1 on the tinted hero, white text on the header 7.31:1, dark text on the yellow button 10.47:1, and the form field border 4.28:1 (above the 3:1 required for interface components).
  * **Motion:** `prefers-reduced-motion: reduce` turns off smooth scrolling and the hover lift animations.
  * **Fixes made during the audit:** the green was below AA contrast (4.39:1, now 5.39:1); a `<figcaption>` sat inside a link, which is invalid HTML, so the caption now sits beside the link in the `<figure>`; the Rules page jumped from `<h1>` to `<h3>`, which I corrected; and the pages had no skip link.
* ![Lighthouse Score Snapshot](assets/images/audit.png)

**Remaining limitations:** the Ask Us form uses `mailto:`, so it needs an email app on the visitor's device. YouTube videos are third-party content: on a local file path the page shows a thumbnail link, and on GitHub Pages a small script swaps each thumbnail for the real YouTube player.

---

## 5. BEM Component Index (Exam Criteria: 12 pts)

Classes follow `block__element--modifier`.

* **Block `site-header`:** page header with logo and menu.
  * **Elements:** `__logo`.
* **Block `site-nav`:** the primary navigation.
  * **Elements:** `__list`, `__link`.
  * **Modifiers:** `__link--active` (current page), `__link--cta` (yellow Ask Us button).
* **Block `skip-link`:** hidden link that appears on keyboard focus.
* **Block `page`:** the page-wide Grid.
  * **Elements:** `__main`.
* **Block `section`:** a page section with centered content.
  * **Elements:** `__intro`.
  * **Modifiers:** `--alt` (tinted background), `--hero` (home welcome gradient).
* **Block `hero`:** home welcome layout.
  * **Elements:** `__text`, `__profile`, `__lead`.
* **Block `card` and `card-grid`:** a content card and the grid holding cards.
  * **Elements:** `card__title`.
* **Block `photo`:** a figure with an image and caption.
  * **Elements:** `__image`, `__link`, `__caption`.
  * **Modifiers:** `--card` (gallery tile that lifts on hover).
* **Block `gallery`:** auto-fit grid of photo tiles.
* **Block `lightbox`:** the CSS-only photo pop-up that opens through `:target`.
  * **Elements:** `__backdrop`, `__panel`, `__image`, `__text`, `__title`, `__controls`, `__control`.
  * **Modifiers:** `__control--close` (yellow Close button).
* **Block `video`:** a 16:9 video thumbnail that becomes a player.
  * **Elements:** `__link`, `__thumb`, `__frame` (the YouTube iframe the script adds).
* **Block `video-feature`, `video-grid` and `video-card`:** the featured video, the grid of five videos, and one video item.
  * **Elements:** `video-card__title`.
* **Block `audio`:** the rally sound player.
  * **Elements:** `__player`.
* **Block `split`:** two-column area holding the audio and the featured video.
* **Block `table-wrap` and `table`:** the rules table and its scroll wrapper.
  * **Elements:** `table__caption`, `table__head`, `table__cell`, `table__foot`.
  * **Modifiers:** `table__cell--head` (row header cell).
* **Block `contact`:** the Ask Us two-part layout.
  * **Elements:** `__info`, `__list`.
* **Block `form`:** the question and request form.
  * **Elements:** `__group`, `__legend`, `__radio`, `__choice`, `__label`, `__field`, `__row`, `__col`, `__hint`.
  * **Modifiers:** `__field--area` (the message textarea).
* **Block `button`:** the main call-to-action button.
* **Block `divider`:** the gradient rule between header, content and footer.
* **Block `site-footer`:** page footer.
  * **Elements:** `__copy`.
