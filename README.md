# Premier Schools Exhibition (PSE) — Landing Page

> A fully responsive, multi-page landing website for the **22nd Edition of Premier Schools Exhibition** — India's largest school discovery event connecting parents with top boarding and day schools across major cities.

---

## ??? Live Preview

| Page | Description |
|---|---|
| `index.html` | Main landing page |
| `blog.html` | Blog listing / articles directory |
| `blog-detail.html` | Individual blog article detail view |

---

## ? Features

- **100% Pure HTML5 & Custom CSS** — Zero frameworks, zero JavaScript libraries
- **Figma-accurate Design** — Pixel-faithful replication of the official PSE Figma prototype
- **Fully Responsive** — Optimised for Desktop (1024px+), Tablet (768px), and Mobile (< 768px)
- **CSS-only Animations**
  - Hero image gallery columns scroll upwards infinitely via `@keyframes`
  - School logo marquee tickers animate left ? right continuously
  - Hover micro-interactions on cards, buttons, and gallery images
- **Pure CSS Video Modal** — Triggered using the `:target` pseudo-class; no JS required
- **Exhibition Slider Navigation** — Arrow buttons use HTML anchor links (`#ec-1`, `#ec-4`) with `scroll-behavior: smooth` on the overflow container
- **Mobile Swipe Sliders** — School category cards and exhibition cards use native CSS scroll snapping (`scroll-snap-type: x mandatory`)
- **Accessible** — WCAG 2.2 AA compliant; semantic HTML5, ARIA roles, skip-to-content link, keyboard-navigable

---

## ??? Project Structure

```
Frontend_task/
+-- index.html            # Main landing page
+-- blog.html             # Blog directory page
+-- blog-detail.html      # Blog article detail page
¦
+-- css/
¦   +-- styles.css        # Single unified stylesheet (~310 lines, BEM architecture)
¦
+-- js/
¦   +-- main.js           # Placeholder (no active JS — pure HTML/CSS only)
¦
+-- images/
    +-- logo_main.jpg     # PSE brand logo (used in navbar & footer)
    +-- hero_1.jpg        # Hero gallery image
    +-- hero_2.jpg        # Hero gallery image
    +-- hero_3.jpg        # Hero gallery image
    +-- parent_child.jpg  # Video promo / school cards image
    +-- blog_crafts.jpg   # Blog featured image
    +-- blog_student.jpg  # Blog card image
```

---

## ?? Design System

### Colours
| Token | Value | Usage |
|---|---|---|
| `--primary` | `#2d145c` | Brand purple — headers, nav, footer |
| `--primary-dark` | `#1b0a3a` | Deepened purple for gradients |
| `--primary-light` | `#f3e8ff` | Light lavender — card backgrounds, stats |
| `--accent` | `#f59e0b` | Amber gold — CTAs, highlights, badges |

### Typography
| Font | Weight | Usage |
|---|---|---|
| **Outfit** | 700, 800 | All headings (h1–h4) |
| **Inter** | 400, 500, 600 | Body text, labels, buttons |

### Breakpoints
| Breakpoint | Layout |
|---|---|
| `>= 1024px` | 3-column hero grid, 4-column schools grid, 3-column blog grid |
| `>= 768px` | 2-column layouts, 4-column stats, horizontal footer |
| `< 768px` | Full-width stacked, hero gallery hidden, swipe sliders active |

---

## ?? Page Sections — `index.html`

| # | Section | Key Feature |
|---|---|---|
| 1 | **Header / Navbar** | Fixed, brand logo, Register Now CTA |
| 2 | **Hero** | 3-col grid: headline + location badges, auto-scrolling image gallery, enquiry form |
| 3 | **Stats** | 4 laurel-wreath achievement cards |
| 4 | **School Logos Ticker** | Dual-row continuous marquee (left + right) |
| 5 | **Choose the School** | 4-card desktop grid ? swipe slider on mobile |
| 6 | **Promo Banner** | Pre-schedule highlight with CTA |
| 7 | **Exhibition Must-Visit** | 5-card horizontal slider with ? ? anchor navigation |
| 8 | **Video Promo** | Thumbnail banner ? pure CSS `:target` modal player |
| 9 | **Gallery** | Perspective ribbon with 6 scrollable image boxes |
| 10 | **Footer** | 4-column grid with offices, phone, socials, copyright |

---

## ?? Tech Stack

| Technology | Details |
|---|---|
| **HTML5** | Semantic elements: `<header>`, `<main>`, `<section>`, `<nav>`, `<footer>`, `<article>` |
| **Custom CSS** | BEM naming convention, CSS custom properties (variables), Flexbox, CSS Grid |
| **Animations** | `@keyframes`, `transition`, `scroll-snap`, `scroll-behavior: smooth` |
| **Fonts** | Google Fonts — Outfit & Inter (loaded via `@import`) |
| **Images** | JPEG assets, inline SVG icons throughout |
| **No Libraries** | No Bootstrap, Tailwind, jQuery, or any npm dependency |

---

## ?? Getting Started

No build tools or server required. Simply open in a browser:

### Option 1 — Open directly
```
Double-click index.html to open in your default browser
```

### Option 2 — Local dev server (recommended)

Using VS Code Live Server extension:
1. Right-click `index.html`
2. Select **"Open with Live Server"**
3. Browse at `http://127.0.0.1:5500/index.html`

Using Python:
```bash
python -m http.server 8000
# Then visit: http://localhost:8000
```

---

## ? Accessibility

- Skip-to-content link (`#main-content`) at the top of every page
- All images have descriptive `alt` attributes
- ARIA roles on landmark regions (`role="banner"`, `role="navigation"`, `role="contentinfo"`)
- `aria-label` on all icon-only buttons and interactive elements
- Form inputs use visible `<label>` elements (screen-reader only via `.sr-only`)
- Colour contrast ratio meets WCAG 2.2 AA (4.5:1 minimum)
- Keyboard-navigable slider and modal controls

---

## ?? Pure CSS Techniques Used

### Auto-scrolling Hero Gallery
```css
.hero__col {
  animation: scrollUp 22s infinite linear;
}
@keyframes scrollUp {
  0%   { transform: translateY(0); }
  100% { transform: translateY(-50%); }
}
```
> Cards are duplicated in HTML so the loop is seamless.

### Continuous Logo Marquee
```css
.ticker__track         { animation: tickerLeft 28s infinite linear; }
.ticker__track--reverse { animation: tickerRight 28s infinite linear; }
```

### Pure CSS Video Modal using :target
```html
<!-- Trigger -->
<a href="#video-modal">Play Video</a>

<!-- Modal -->
<div id="video-modal" class="modal"> ... </div>
```
```css
.modal        { opacity: 0; pointer-events: none; }
.modal:target { opacity: 1; pointer-events: auto; }
```

### Exhibition Slider Anchor Navigation
```html
<div class="exhibition__slider">
  <div class="exhibition-card" id="ec-1"> ... </div>
  <div class="exhibition-card" id="ec-4"> ... </div>
</div>
<a href="#ec-1">Prev</a>
<a href="#ec-4">Next</a>
```
```css
.exhibition__slider { overflow-x: auto; scroll-behavior: smooth; scroll-snap-type: x mandatory; }
.exhibition-card    { scroll-snap-align: start; }
```

### Mobile Swipe Slider (native CSS)
```css
.schools__slider-container { overflow-x: auto; scroll-snap-type: x mandatory; }
.schools__slider-slide      { flex: 0 0 calc(100vw - 40px); scroll-snap-align: start; }
```

---

## ?? Browser Support

| Browser | Status |
|---|---|
| Chrome 120+ | ? Fully supported |
| Firefox 121+ | ? Fully supported |
| Safari 17+ | ? Fully supported |
| Edge 120+ | ? Fully supported |
| iOS Safari 16+ | ? Fully supported |
| Android Chrome | ? Fully supported |

---

## ?? Screenshots

> Add screenshots of each page here once deployed.

```
screenshots/
+-- desktop-hero.png
+-- desktop-schools.png
+-- mobile-hero.png
+-- blog-page.png
```

---

## ?? License

This project is built for **SRV Media School Exhibition** as a frontend development submission.  
All content, branding, and event details are property of **Premier Schools Exhibition**.

---

## ?? Developer

**Anup Kumar**  
Frontend Developer — HTML5, Custom CSS, Responsive Design  
Built with pure HTML & CSS — No frameworks, no JS libraries, just clean code.
