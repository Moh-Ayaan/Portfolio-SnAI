# Mohammed Ayaan — Personal Portfolio

A spacious, terminal-inspired single-page personal portfolio built using **only vanilla HTML and CSS** for my first-year **Systems and AI (SnAI)** university viva.

There is **zero JavaScript**, no React, no Tailwind, no Bootstrap, no backend, and no build tools. Every layout, hover interaction, background grid, and typewriter reveal is written in plain, readable HTML and CSS.

---

## 1. Website Overview

| File | Purpose |
| --- | --- |
| `index.html` | Holds all content, page structure, semantic landmarks, and anchor links. |
| `style.css` | Controls colours, typography, bento grid layout, responsive breakpoints, and CSS-only animations. |
| `README.md` | This viva preparation guide explaining every HTML and CSS concept used in the site. |

**Sections in order:**
Navigation bar → Hero (with decorative `profile.txt` terminal window) → About me → Education → Technical skills → Currently exploring → Projects (featured Bash project + Guess the Number + Personal Portfolio) → Activities → Personal interests → Contact → Footer.

---

## 2. How to Run the Website

No installation or server is required.

1. Download or clone the folder containing `index.html`, `style.css`, and `README.md`.
2. Double-click **`index.html`** (or right-click → **Open With** → Chrome / Safari / Firefox).
3. To test offline typography fallback, disconnect from the internet and refresh: the browser automatically falls back from `JetBrains Mono` (Google Fonts) to your system monospace font (`ui-monospace`, `SFMono-Regular`, `Menlo`, `Monaco`, `Consolas`, etc.).

---

## 3. HTML Concepts Used

### 3.1 HTML File Structure
Every HTML document starts with a standard skeleton so the browser knows which version of HTML to use, how to decode characters, and how to scale on phones.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Mohammed Ayaan — Portfolio</title>
  <link rel="stylesheet" href="style.css">
</head>
<body id="top">
  ...
</body>
</html>
```

- **What it does:** Declares HTML5 (`<!DOCTYPE html>`), sets UTF-8 encoding, enables mobile scaling (`viewport`), and connects `style.css`.
- **Why it was used:** Without the viewport tag, mobile browsers shrink the desktop page instead of stacking it responsively.
- **How it affects the site:** Ensures crisp text, proper colours, and responsive layout across MacBook, tablet, and mobile screens.

### 3.2 Semantic HTML
Semantic tags describe the *meaning* of content instead of wrapping everything in generic `<div>` tags.

Tags used in `index.html`:
- `<header>` — Top bar containing the navigation.
- `<nav aria-label="Primary navigation">` — Main link menu.
- `<main id="main-content">` — Primary unique content of the page.
- `<section>` — Logical page bands (`hero`, `projects`, `contact`).
- `<article>` — Self-contained cards (`about`, `education`, `skills`, each project card).
- `<dl>`, `<dt>`, `<dd>` — Description list for Education (`Institution`, `Program`, `Year`).
- `<h1>`, `<h2>`, `<h3>` — Strict heading hierarchy (one `<h1>` for my name).
- `<footer>` — Closing credits at the bottom.

- **Why it was used:** Makes the code easier to read, helps screen readers navigate, and improves search-engine understanding.

### 3.3 Classes and IDs
- **IDs (`id="..."`)** uniquely identify one element on the page (used as scroll targets for navigation, e.g., `id="about"`, `id="skills"`, `id="projects"`, `id="contact"`).
- **Classes (`class="..."`)** group reusable styles applied to many elements (e.g., `class="card"`, `class="terminal-prompt"`, `class="project-card"`).

```html
<article id="about" class="card">
  <p class="terminal-prompt">$ cat about.txt</p>
```

- **Effect:** Clicking `About` jumps to `#about`, while every `.card` automatically shares the same dark surface, border, and padding.

### 3.4 HTML Anchor Links
Anchor links (`<a>`) navigate either inside the same page or out to external websites.

```html
<!-- Internal jump link -->
<a href="#projects">Explore projects</a>

<!-- External link (opens safely in a new tab) -->
<a
  href="https://github.com/Moh-Ayaan/bash"
  target="_blank"
  rel="noopener noreferrer"
>
  View Repository <span aria-hidden="true">↗</span>
</a>

<!-- Email link -->
<a href="mailto:ayaan.md8977@gmail.com">...</a>
```

- **`target="_blank"`** opens the link in a new browser tab so visitors do not lose the portfolio.
- **`rel="noopener noreferrer"`** prevents the newly opened tab from accessing or manipulating this page via the browser window object (a standard web security practice).
- **`mailto:`** opens the visitor's default email app pre-filled with my address.

---

## 4. CSS Concepts Used (Beginner → Intermediate → Advanced)

### Beginner CSS Concepts

#### 4.1 CSS Selectors
Selectors tell the browser *which* HTML elements to style:
- **Element selector:** `body { ... }`, `a { ... }` — targets all matching tags.
- **Class selector:** `.card { ... }` — targets every element with `class="card"`.
- **Descendant selector:** `.nav-links a { ... }` — targets links only inside `.nav-links`.
- **Adjacent sibling selector:** `.body-copy + .body-copy { margin-top: 1rem; }` — adds space only between consecutive paragraphs, not before the first one.
- **Universal selector:** `*, *::before, *::after { box-sizing: border-box; }` — resets sizing consistently everywhere.

#### 4.2 CSS Box Model
Every HTML element is rendered as a rectangular box made of four layers (inside → outside):
1. **Content** (text or child elements)
2. **Padding** (space between content and border)
3. **Border** (`1px solid var(--border-color)`)
4. **Margin** (space outside the border pushing away neighboring elements)

Setting `box-sizing: border-box` means padding and borders are counted *inside* an element's width instead of unexpectedly expanding it.

#### 4.3 Margin and Padding
```css
.card {
  padding: var(--card-padding); /* Inner breathing room: 24px–32px */
}

.project-featured {
  margin-bottom: var(--grid-gap); /* Outer space below the featured card */
}
```

- **Why:** Padding keeps text comfortably away from card borders; margin separates cards and sections cleanly without crowding.
- Also uses modern logical properties like `margin-inline: auto` (left & right) and `padding-block` (top & bottom).

#### 4.4 CSS Variables (Custom Properties)
Defined once in `:root` so every rule shares the exact same palette and spacing tokens.

```css
:root {
  --bg-main: #12141E;
  --bg-card: #1C2030;
  --accent-blue: #9DBBFF;
  --accent-purple: #C5A8FF;
  --accent-green: #A7D69A;
  --border-color: #303448;
  --nav-height: 72px;
}
```

- **Why it was used:** Changing one variable updates the colour or spacing everywhere on the site, avoiding typos and keeping colours consistent.
- **Effect:** `--nav-height` is even reused inside `calc(88vh - var(--nav-height))` and `scroll-padding-top` so the sticky header and hero always stay mathematically in sync.

---

### Intermediate CSS Concepts

#### 4.5 Flexbox
Flexbox arranges items cleanly in **one dimension** (a row *or* a column).

```css
.nav {
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
}
```

- **Where it is used:** Navigation bar, button groups, skill tags, terminal header dots, contact link contents, and footer.
- **Why:** `flex-wrap: wrap` lets navigation links rearrange naturally on narrow mobile screens with zero JavaScript.

#### 4.6 CSS Grid
CSS Grid arranges items in **two dimensions** (rows *and* columns). Instead of an unnecessarily complex 12-column system, this portfolio uses two simple, readable two-column grids:

```css
/* Asymmetrical rows: About + Education, Skills + Exploring */
.grid-asymmetric {
  display: grid;
  grid-template-columns: 1.4fr 1fr;
  gap: var(--grid-gap);
}

/* Balanced rows: smaller project cards, Activities + Interests */
.grid-even {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: var(--grid-gap);
}
```

- **`fr` (fraction unit):** Splits available space proportionally (`1.4fr 1fr` creates roughly a 58% / 42% bento split).
- **Effect:** Creates a curated asymmetrical layout on desktop that cleanly collapses to `grid-template-columns: 1fr` on tablets and phones.

#### 4.7 Positioning (`sticky`, `relative`, `absolute`, `fixed`)
- **`position: sticky; top: 0`** on `.site-header`: Pins the navbar to the top as you scroll while keeping its normal space in the page.
- **`position: relative`** on `.hero` and `.nav-links a`: Creates an anchor box so child `absolute` elements position themselves relative to that parent.
- **`position: absolute`** on `.hero-grid-bg`, `.nav-links a::after`, and `.terminal-list li::before`: Layers decorative elements (grid, hover underline, `>` bullet) precisely without disturbing text flow.
- **`position: fixed`** on `.skip-link`: Keeps the keyboard accessibility link off-screen until tabbed to.

#### 4.8 Pseudo-classes & Pseudo-elements
- **Pseudo-classes** target a *state* of an element:
  - `:hover` — lifts project cards, straightens the 3D terminal window, highlights borders.
  - `:focus-visible` — shows a crisp blue outline for keyboard users navigating with `Tab`.
- **Pseudo-elements** style a virtual *part* inside an element:
  - `::after` on `.nav-links a` creates the thin underline that scales from left to right on hover.
  - `::before` on `.terminal-list li` inserts the purple `>` prefix without cluttering `index.html`.

#### 4.9 Transitions
Transitions smoothly animate property changes between two states (like normal → hovered).

```css
.project-card {
  transition: transform 200ms ease, border-color 200ms ease, box-shadow 200ms ease;
}
```

- **Why:** Fast `180–240ms` transitions make interactions feel crisp and responsive instead of jarring or sluggish.

#### 4.10 Transformations
`transform` moves, scales, or rotates an element visually without pushing other elements around the page:
- `translateY(-4px)` — gently lifts hovered project cards and buttons.
- `translateX(3px)` — nudges repository links slightly right on hover.
- `scaleX(0)` → `scaleX(1)` — grows the navigation underline from the left edge (`transform-origin: left center`).
- `rotateX()` / `rotateY()` — applies subtle 3D tilt to the terminal window and project cards.

#### 4.11 Media Queries & Responsive Design
Media queries apply CSS rules only when the screen meets specific width conditions:

```css
@media (max-width: 1024px) {
  .hero-layout {
    grid-template-columns: 1fr; /* Stack hero columns vertically */
  }
}

@media (max-width: 768px) {
  .grid-asymmetric,
  .grid-even {
    grid-template-columns: 1fr; /* Stack bento cards into one column */
  }
}
```

Combined with **`clamp(min, preferred, max)`** (for fluid font sizes, padding, and gaps), the portfolio scales smoothly from large desktop monitors down to `390px` phones without needing separate mobile files.

#### 4.12 Reduced-Motion Accessibility
Some users enable **Reduce Motion** in macOS / Windows / Linux settings to avoid dizziness or visual fatigue.

```css
@media (prefers-reduced-motion: reduce) {
  html {
    scroll-behavior: auto;
  }

  .hero-grid-bg,
  .type-line,
  .hero-actions,
  .cursor {
    animation: none !important;
    clip-path: none !important;
    opacity: 1 !important;
    transform: none !important;
  }
}
```

- **Why:** Respects user accessibility preferences while keeping every single word immediately visible and readable.

---

### Advanced CSS Concepts

#### 4.13 CSS `perspective` (3D Depth)
Without `perspective`, a 3D rotation (`rotateY(-7deg)`) looks flat and squished. Adding `perspective` defines how far the virtual camera sits from the element:

```css
.terminal-stage {
  perspective: 1100px;
}

.terminal-window {
  transform: rotateY(-7deg) rotateX(3deg);
  transition: transform 240ms ease, border-color 240ms ease, box-shadow 240ms ease;
}

.terminal-stage:hover .terminal-window {
  transform: rotateY(0deg) rotateX(0deg) translateY(-2px);
}
```

- **Why it is on the parent (`.terminal-stage`):** Because hovering the outer stage straightens the tilted window smoothly without the hit-area jumping away under the cursor.
- **Effect:** Gives the hero terminal window subtle realistic depth that flattens cleanly on hover, and collapses to flat on tablets/phones where hover isn't primary.

#### 4.14 Gradient Masking (`mask-image`) & Animated CSS Grid
Instead of loading a background image or running JavaScript canvas particles, the hero background draws a faint grid with two CSS gradients and fades its edges with a radial gradient mask:

```css
.hero-grid-bg {
  background-image:
    linear-gradient(to right, var(--grid-line) 1px, transparent 1px),
    linear-gradient(to bottom, var(--grid-line) 1px, transparent 1px);
  background-size: 56px 56px;
  -webkit-mask-image: radial-gradient(ellipse 75% 70% at 50% 45%, #000 35%, transparent 100%);
  mask-image: radial-gradient(ellipse 75% 70% at 50% 45%, #000 35%, transparent 100%);
  animation: grid-drift 28s linear infinite;
}
```

- **How gradient masking works:** Where the mask is opaque black (`#000`), the grid shows through; where it fades to `transparent`, the grid smoothly disappears into `--bg-main` (`#12141E`).
- **Effect:** A subtle technical atmosphere behind the hero with zero hard edges and zero external image files.

#### 4.15 `@keyframes`, `clip-path` Typewriter, `steps()` & Delays
Classic CSS typewriter tutorials animate `width: 0` → `100%` with `overflow: hidden`. That can cause text wrapping glitches, layout shifts, or clipped descenders. Instead, this portfolio uses **`clip-path`**:

```css
@keyframes type-reveal {
  from {
    clip-path: inset(0 100% 0 0); /* Entire element clipped from the right */
  }
  to {
    clip-path: inset(0 0 0 0);    /* Fully revealed */
  }
}

.type-hero-name {
  /* 15 characters in "Mohammed Ayaan." → steps(15, end) */
  animation: type-reveal 380ms steps(15, end) 60ms both;
}
```

- **`clip-path: inset(top right bottom left)`:** Visually hides pixels from the right edge inward without changing the element's reserved width or height. That guarantees **zero layout shift** and **zero horizontal overflow**.
- **`steps(N, end)`:** Instead of sliding smoothly like a curtain, the animation jumps in `N` discrete equal steps—matching the exact number of characters in each monospace line so each letter pops in crisply.
  - `$ whoami` → `8` characters → `steps(8, end)`
  - `Mohammed Ayaan.` → `15` characters → `steps(15, end)`
  - `Learning to break and secure them.` → `34` characters → `steps(34, end)`
- **Staggered `animation-delay`:** Consecutive lines start only `50–70ms` apart instead of waiting for the previous line to finish. The entire hero completes in **~`660ms`** (under one second).
- **`animation-fill-mode: both`:** Keeps each line hidden during its short delay *before* typing starts, and permanently visible *after* typing finishes.
- **Finite blinking cursor:**

```css
.cursor {
  animation: cursor-blink 0.9s step-end 0.65s 5 forwards;
}
```

Starts right after the hero finishes typing (`0.65s`), blinks **5 times**, and settles in a solid stationary state (`forwards`) so it never distracts indefinitely.

---

## 5. Possible SnAI Viva Questions & Simple Answers

**Q1: Why didn't you use JavaScript or a framework like React?**  
A: The goal was a fast, lightweight, beginner-friendly portfolio that runs directly by opening `index.html` with zero build steps. Pure HTML and CSS can already handle smooth scrolling, responsive grids, 3D hover transforms, and timed typewriter animations cleanly.

**Q2: What is the difference between `<div>` and semantic tags like `<section>` or `<article>`?**  
A: A `<div>` has no meaning—it's just a generic box. Semantic tags tell browsers and screen readers what role the content plays (e.g., `<nav>` for navigation, `<main>` for the main content, `<article>` for independent cards like projects).

**Q3: When did you use Flexbox vs CSS Grid?**  
A: I used **Flexbox** for one-dimensional alignment (navbar links, button rows, tag lists, terminal window dots) and **CSS Grid** for two-dimensional layouts (the hero split, asymmetrical `1.4fr 1fr` bento rows, and the balanced 2-column project/activity rows).

**Q4: Why did you choose a two-column `1.4fr 1fr` grid instead of a 12-column grid?**  
A: A two-column grid produces the exact same asymmetrical bento look with much simpler, easier-to-read CSS. There are no `span-7` or `span-5` utility classes to track—just one clear rule.

**Q5: How does the sticky navigation avoid covering section titles when you click a link?**  
A: I stored the header height in `--nav-height: 72px` and set `scroll-padding-top: calc(var(--nav-height) + 24px)` on `html` (increasing it slightly on small screens where links wrap). The browser automatically stops scrolling just above each section heading.

**Q6: How does the typewriter animation work without JavaScript?**  
A: Each monospace line is an `inline-block` span animated with `@keyframes type-reveal`, which changes `clip-path: inset(0 100% 0 0)` to `inset(0 0 0 0)`. Using `steps(N, end)`—where `N` matches the exact character count—reveals one character per step, and small `animation-delay` offsets stagger all lines so the hero finishes in `660ms`.

**Q7: Why use `clip-path` instead of animating `width: 0` to `100%`?**  
A: `clip-path` hides pixels visually while keeping the element's full space reserved in the layout. That prevents sibling elements from jumping around (zero layout shift) and prevents horizontal overflow.

**Q8: What does `animation-fill-mode: both` do?**  
A: It combines `backwards` (applies the hidden starting keyframe during `animation-delay`) and `forwards` (keeps the text fully visible after the animation finishes).

**Q9: Why does the tilted terminal window look genuinely 3D?**  
A: Its parent `.terminal-stage` sets `perspective: 1100px`, which adds depth to the child's `rotateY(-7deg) rotateX(3deg)` transform. Hovering the parent smoothly resets both angles to `0deg`.

**Q10: How is the animated background grid created without images or `<canvas>`?**  
A: Two faint CSS `linear-gradient` lines (horizontal and vertical) tile every `56px`. A radial `mask-image` fades the edges into the `#12141E` background, and `@keyframes grid-drift` shifts `background-position` slowly over 28 seconds.

**Q11: What does `rel="noopener noreferrer"` do on external links?**  
A: When opening a page with `target="_blank"`, it blocks the external page from accessing this tab's JavaScript window reference and hides referrer info—standard security hygiene.

**Q12: What happens if a user enables "Reduce Motion" in their OS?**  
A: The `@media (prefers-reduced-motion: reduce)` block disables all animations, transitions, and smooth scrolling, showing every line immediately at full opacity with no transforms.

**Q13: What happens if Google Fonts cannot be loaded (offline)?**  
A: The font stack lists system monospace fallbacks (`ui-monospace`, `SFMono-Regular`, `Menlo`, `Monaco`, `Consolas`, `Liberation Mono`, `monospace`). The browser immediately renders using the closest installed monospace font without breaking layout or typography.
