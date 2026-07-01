# Platform Notes

Use these notes when the user mentions an email service provider, CRM, automation platform, or template environment.

## Universal ESP assumptions

Unless the platform says otherwise:

- Use complete HTML with inline CSS.
- Avoid JavaScript.
- Avoid external CSS dependencies.
- Keep editable text as live text when possible.
- Use absolute image URLs hosted on a reliable CDN or ESP asset manager.
- Use platform merge tags only when the user confirms syntax.
- Use placeholders when syntax is unknown: `{{first_name}}`, `{{unsubscribe_url}}`, `{{cta_url}}`.
- Include plain-text fallback for production workflows.
- Do not hardcode unsubscribe URLs unless the user provides one.

## RD Station

General guidance:

- Prefer simple table-based HTML and inline CSS.
- Avoid relying on scripts or advanced CSS.
- Keep a clear unsubscribe placeholder or use RD's native footer/unsubscribe settings according to the account setup.
- Avoid overly complex nested modules if the email will be edited in the visual builder.
- If RD strips or modifies `<head>` styles, inline critical CSS and keep media queries as progressive enhancement only.

## Mailchimp

General guidance:

- Keep editable content blocks modular.
- Use Mailchimp merge tags only when requested or provided.
- Avoid custom code that conflicts with the builder.

## Klaviyo

General guidance:

- Use dynamic blocks carefully.
- For ecommerce flows, preserve product names, prices, images, and links as dynamic placeholders.
- Keep abandoned cart and browse abandonment copy behavior-aware but not creepy.

## HubSpot

General guidance:

- Use HubSpot personalization tokens only when known.
- Keep modules editable if the user is working inside the design manager.
- Consider smart content and lifecycle segmentation in strategy outputs.

## Salesforce Marketing Cloud

General guidance:

- Do not invent AMPscript.
- Use placeholders unless the user provides data extension fields and syntax.
- Mention QA for dynamic content and send classification.

## SendGrid/Postmark/SES/Mailgun

General guidance:

- Often used for transactional or API-triggered emails.
- Keep HTML robust and simple.
- Include a plain-text version.
- Use template variables safely and with fallbacks.
- For transactional messages, prioritize clarity and deliverability over promotional design.

## Braze/Iterable/Customer.io/ActiveCampaign

General guidance:

- Strategy outputs should include trigger, audience, timing, exit criteria, and suppression logic.
- Use platform-specific liquid/handlebars syntax only when confirmed.
- Recommend QA for personalization fallbacks and conditional blocks.
