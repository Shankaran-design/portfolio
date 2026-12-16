# Product Designer Portfolio

A responsive, single-page portfolio starter for a Product Designer / UX/UI Designer. Built with semantic HTML, Tailwind CSS utility classes (via CDN), and a small custom CSS file.

## Files

```text
product_designer_portfolio/
├── index.html      # Page structure and Tailwind utilities
├── styles.css      # Custom typography, animations, project mockups and responsive styles
└── README.md       # Setup and customization guide
```

## Run locally

### Option 1: Open directly
Open `index.html` in a modern browser. An internet connection is required because Tailwind CSS is loaded from its CDN.

### Option 2: Use a local development server
From this folder, run:

```bash
python -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

## Built with

- HTML5
- Tailwind CSS CDN
- Custom CSS
- Small inline JavaScript for the current year

No build step or package installation is required.

## Page sections

1. **Hero** — role, positioning statement, location, availability and CTA.
2. **Metrics** — project count, experience and collaboration stats.
3. **Expertise marquee** — a scrolling strip of design capabilities.
4. **Selected Work** — Trichella, Trichella Leaderboard, VCare Products, Smart Business Analytics, Prabareddy and Custom PC Rental.
5. **How I Design** — Discover, Define, Explore, Design, Validate and Deliver.
6. **Expertise** — product thinking, UX design, UI design and product delivery.
7. **Experience** — professional timeline.
8. **Contact** — email, social links and collaboration CTA.

## Customize before publishing

Search `index.html` for the following placeholders and replace them:

- `Shankaran` — your preferred display name.
- `hello@example.com` — your real contact email.
- `href="#"` — your LinkedIn, Behance and resume URLs.
- Project cards — replace CSS-built visual mockups with actual project screenshots or thumbnails.
- Project descriptions — verify wording, project scope, your role and outcomes.
- Metrics — confirm that `24+`, `3.5+` and `5+` are accurate and supportable.

### Add project links

Each project card can be wrapped in an anchor pointing to its case study, for example:

```html
<a href="projects/trichella.html" class="project-card">
  <!-- project visual and description -->
</a>
```

Create a separate case-study page for each major project. Include the problem, context, role, constraints, process, key decisions, final experience and measurable outcomes where available.

### Add your font files

The design references **Technor** for display headings and **Supreme** for body/UI text. The current starter uses Georgia and Arial fallbacks until you add licensed font files.

1. Create a `fonts/` folder.
2. Add the appropriate `.woff2` files that you are licensed to use.
3. Uncomment and update the `@font-face` declarations at the top of `styles.css`.
4. Confirm the exact font weight names and files available in your font package.

Example:

```css
@font-face {
  font-family: "Technor";
  src: url("./fonts/Technor-Regular.woff2") format("woff2");
  font-weight: 400;
  font-display: swap;
}
```

## Design notes

- Visual direction: editorial, minimal and product-focused.
- Main background: warm off-white (`#F4F2ED`).
- Main text: charcoal (`#171715`).
- Accent: terracotta (`#E56B3F`).
- Display font: Technor (when supplied).
- Body/UI font: Supreme (when supplied).
- Responsive layouts are included for mobile and desktop.
- The marquee respects the user's reduced-motion preference.

## Production considerations

This is a static front-end prototype, not a CMS or a production application.

Before launch:

- Replace all placeholder links and contact details.
- Use optimized WebP/AVIF project images with meaningful alt text.
- Test keyboard navigation, contrast, focus states and screen-reader labels.
- Consider installing Tailwind locally and compiling/minifying CSS for production rather than relying on the CDN.
- Add analytics, SEO metadata, favicon and a custom domain if needed.
- Test on real mobile devices and current browsers.

## Content accuracy

Project visuals in this starter are CSS-generated illustrative mockups, not actual screenshots of completed work. Replace them with authentic project imagery. The metrics and project summaries are editable placeholders and should be verified before publishing.
