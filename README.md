# Kiranmai — Portfolio

A premium, fully responsive **multi-page portfolio** for **Kiranmai — Web Designer & AI-Powered Digital Marketing Specialist (6 years)**.

Hand-crafted static HTML, CSS and vanilla JavaScript. No frameworks, no bundler and no runtime dependencies — open `index.html` or deploy the folder as-is.

---

## Pages

| Page | File | What it covers |
| --- | --- | --- |
| Home | `index.html` | Hero with photo slider, stats, capabilities, growth funnel, featured-work slider, testimonial carousel, CTA |
| About | `about.html` | Story, timeline (2020–2026), skills, values, engagement models, CTA |
| Services | `services.html` | 8 web design services, 18 AI-powered marketing modules, AI approach, process, FAQ, CTA |
| Portfolio | `portfolio.html` | KPI cards, 9 filterable projects with case-study lightboxes, client story, CTA |
| Contact | `contact.html` | Availability steps, contact details, validated enquiry form, FAQ |

Shared header, footer, sprite, CSS and JS keep navigation, branding and behaviour consistent across every page.

---

## Highlights

- **Clean studio theme** — white and warm-grey surfaces, near-black type, one cobalt accent (`#1a36e2`), hairline borders and flat cards. No decorative gradients, no glass panels; photography carries the colour.
- **Name-first hero with a photo slider** — an oversized “Kiranmai” headline, role line and quick facts sit beside a three-photo slider (portrait, at work, process) with arrows, numbered tabs, play/pause and swipe support.
- **Work slider on the home page** — six featured projects in a horizontal, scroll-snap carousel with arrows, a live counter and a progress bar.
- **Multi-page architecture** with a shared sticky header, active-page navigation, full-screen mobile menu and footer.
- **8 web design services** — Website Design, WordPress, UI/UX, E-commerce, Landing Pages, Responsive Design, Website Development, Maintenance.
- **18 AI-powered digital marketing modules** — SEO, SEM, Google Ads, Meta Ads, Social Media, Content, Graphic Design, Email, WhatsApp, Video, Influencer, Affiliate, Analytics, Lead Generation, CRM, Automation, Performance Marketing and AI-Powered Digital Marketing — filterable by group.
- **AI-powered marketing, human-directed** — AI is woven through research, content generation, predictive targeting and reporting, with a dedicated “AI speed. Human judgement.” band on Services and AI touchpoints across the home page, About skills and timeline.
- **Filterable portfolio** with 9 projects. Each opens a case-study lightbox with services and results.
- **Infographic-led content** — animated stat counters, a 360° funnel, KPI cards with sparklines, process steps, skill bars, engagement models and comparison-style cards.
- **Testimonial carousel** with autoplay, arrows, dots, swipe support and keyboard-friendly controls.
- **Contact form** with inline validation, honeypot spam trap, success state, reset, and service pre-selection from `?service=` links.
- **Photography** — 29 free Pexels photos across heroes, people, services, projects, backgrounds and avatars. See [`CREDITS.md`](CREDITS.md).
- **SEO ready** — unique descriptive title/meta per page, canonical URLs, Open Graph + Twitter cards, JSON-LD `ProfessionalService` schema, `robots.txt` and a five-page `sitemap.xml`.
- **Accessible** — skip link, visible focus rings, labelled controls, ARIA state on menus/filters/lightbox, focus trapping in the lightbox and a no-JS fallback (content stays visible without JavaScript).
- **Motion that respects the user** — scroll reveals, counters, skill bars, the marquee and slider autoplay are disabled for `prefers-reduced-motion`; the hero slider also pauses on hover, keyboard focus and when the tab is hidden.

---

## Run locally

Everything is static, so double-clicking `index.html` works. For the most accurate environment (and to avoid any `file://` restrictions), serve the folder:

```bash
cd Portfolio
python3 -m http.server 4173
```

Then open <http://localhost:4173>.

---

## Editing and rebuilding

The root `index.html`, `about.html`, `services.html`, `portfolio.html` and `contact.html` are **generated files**. They are what you deploy, but they are assembled from the sources in `.build/`:

```
.build/
├── build.py                 # assembles the five pages (shared head/header/footer + page bodies)
├── pages/                   # the <main> content for each page
│   ├── home.html
│   ├── about.html
│   ├── services.html
│   ├── portfolio.html
│   └── contact.html
└── partials/
    └── sprite.html          # shared inline SVG icon sprite
```

To change shared chrome (nav, footer, metadata, lightbox, sprite), edit `.build/build.py` or `.build/partials/`, then rebuild:

```bash
python3 .build/build.py
```

To change page content, edit the matching `.build/pages/<page>.html` and rebuild. You can also edit the generated root HTML directly, but a later rebuild will overwrite those edits.

> Visitors never need Python or a build step. Only this source workflow does.

Styling is layered in this order on every page: `css/styles.css` → `css/pages.css` → `css/studio.css`. Put new colour/theme overrides in `css/studio.css` so they win the cascade; put new structural styles in `styles.css` or `pages.css`.

---

## File structure

```
Portfolio/
├── index.html                 # Home
├── about.html                 # About
├── services.html              # Services
├── portfolio.html             # Portfolio
├── contact.html               # Contact
├── css/
│   ├── styles.css             # Design system + shared sections + responsive + print/reduced motion
│   ├── pages.css              # Multi-page, photography and infographic layer
│   └── studio.css             # Clean studio theme (loaded last; white/cobalt overrides + slider styles)
├── js/
│   └── main.js                # Navigation, filters, carousels, hero + work sliders, lightbox, counters, form
├── assets/
│   ├── favicon.svg
│   ├── og-cover.png           # 1200×630 social share image
│   ├── og-template.html       # Source used to render og-cover.png
│   └── img/
│       ├── people/            # 4 photos
│       ├── projects/          # 9 photos
│       ├── services/          # 8 photos
│       ├── backgrounds/       # 3 photos
│       └── avatars/           # 5 photos
├── CREDITS.md                 # Pexels photo sources and license
├── robots.txt
├── sitemap.xml
└── .build/                    # Build sources (not needed by the live site)
```

`.build/` also retains the legacy single-page chunks (`part-*.html`, `styles-*.css`, `scripts-*.js`) for reference. Nothing there is linked from the site; the whole folder can be excluded from deployment.

---

## Photography and credits

All 29 photos are from **Pexels** and used under the [Pexels License](https://www.pexels.com/license/) — free for commercial use and modification, no attribution required.

Every file maps back to its Pexels ID in [`CREDITS.md`](CREDITS.md). The footer also links to that file.

- Photos are illustrative stock imagery, **not** photographs of Kiranmai or of real clients.
- To swap an image, keep the same filename and roughly the same aspect ratio (the HTML sets `width`/`height` to reduce layout shift), then replace the file.

### Hero photo slider

The home hero slider is built in `.build/pages/home.html` and uses three photos in order:

1. `assets/img/people/kiranmai-portrait.jpg` — the portrait that should be replaced with Kiranmai's real photo.
2. `assets/img/people/kiranmai-at-work.jpg` — a working/studio shot.
3. `assets/img/people/creative-team.jpg` — a process/team shot.

Each slide is a `<figure class="hero-slide">` with `data-caption`, `data-title` and `data-sub` attributes; edit those to change the caption shown under the photo. The numbered tabs are generated in markup, so add or remove a slide, tab and `figure` together (or trim to two slides by deleting the third of each). The slider auto-advances every six seconds, pauses on hover/focus, and includes a play/pause control plus `prefers-reduced-motion` support.

### Home work slider

The featured-work rail is a native horizontal scroll-snap carousel. Each card is an `<article class="project-card work-slide">` inside `[data-work-slider]`; add or remove cards to change the count — the `01 / 06` counter and progress bar update automatically from the DOM.

---

## Before you launch — replace these

The site is fully functional, but several details are placeholders and **must be updated with real information**.

### 1. Contact form endpoint (important)

By default the form runs in **front-end demo mode** — it validates, shows the success state, but does **not** send an email. To receive real messages, edit `js/main.js`:

```js
var FORM_ENDPOINT = ""; // ← put your Formspree / Basin / Getform endpoint here
```

Example:

```js
var FORM_ENDPOINT = "https://formspree.io/f/your-form-id";
```

Any service that accepts a `POST` of `FormData` and returns a 2xx response works. Until then, visitors should use the phone, email or WhatsApp buttons.

### 2. Phone and WhatsApp

The supplied number was **`678367468`** (9 digits). The site currently uses:

- Display: `678367468`
- Links: `tel:+91678367468` and `https://wa.me/91678367468`

Replace these with the **full international number** in `.build/build.py` (`PHONE_DISPLAY`, `PHONE_TEL`, `WHATSAPP`), the contact page body (`.build/pages/contact.html`) and the JSON-LD block, then rebuild. Search for `678367468` across the project to catch every occurrence.

### 3. Email address

`hello@kiranmai.design` is a placeholder. Replace it in `.build/build.py` (`EMAIL`), the contact page body and JSON-LD.

### 4. Domain, canonical and social previews

The site assumes **`https://kiranmai.design/`**. Update it in:

- `.build/build.py` → `SITE` (canonical, `og:*`, Twitter, JSON-LD `url`/`image`)
- `robots.txt` → sitemap URL
- `sitemap.xml` → every `<loc>`
- `assets/og-template.html` → the URL line, then regenerate the cover (see below)

### 5. Real projects and testimonials

The 9 portfolio projects, client names, quotes and metrics are **sample content written to demonstrate the layout**. Replace them with real work before publishing. For each project card, update:

- the visible title/category
- `data-category` (`web`, `brand`, `graphic` or `marketing`) for filtering
- `data-title`, `data-cat`, `data-description`, `data-services`, `data-result` (used by the lightbox)
- the project image in `assets/img/projects/`

The five testimonials are also sample copy — swap the quote, name, role, tag and avatar.

### 6. Social links

There are intentionally no fake social URLs. If you want Instagram / LinkedIn / Behance links, add them to the footer contact column with real destinations.

### 7. Analytics (optional)

Nothing is tracked by default. Add your analytics snippet (Google Analytics, Plausible, etc.) just before `</head>` in `.build/build.py` and rebuild.

---

## Regenerating the social cover

`assets/og-template.html` is a standalone 1200×630 page. Render it with headless Chrome:

```bash
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
  --headless=new --disable-gpu --hide-scrollbars \
  --force-device-scale-factor=1 --window-size=1200,630 \
  --virtual-time-budget=6000 \
  --screenshot="assets/og-cover.png" \
  "file://$PWD/assets/og-template.html"
```

Fonts load from Google Fonts in the template, so run this while online. Regenerate the image if you change the name, colours or tagline.

---

## Customisation guide

### Colours and fonts

Edit the custom properties at the top of `css/studio.css` (`:root`):

```css
--bg: #ffffff;
--bg-deep: #f3f3ee;
--bg-soft: #fafaf6;
--border: #e3e3da;
--text: #0e0e0c;
--muted: #57574f;
--accent: #1a36e2;
--font-display: "Inter Tight", "Inter", sans-serif;
--font-body: "Inter", "Segoe UI", sans-serif;
--font-serif: "Instrument Serif", Georgia, serif;
```

Most components derive from these tokens, so changing `--accent` and the surface tokens updates the whole site consistently. Fonts are loaded from Google Fonts in the generated `<head>`; system fallbacks are defined so the site still looks good offline.

### Navigation and pages

Navigation lives in `NAV` in `.build/build.py`. Each entry is `(key, label, href)`. The `key` must match the page's `<body data-page="…">` and the body fragment in `.build/pages/<key>.html`. Add or reorder pages there, add a `PAGES` metadata entry, then rebuild.

### Filters

- Marketing cards use `data-group="search|social|growth"` inside `#marketing`.
- Portfolio cards use `data-category="web|brand|graphic|marketing"` inside `#work-grid`.
- Filter buttons use `data-filter="…"`. The JavaScript scopes each filter group to its section automatically.

### Form fields and service prefill

The form posts `name`, `email`, `phone`, `service`, `message` and `company_url` (honeypot). Service options live in the `<select id="service">` in `.build/pages/contact.html`.

Links can prefill the select with a query parameter:

```html
<a href="contact.html?service=SEO">…</a>
```

Matching is case-insensitive with a tolerant partial fallback. All service/module links in the build currently map to a real option value.

### Lightbox data

Each `.project-card` carries the content used by the lightbox:

```html
data-category="web"
data-title="Nova Interiors"
data-cat="Website Design"
data-description="…"
data-services="UI/UX Design · WordPress · SEO"
data-result="+64% enquiries in 60 days"
```

---

## Testing checklist

Verified on Chromium with headless and in-app browser checks at **320, 360, 390, 414, 768, 1024, 1280 and 1440 px**:

- No real horizontal scrolling at any breakpoint (`scrollX` stays `0`; stray reveal transforms are clipped).
- Navigation switches to the full-screen menu at ≤1180 px and shows the desktop nav above it.
- All pages report **zero broken or pending images** and **zero console errors**.
- Mobile menu opens/closes, updates ARIA state, locks body scroll, closes on Escape and on link click.
- Marketing filters return 4 / 7 / 7 / 18; portfolio filters return 3 / 2 / 2 / 2 / 9.
- Hero photo slider: arrows, numbered tabs and swipe advance the photo, caption and active tab; autoplay pauses on hover/focus and via the play/pause button.
- Home work slider: arrows scroll the card rail, update the `01 / 06` counter and disable at each end; the rail also supports drag, touch and arrow keys.
- Carousel next / previous / dot navigation updates the active slide and counter.
- Portfolio lightbox opens with the correct title, category, image and result, then closes cleanly.
- Form: empty submit surfaces the required-field errors; valid submit shows the success state; reset clears everything.
- `?service=` prefill works for all 26 linked service values, including `Google Ads`.
- Every page has one `<h1>`, a unique title and description, canonical URL, OG/Twitter tags and valid JSON-LD.
- **Lighthouse (all five pages): 100 Accessibility, 100 Best Practices, 100 SEO.**
- All 56 rendered images load with correct dimensions; lazy-loaded below-the-fold images load on scroll.

Recommended before launch:

- [ ] Real form endpoint configured
- [ ] Full international phone/WhatsApp number
- [ ] Real email inbox
- [ ] Real domain in canonical, OG tags, JSON-LD, sitemap and robots
- [ ] Real projects and testimonials
- [ ] Open Graph image reviewed in a social preview debugger
- [ ] Analytics added (if desired)
- [ ] Lighthouse run on the deployed URL

---

## Notes

- Portfolio metrics (+64% enquiries, 5.2× ROAS, etc.), project names, testimonials and photos are illustrative sample content.
- Fonts come from Google Fonts; the site remains usable offline via system fallbacks.
- Deploy the root folder as static hosting (Netlify, Vercel, GitHub Pages, cPanel, S3 — anything that serves files). No server rewrites or router are required.
