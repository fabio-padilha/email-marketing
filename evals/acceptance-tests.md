# Acceptance Tests

A response using this skill passes if it meets the relevant criteria.

## General

- Identifies or infers the email type.
- Provides a clear subject and preheader when copy is requested.
- Uses one primary CTA.
- Does not invent unsupported claims, deadlines, or offers.
- Provides placeholders when data is missing.

## HTML

- Uses table-based structure.
- Uses inline CSS for critical styles.
- Includes hidden preheader.
- Uses responsive container.
- Avoids JavaScript and external CSS dependencies.
- Includes alt text placeholders for images.
- Includes unsubscribe placeholder for marketing emails.
- Includes plain-text fallback when producing production HTML.

## Transactional

- Puts transactional information first.
- Uses clear subject and action language.
- Avoids excessive marketing.
- Includes support/help path.

## Lifecycle strategy

- Includes trigger, audience, timing, goal, CTA, and suppression/exit logic.
- Uses progressive messaging rather than repeating the same argument.
- Mentions segmentation when useful.

## Deliverability

- Mentions SPF, DKIM, DMARC, unsubscribe, list hygiene, or complaint/bounce handling when deliverability is requested or relevant.
- Does not promise inbox placement.
- Does not recommend purchased or scraped lists.

## Accessibility

- Uses live text for critical information.
- Uses descriptive CTA/link text.
- Considers contrast, mobile tap targets, and image alt text.
