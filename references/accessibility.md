# Email Accessibility Reference

## Principles

Accessible email should be readable, navigable, understandable, and usable even when images are blocked or assistive technologies are used.

## Text

- Use live text for important content.
- Avoid long centered paragraphs.
- Use comfortable line-height.
- Keep paragraphs short.
- Avoid tiny legal text when the information is important.
- Use meaningful headings and section labels.

## Contrast

- Use strong contrast between text and background.
- Do not rely on color alone to show meaning.
- Make buttons readable in light and dark contexts.
- Check that secondary text is still legible.

## Links and CTAs

- Use descriptive link labels.
- Avoid `click here`.
- Make tap targets large enough for mobile.
- Do not make image-only buttons.
- If a button is an image, include a text link fallback nearby.

## Images

Use alt text based on image function:

- Informative image: describe the meaning.
- Product image: describe product/category enough to understand context.
- Decorative image: use `alt=""`.
- Logo: use brand name.

Avoid:

- Long alt text that reads like a paragraph.
- Empty alt text for meaningful images.
- Critical information only in images.

## Tables

- Use `role="presentation"` for layout tables.
- Avoid data tables unless needed.
- Keep reading order logical.

## Motion

- Avoid flashing or fast animation.
- Keep GIFs non-essential.
- Provide a static first frame that communicates the message.

## Language

- Use clear language.
- Avoid unexplained jargon unless the audience expects it.
- Match the language of the audience and links.
