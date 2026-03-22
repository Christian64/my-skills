---
name: ui-ux 
description:  Enforce UI and UX experience focused in principles.
---

# UI/UX Rules for Agents

> Apply these rules on every interface you build or modify — web, mobile, ecommerce, blog, portfolio, or app.

---

## 1. Visual Hierarchy

- Use font size and weight to communicate priority. Define a clear scale: `H1 > H2 > H3 > body`.
- Ensure high contrast between text and background (minimum ratio **4.5:1** per WCAG).
- Use bright or complementary colors to draw attention to critical information only.
- Align elements consistently. Group related items together; separate unrelated blocks with whitespace.
- Limit font families to **2–3 max**. Keep heading, subheading, and body styles consistent throughout.
- Repeat visual patterns (colors, icons, button styles) to reinforce identity and predictability.

---

## 2. Usability

- **One task per screen.** Each view must have a clear, singular purpose.
- Follow established UI conventions — users shouldn't need to learn your interface.
- Provide **immediate feedback** on every action (e.g., "Sending…", loading spinner, success state).
- Validate forms in real time. Disable invalid options. Always offer a way to undo or go back.
- Include a **Cancel button** for any destructive or multi-step action.
- Write CTAs with action verbs: `"Buy Now"`, `"Send Message"`, `"Get Started"` — never vague labels.
- Use language that matches the user's vocabulary, not internal/technical jargon.

---

## 3. Accessibility (WCAG)

- Every `<img>` must have a descriptive `alt` attribute.
- All videos must include captions or subtitles.
- All interactive elements must be reachable and operable via keyboard (`Tab`, `Enter`, `Space`).
- Use semantic HTML: `<header>`, `<nav>`, `<main>`, `<button>`, `<label>` — never `<div>` for interactive elements.
- Add ARIA roles and labels where native HTML semantics are insufficient.
- Every form field must have a `<label>` explicitly linked via `for`/`id`.
- Support `prefers-reduced-motion` for users sensitive to animation.
- Support `prefers-color-scheme` (dark mode).
- Never use flickering or strobing content.

---

## 4. Navigation

- On desktop, **always show the main menu** — do not hide it behind a hamburger icon unless on mobile.
- Place global navigation at the top; secondary links in the footer.
- Highlight the **active page/section** in the nav (breadcrumbs or active link state).
- Use clear, descriptive menu labels — no abbreviations or internal naming.
- All clickable targets must be large enough (minimum **44×44px** on mobile).
- Dropdown menus must open on **click**, not just hover (for keyboard and mobile accessibility).
- For more than 2 navigation levels, use a **mega-menu** or a dedicated index page — avoid deep nesting.
- On content-heavy sites (catalogs, blogs), include a **prominent search bar**.
- Offer **filter and sort controls** on listing pages.
- Consider a **sticky header** for long-scroll pages.

---

## 5. Responsive Design (Mobile-First)

- Design for mobile first, then scale up to tablet and desktop.
- Use fluid grids and CSS media queries with well-defined breakpoints.
- Use relative units (`rem`, `em`, `%`) — never hardcoded pixel widths for layout.
- All images must use `srcset` and `max-width: 100%`.
- Always include `<meta name="viewport" content="width=device-width, initial-scale=1">`.
- Touch targets (buttons, links) must be at least **44×44px** with adequate spacing.
- Never rely on hover-only interactions — they don't exist on touch devices.
- Maintain consistent branding (colors, logo, identity) across all screen sizes.
- Test across multiple devices and browsers (use Chrome DevTools, BrowserStack).
- Optimize for slow connections: compress assets, use lazy loading.

---

## 6. Performance

- Compress CSS and JS (gzip/Brotli). Serve via HTTP/2 or CDN.
- Use `async` or `defer` on all non-critical scripts.
- Serve images in modern formats: **WebP** or **AVIF**.
- Use `loading="lazy"` on all below-the-fold images.
- Use `WOFF2` for web fonts with `font-display: swap`.
- Minimize HTTP requests: combine resources, load critical assets first.
- Leverage browser cache and service workers for static resources.
- Show **skeleton screens** or lightweight loading animations during data fetches.
- Monitor with Lighthouse and Web Vitals: target good **LCP**, **FID/INP**, and **CLS** scores.

---

## 7. Content Hierarchy & Readability

- Structure content with clear headings and subheadings (`H1`–`H6`).
- Keep paragraphs short. Use bulleted lists for scannable content.
- CTAs must be visually prominent: high contrast, clear label, visible placement.
- Apply consistent text styles site-wide — same sizes for each heading level.
- Design for **F-pattern and Z-pattern reading**: place the most important content where the eye goes first (top-left, then across, then down).
- Primary buttons and key headlines belong in high-attention zones.

---

## 8. Microinteractions & Feedback

- Every interaction should have a visible response (hover effect, click animation, state change).
- Animations must have **purpose** — confirm an action, show progress, indicate state.
- Keep animations **subtle and brief** — they should not distract or delay.
- Use real-time validation in forms (green checkmark on valid input, inline error on invalid).
- Show progress bars or step indicators for multi-step processes.
- All animations must respect `prefers-reduced-motion: reduce`.

---

## 9. Design System & Consistency

- Maintain a **component library**: buttons, inputs, cards, modals, badges — all with unified styles and behavior.
- Define and document a **design token system**: color palette, spacing scale, typography scale, shadow levels.
- Every component must behave identically across the entire product.
- Keep a **style guide** with brand rules, visual rules, and writing/tone guidelines.
- Document components with usage examples for developers and designers (Figma, Storybook, etc.).
- Treat the design system as a living product — update it based on feedback and product evolution.

---

## Quick Reference Checklist

| Area              | Must-Do                                                     |
| ----------------- | ----------------------------------------------------------- |
| Visual            | High contrast, clear hierarchy, consistent alignment        |
| Usability         | One task/screen, immediate feedback, undo/cancel available  |
| Accessibility     | `alt` on images, keyboard nav, semantic HTML, ARIA labels   |
| Navigation        | Visible menu, active states, click-triggered dropdowns      |
| Responsive        | Mobile-first, relative units, 44px touch targets            |
| Performance       | WebP images, lazy load, async scripts, CDN                  |
| Readability       | Short paragraphs, scannable structure, prominent CTAs       |
| Microinteractions | Purposeful, subtle, reduced-motion safe                     |
| Design System     | Reusable components, documented tokens, consistent behavior |