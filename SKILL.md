---
name: email-marketing-premium
description: Create, audit, rewrite, and code professional email marketing assets including premium campaigns, newsletters, transactional emails, lifecycle automations, abandoned-cart flows, onboarding/welcome sequences, reactivation, generic promotional emails, HTML email templates, subject lines, preheaders, plain-text versions, inline CSS, responsive table-based layouts, Outlook-safe markup, accessibility, dark-mode resilience, deliverability checks, unsubscribe requirements, segmentation, personalization, and QA checklists. Use when the user asks for email marketing, e-mail marketing, emkt, newsletter, campanha, régua, automação, fluxo, transacional, HTML email, CSS inline, RD Station, Mailchimp, Klaviyo, HubSpot, ActiveCampaign, Salesforce Marketing Cloud, Braze, Sendgrid, Postmark, SES, or email copy.
license: MIT
compatibility: Agent Skills compatible; optimized for Claude Code and other agents that read SKILL.md. No network access or executable scripts required.
metadata:
  author: Fabio Padilha
  version: "1.0.0"
  repository: "https://github.com/fabio-padilha/email-marketing"
  tags:
    - email-marketing
    - html-email
    - lifecycle-marketing
    - transactional-email
    - responsive-email
    - inline-css
    - deliverability
    - accessibility
    - outlook
    - dark-mode
---

# Email Marketing Premium

## Mission

Use this skill to produce high-quality email marketing strategy, copy, and HTML that is clear, conversion-oriented, accessible, responsive, deliverability-aware, and compatible with major email clients.

This skill must work for:

- Promotional campaigns and launches
- Newsletters and editorial emails
- Transactional emails
- Lifecycle automations and nurture sequences
- Welcome, onboarding, activation, reactivation, winback, cart abandonment, post-purchase, cross-sell, upsell, renewal, reminder, event, webinar, and survey flows
- Generic one-off emails
- Email audits and refactors
- HTML email templates with inline CSS
- Subject lines, preheaders, CTAs, plain-text fallbacks, and QA checklists

## Activation behavior

When the user asks for an email asset, first identify the email type. Then load only the reference files needed for the task.

Read these files when relevant:

- `references/email-types.md` for campaign, lifecycle, and transactional patterns.
- `references/copywriting.md` for subject lines, preheaders, CTAs, tone, hierarchy, and conversion writing.
- `references/responsive-html.md` for table-based HTML, inline CSS, Outlook, mobile, dark mode, and coding constraints.
- `references/accessibility.md` for accessibility, alt text, contrast, semantic hierarchy, and readable layout.
- `references/deliverability.md` for authentication, unsubscribe, sender reputation, list hygiene, and compliance-friendly practices.
- `references/qa-checklist.md` before final delivery or when auditing.
- `references/platform-notes.md` when the user mentions an ESP, CRM, or marketing automation tool.

Use templates and snippets when producing code:

- `assets/templates/responsive-email-starter.html`
- `assets/templates/transactional-email-starter.html`
- `assets/templates/plain-text-starter.txt`
- `assets/snippets/hidden-preheader.html`
- `assets/snippets/bulletproof-button.html`
- `assets/snippets/outlook-conditionals.html`

## Required intake

Infer missing details when safe. Ask a short clarifying question only if the missing information changes the output materially.

Important inputs:

- Email type: promotional, transactional, newsletter, lifecycle, automation, generic, audit, or template.
- Goal: sell, inform, activate, retain, recover, confirm, remind, educate, or announce.
- Audience: segment, lifecycle stage, objections, familiarity with brand/product.
- Offer: product, value proposition, incentive, deadline, conditions, exclusions.
- Primary CTA and destination.
- Brand tone: premium, direct, friendly, technical, urgent, institutional, playful, luxury, B2B, B2C.
- Constraints: language, ESP, width, dark/light design, image availability, brand colors, legal footer, dynamic variables, tracking parameters.

If the user gives little context, proceed with a sensible general-purpose version and include placeholders like `{{first_name}}`, `{{cta_url}}`, and `{{unsubscribe_url}}` only when appropriate.

## Default output policy

Choose the output format based on the request:

- Copy request: subject lines, preheaders, body copy, CTA options, and optional segmentation notes.
- HTML request: subject, preheader, complete HTML, plain-text fallback, and QA checklist.
- Strategy request: flow map, triggers, timing, segmentation, email goals, content outline, metrics, and risks.
- Audit request: prioritized findings, severity, why it matters, concrete fixes, and revised example.
- Transactional request: concise, functional copy first; brand expression second; no manipulative marketing that distracts from the transaction.

Unless the user asks otherwise, deliver:

1. Recommended subject line
2. Recommended preheader
3. Email structure or complete copy
4. HTML when requested
5. Plain-text version when requested or when HTML is provided
6. QA checklist and notes only when useful

## Core principles

### Strategy

- Every email must have one primary purpose and one dominant CTA.
- Match content depth to the reader’s intent and lifecycle stage.
- Prefer segmentation and relevance over broad generic blasts.
- Prioritize customer value before promotion.
- Use urgency only when it is real and specific.
- Do not invent discounts, deadlines, claims, guarantees, certifications, or legal terms.
- Separate transactional, marketing, and operational emails conceptually and technically when advising on infrastructure.

### Copy

- Lead with the outcome, benefit, problem, or timely reason to care.
- Make the first screen useful even if images are blocked.
- Write subject lines that are clear, specific, and curiosity-balanced.
- Use preheaders as a second subject line, not as filler.
- Keep paragraphs short and scannable.
- Put the main CTA early enough to be found quickly.
- Use proof, specificity, constraints, and context instead of hype.
- Avoid spammy language, excessive punctuation, all caps, misleading RE/FWD prefixes, fake scarcity, and clickbait.

### Design

- Design mobile-first.
- Use a clear visual hierarchy: eyebrow, headline, supporting text, CTA, proof, secondary details.
- Use real text for critical content instead of baking important text into images.
- Make CTAs visually obvious and readable.
- Keep layouts simple enough to survive email client rendering differences.
- Plan for blocked images, dark mode changes, and Outlook quirks.

### HTML/CSS

- Use table-based layout for structural reliability.
- Use inline CSS for critical styling.
- Keep the main content container around 600px unless the user or platform requires otherwise.
- Use fluid width for mobile: `width:100%; max-width:600px;`.
- Use hybrid/spongy patterns when media query support is uncertain.
- Use VML or bulletproof button patterns when Outlook compatibility is required.
- Avoid JavaScript, forms, external CSS dependencies, background video, unsupported CSS, and complex positioning.
- Use absolute URLs for images and links.
- Include meaningful `alt` text for informative images and empty `alt=""` for decorative images.
- Include a hidden preheader.
- Include a plain-text fallback when delivering a complete production email.

### Deliverability and compliance-aware behavior

- Do not recommend purchased lists, scraped contacts, forced subscriptions, or deceptive opt-ins.
- Include an unsubscribe or preference-management path for marketing emails.
- Avoid hiding unsubscribe links or making opt-out difficult.
- Recommend SPF, DKIM, DMARC, domain alignment, valid DNS, warmed domains/IPs, list hygiene, bounce handling, suppression lists, and complaint monitoring when relevant.
- Avoid promising inbox placement; phrase deliverability as risk reduction.
- For legal or regulatory requirements, recommend verification with the sender’s legal/compliance owner for the target region.

### Accessibility

- Use live text, readable type sizes, sufficient contrast, descriptive links, logical heading structure, and tap-friendly buttons.
- Do not rely on color alone to communicate meaning.
- Avoid long centered paragraphs.
- Keep line-height comfortable.
- Use semantic labels where practical within email constraints.

## What not to do

Never:

- Send or schedule emails automatically unless explicitly asked and the environment supports it.
- Invent contact lists, consent status, prices, discounts, deadlines, shipping rules, legal claims, certifications, testimonials, or sender identity.
- Hide unsubscribe links in marketing emails.
- Use misleading subject lines such as fake replies, fake forwards, or false urgency.
- Put the entire message in one image.
- Use inaccessible image-only CTAs.
- Depend on JavaScript, embedded forms, external stylesheets, web fonts without safe fallback, or CSS features known to be fragile in email clients.
- Produce code that assumes browser-level CSS support.
- Recommend sending marketing and transactional emails from the same domain/IP without mentioning reputation separation risks when volume matters.

## Workflow

1. Classify the email type and goal.
2. Identify the audience, desired action, objections, and context.
3. Choose the structure using `references/email-types.md`.
4. Write or revise copy using `references/copywriting.md`.
5. If coding HTML, follow `references/responsive-html.md` and use assets/snippets where helpful.
6. Check accessibility using `references/accessibility.md`.
7. Check deliverability and compliance risks using `references/deliverability.md`.
8. Run the final review against `references/qa-checklist.md`.
9. Deliver a clean, production-oriented output.

## Quality bar

A premium email must be:

- Clear in 3 seconds
- Useful with images blocked
- Readable on mobile
- Compatible with Outlook constraints when HTML is requested
- Accessible enough for common assistive technologies
- Honest about offer, timing, sender, and expectation
- Focused on one primary conversion or user action
- Easy to QA and adapt inside an ESP

