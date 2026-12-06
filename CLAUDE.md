## Design Context

### Users
Small and midsize service businesses with a budget for AI — realtors, trades, accountants, law firms, clinics, agencies. Non-technical owners and operators who want AI working in the business, not theory.

### Brand
**wolfgrey.ai sells Agent Ready websites.** Always the brand voice ("we"), never a personal name. Sharp, practical, plain-spoken. Write "wolfgrey", one word, lowercase.

Since 2026-12-06 the funnel is website first and the homepage is the one landing page:
- **Offer:** the Agent Ready website (AI Transition Package): $7,500 build (three weeks, rescan in week four), then $499/month maintenance. Prices are shown on the page.
- **Three layers**, framed as slash commands: `/find`, `/understand`, `/act`.
- **Managed service** (agents run leads, calls, booking) is sold to maintenance clients via a $5,000 audit. It appears only once, in the FAQ.
- **Claims guardrail:** never promise rankings or placement in AI answers.

Headline: "Make your site ready for /agents". Primary CTA everywhere: Book a call → the `#book` section: a native four-question form that posts each submission as a row to a Google Sheet (Apps Script web app, `BOOK_ENDPOINT` in each page). Secondary action: the free scan at `/agent-ready/#scan` (until the $1 guide exists).

The old four-skills offer (`/implement`, `/grow`, `/build`, `/distribute`) is retired; `/services`, `/start`, `/lp`, `/lp2` and `/awaas` redirect to `/`.

### Aesthetic Direction
Modeled on fragment.ai: a framed, blueprint-like layout mixing dark and light surfaces.
- **Surfaces:** dark hero, audience band, how-it-works steps and comparison; light gaps (`/find`, `/understand`, `/act`), offer and price, FAQ and booking; dark closing footer.
- **Frame:** content sits inside a 78rem (1248px) frame with 1px side rails, widening up to 62vw / 96rem on ultrawide screens; full-bleed 1px rules separate sections; content is split into bordered cells.
- **Halftone imagery:** canvas dot fields. Hero = head-and-shoulders wolf character (`wolf-hero-dots.png`, local contrast baked in so the face reads) on a 5px stepped grid. Footer = the full wolfgrey team (`crew-dots.png`, from `crew.png`: raccoon, fox, wolf, bear, hawk and kitten) with the same processing, standing on the footer rule below the CTA. The team is drawn on a finer 3.5px grid so each face reads; the background lattice around it stays 5px. Nav logo = the white wolf-head mark (`wolf-mark-white.png`). The whole page background is digitized: every section has a faint 5px dot lattice (light dots on dark, ink dots on light) that thickens into soft clusters. Wolf fields reveal once (hero on load, footer on scroll). Everywhere, dots part around a mouse cursor with a faint red core (mouse only).
- **Large screens:** all sizes are in rem (hairlines stay 1px; text inside viewBox SVGs stays px). The root font size is `clamp(16px, min(1vw, 1.7778vh), 32px)`, so past a 1600 x 900 viewport the whole layout scales up proportionally instead of sitting small in the middle. Dot grids multiply their step by the same factor (`U` in `dotField`). Write new sizes in rem, never px.
- **Motion:** subtle, blueprint-like. Full-bleed section rules draw left to right, content cells fade up 14px with an 80ms stagger, feature `/commands` type in, the "Agent Ready for …" occupation is a dot-matrix word that dissolves out and resolves in (the real text stays in the DOM for layout and screen readers), compare bullets tick in, and pills press to 0.97. Use ease-out-expo/quart and never bounce. Everything is gated on the `.motion` class, which is skipped under `prefers-reduced-motion`.
- **Type:** Satoshi only (medium weight, tight tracking, moderate heading sizes). Commit Mono is reserved for slash commands (`/agents`, `/find`, `/understand`, `/act`) and step numbers.
- **Buttons:** rounded pills. Red filled for the primary CTA, outlined pills for secondary.
- **How it works:** four bordered step cells (call, build, prove, maintain) with Commit Mono step numbers.
- **No** case studies, client names, product links or footer link columns. Pricing appears only for the Agent Ready offer.

### Design Tokens
```
Dark:  --char #1B1919   --char-2 #232020   --on-char #F4F2F0   --on-char-2 #B9B3AE   lines rgba(255,255,255,.1)
Light: --paper #FBFAF9  --paper-2 #F4F2F0  --ink #1B1919       --ink-2 #57514D       lines rgba(10,10,10,.1)
Accent: --red #D12F2F (CTAs, slashes)   --red-bright #FF4D4D (caret, dots and markers on dark)

Fonts: Satoshi (everything), Commit Mono (slash commands only)
Pills: 999px radius, 44px tall. Small boxes: 6px radius.
```

The previous dark-theme site is preserved on the `archive/dark-site` branch.
