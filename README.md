# CarePlus Pharmacy — Demo Website

A complete, professional demo website for a pharmacy, built for Muhammad Ali's website-client sprint. Sample pharmacy name, products, prices, reviews and contact details are sample content, labelled "Demo website — sample content" on the site. Sample phone and WhatsApp: 0300-1234567. Prices are in Rs. No medical claims are presented as real; sample products are labelled and the site directs visitors to their doctor or pharmacist.

Live URL pattern: https://muhammadaliprofser.github.io/pharmacy-demo/

> This demo is a static preview. The client's final website will be built on WordPress with hosting, an admin panel and a database.

## Colour design — Slate Grey + Mint + White

| Role | Hex |
| --- | --- |
| Slate grey (primary) | #334155 |
| Deep slate (header strip, footer base) | #1E293B / #0F172A |
| Mint (accents, glass highlights) | #A7F3D0 |
| Light mint (chips, panels) | #D1FAE5 / #ECFDF5 |
| Deep mint green (buttons, WCAG AA with white text) | #047857 |
| Darker mint (button base shadow, links on light) | #065F46 |
| Ink text | #1E293B |
| White surface | #FFFFFF |

Bold but natural professional grading: solid professional buttons with a 3D base shadow, no neon or garish gradients, matching colours throughout, WCAG AA contrast for text and buttons in both themes.

## Features

- Sticky header with mega menu (closes on link click, Escape, outside click and toggle), breadcrumbs that follow the section in view, mobile menu.
- Layered 3D hero: real pharmacy photo, floating glass delivery/pharmacist cards with pointer parallax, magnetic main call to action (desktop pointer only). Headline, photo and both calls to action fit the first screen, including short viewports.
- Marquee strip, animated number counters, bento category grid with real photos.
- Product shelf: 14 sample medicine and health products with real photos (Unsplash, compressed, lazy loaded, alt text, gradient fallback) and prices in Rs; expanding search, category tabs with a gliding pill, sort (price/name), favourites filter, stock indicators (in stock / low / out), liquid-heart favourites saved on the device, tilt cards, empty state with reset.
- Quick-view product modal; recently viewed products rail with scroll snap and drag/swipe.
- Cart drawer with quantity controls, line totals, subtotal, delivery fee, grand total, and a free-delivery progress bar (free at Rs 2,000, otherwise Rs 150); sticky cart bar; WhatsApp order link with the full cart prefilled.
- Checkout form with validation, spam honeypot and button-to-progress confirmation; orders saved in localStorage; saved orders list with press-and-hold-to-confirm delete.
- Prescription upload design (front-end only): file input shows the chosen file name, size and a preview note; nothing is uploaded anywhere, with a clear sample note; validated name/phone and a prepared WhatsApp message.
- Health tips fan-out cards (general sample articles, not medical advice), delivery information panels, testimonials rail with avatars and drag/swipe.
- FAQ search plus accordion, contact form with validation and honeypot that prepares a WhatsApp message.
- Dark/light toggle with squash animation (saved), skeleton loading with smooth handoff, fluid typography with clamp(), focus rings, ghost buttons, toast stack, radial quick-action menu (round + button bottom-right: Call / WhatsApp / Order) offset so it never overlaps the cookie strip buttons, back-to-top progress ring, reduced-motion support, fully responsive on mobile, tablet and laptop.
- Slim full-width cookie strip, delayed, with right padding so the radial button never covers its buttons.
- SEO and sharing: meta title and description, canonical, Open Graph and Twitter cards with absolute URLs, Pharmacy JSON-LD, sitemap.xml, robots.txt, favicon and a 1200x630 og-image.svg. Content Security Policy meta allows Google Fonts and Unsplash only. Analytics is a placeholder comment only — no fake measurement ID. No secrets or keys anywhere in the front-end code.

## Skill-pack ideas used (ideas only, no repo code copied or run)

- mengto-3d-web-skills: layered hero depth, parallax glass cards, tilt, scroll-driven reveal.
- agami-design-skills: designed-not-generated layout, authored motion, one clear visual direction.
- oil-ui: single design north star, restraint, hierarchy before decoration.
- ui-ux-pro-max: design tokens, WCAG AA contrast, 44px touch targets, responsive breakpoints.
- walk-in: arrive at the place, end on an order action with a clear price list.
- marketing-skills: clear offer and pricing, schema markup, conversion-focused calls to action, honest sample-content labelling.

## Checklist status

- [x] index.html, privacy.html, terms.html, 404.html
- [x] sitemap.xml, robots.txt, favicon.svg, og-image.svg (1200x630), README.md
- [x] English only, no dead links, no placeholder hrefs
- [x] Privacy, terms and 404 match the colour design, with favicon and dark mode
- [x] Footer credit: "Demo website by Muhammad Ali — Web Developer"

## Publishing notes

- Host the folder on GitHub Pages (or any static host) so the live URL matches the canonical, sitemap and Open Graph URLs above.
- In GitHub Pages settings, enable **Enforce HTTPS** (Force HTTPS) so every visit uses the secure address.
- Analytics is a placeholder comment only; add the client's real measurement ID after launch. Never use a fake ID.
- Secrets never go in front-end code: no passwords, API keys or tokens in this folder or any public repository.
- Replace the sample name, photos, products, prices, reviews and phone number with the client's real details before launch. The final client site runs on WordPress with hosting, an admin panel and a database, so prescription uploads, orders and stock become real server-side features.
