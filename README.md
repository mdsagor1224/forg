# Forge Strength Coaching — Landing Page Template

A single-page, SEO- and performance-tuned landing page for a personal
training / fitness coaching business, built with semantic HTML5, hand-written
CSS (no framework bloat), and a small vanilla-JS enhancement layer.

## What's inside

```
index.html                 Main page (edit copy, business details, links)
assets/css/styles.css      Source stylesheet (edit this)
assets/css/styles.min.css  Minified stylesheet (what index.html loads — 
                            re-minify after any edit, see below)
assets/js/main.js          Source script (mobile nav toggle, footer year)
assets/js/main.min.js      Minified script (what index.html loads)
assets/img/                Favicon, manifest icons, OG share image,
                            coach portrait (SVG + WebP/JPG fallbacks)
site.webmanifest           Web App Manifest (PWA install metadata)
robots.txt                 Crawler rules + sitemap reference
sitemap.xml                One-URL starter sitemap
```

## Before you launch — replace these placeholders

- Every instance of `https://www.yourdomain.com` (canonical tag, Open Graph,
  Twitter Card, and every `@id`/`url` field inside the JSON-LD `<script>` block)
- Business name, address, phone, email (appears in the footer, the contact
  section, and the `LocalBusiness` JSON-LD node)
- Social links (`sameAs` in JSON-LD and the footer icon links)
- Coach name/bio/certifications and the `Person` JSON-LD node
- The contact form's `action="/api/consult"` — point this at your form
  handler (Formspree, Netlify Forms, your own backend, etc.)
- `assets/img/og-cover.jpg` — swap in your own 1200×630 share image
- `assets/img/coach-portrait-*` — swap in a real photo; keep the same
  filenames/dimensions or update the `<picture>` markup and `srcset` widths

## Re-minifying after edits

The page loads `styles.min.css` and `main.min.js`, not the source files, so
re-run minification after any edit (Node.js required):

```bash
npx cleancss -o assets/css/styles.min.css assets/css/styles.css
npx terser assets/js/main.js -c -m -o assets/js/main.min.js
```

## Why there's no Bootstrap

The brief called for "optimized Bootstrap loading," but a full Bootstrap
build ships far more CSS than this single page uses, which directly hurts
the "no unused CSS" and Performance targets. Instead this template uses a
lean, hand-written CSS layer (~10 KB minified) with the same mobile-first,
grid/flexbox approach Bootstrap 5 encourages, so it's easy to extend but
starts from a much smaller footprint. If you specifically need Bootstrap
components elsewhere in a larger site, load it only on the pages that use it.

## Structured data

JSON-LD in `index.html` includes Organization, LocalBusiness +
ProfessionalService, WebSite, BreadcrumbList, FAQPage, and Person nodes.
The FAQ answers in the JSON-LD match the visible `<details>` FAQ content
word-for-word — keep them in sync if you edit the FAQ, since Google expects
structured data to match visible page content.

## Accessibility notes

- Skip-to-content link is the first focusable element on the page.
- The FAQ uses native `<details>/<summary>` — keyboard- and
  screen-reader-accessible with no JavaScript required.
- Mobile nav toggle is a real `<button>` with `aria-expanded`/`aria-controls`.
- Focus states use a visible 3px outline (`:focus-visible`) everywhere,
  including on the dark hero and footer.
- `prefers-reduced-motion` is respected globally.

## Performance notes

- Google Fonts are loaded with `preconnect` + `preload` and `font-display: swap`.
- A small critical-CSS snippet (header + hero) is inlined in `<head>` for a
  fast first paint; the full stylesheet loads right after.
- All non-hero images use `loading="lazy"`, explicit `width`/`height` to
  prevent layout shift, and a WebP source with a JPG fallback via `<picture>`.
- JS is loaded with `defer` and is under 1 KB minified.
