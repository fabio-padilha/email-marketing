# Responsive HTML Email Reference

## Core constraints

Email HTML is not browser HTML. Prefer conservative markup.

Use:

- Table-based layout for structure
- Inline CSS for critical styling
- `role="presentation"` on layout tables
- Absolute image URLs
- Width around 600px for main container unless otherwise specified
- `max-width:600px; width:100%;` wrappers
- `display:block; width:100%; height:auto;` on responsive images
- Button links as bulletproof table/VML patterns when Outlook support matters
- Conditional comments for Outlook where needed

Avoid:

- JavaScript
- Forms as primary interaction
- External stylesheets
- Complex CSS Grid/Flexbox as structural layout
- Positioning-heavy layouts
- Background video
- Image maps
- Web fonts without safe fallbacks
- Important text baked only into images
- CSS shorthand that some clients may mangle when critical

## Base document rules

- Include a hidden preheader near the top of the body.
- Use `<!doctype html>`.
- Use `meta name="viewport"`.
- Use `meta name="x-apple-disable-message-reformatting"`.
- Use reset styles for common client quirks.
- Use `mso` conditionals only when necessary.
- Keep CSS in `<style>` for responsive enhancements, but inline all critical styles.
- Use HTML entities carefully, especially in dynamic variables.

## Widths

Default:

- Outer background: `100%`
- Email container: `600px`
- Full-width images: 600px natural width when possible
- Mobile: container becomes `100%`
- Padding: 20-32px desktop, 16-24px mobile

## Mobile

Mobile-first priorities:

- Tap targets at least about 44px tall when possible
- Body copy around 15-17px
- Line-height around 1.45-1.65
- CTAs full-width or comfortably tappable
- Avoid multi-column layouts unless they stack cleanly
- Keep first CTA visible without excessive scrolling

Media query example:

```css
@media screen and (max-width: 600px) {
  .container { width: 100% !important; }
  .px { padding-left: 20px !important; padding-right: 20px !important; }
  .stack { display: block !important; width: 100% !important; }
  .center-sm { text-align: center !important; }
  .fluid-img { width: 100% !important; height: auto !important; }
}
```

## Outlook

Outlook desktop often uses the Microsoft Word rendering engine. Be conservative.

Use:

- Tables for structure
- Fixed widths on inner tables when needed
- Conditional comments for Outlook-specific wrappers
- VML for background images or rounded buttons if required
- `mso-line-height-rule: exactly;` where line-height matters

Avoid relying on:

- Border-radius on all elements
- Background images without VML fallback
- Advanced CSS selectors
- CSS transforms
- Complex floats or positioning

## Dark mode resilience

Dark mode behavior varies by client. The goal is resilience, not perfection.

Do:

- Use sufficient contrast in both light and dark contexts.
- Avoid transparent logos that disappear on dark backgrounds.
- Provide logos/icons that work on both backgrounds when possible.
- Use borders or background containers to preserve hierarchy.
- Avoid relying only on background color to define sections.
- Test inverted colors when critical.

Optional enhancement:

```css
@media (prefers-color-scheme: dark) {
  .dark-bg { background-color: #111111 !important; }
  .dark-text { color: #ffffff !important; }
}
```

Do not assume every client supports dark-mode media queries.

## Images

Rules:

- Use absolute URLs.
- Include dimensions where possible.
- Use `alt` text for informative images.
- Use empty alt text for decorative images.
- Compress images.
- Do not put all critical text in images.
- Plan for blocked images.

## Buttons

A button should still work if styling is partially stripped. The link must be real text.

Preferred:

- Table-based button
- Adequate padding
- Clear label
- Strong contrast
- Absolute URL

For Outlook, use a bulletproof button snippet when the brand requires rounded corners or background color consistency.

## Tracking and links

- Use absolute URLs.
- Add UTM parameters when requested.
- Keep visible link text descriptive.
- Test all links.
- Do not use URL shorteners unless the brand already trusts them.

## HTML final delivery checklist

Before delivering HTML:

- Preheader exists and is hidden.
- Main container is responsive.
- Critical CSS is inline.
- Images have alt attributes.
- CTAs are text links inside buttons.
- Marketing email includes unsubscribe placeholder.
- No JavaScript.
- No external CSS dependency.
- Works with images blocked.
- Plain-text fallback is available when production-ready output is requested.
