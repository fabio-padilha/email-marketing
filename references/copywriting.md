# Email Copywriting Reference

## Subject lines

A good subject line is clear, honest, relevant, and specific. It should create a reason to open without misleading the reader.

Recommended patterns:

- Benefit: `A faster way to {{desired_outcome}}`
- Specific offer: `{{discount_or_bonus}} until {{deadline}}`
- Event/reminder: `Today: {{event_name}} at {{time}}`
- Curiosity with context: `The detail that changes {{topic}}`
- Problem-aware: `Still dealing with {{pain_point}}?`
- Product update: `New: {{feature_or_product}} is available`
- Transactional: `Your {{order/account/action}} is confirmed`

Avoid:

- Fake `RE:` or `FWD:`
- Misleading urgency
- Excessive emojis
- All caps
- Multiple exclamation points
- Vague clickbait
- Claims the email body cannot support

## Preheaders

The preheader should extend the subject line, not repeat it.

Good preheaders:

- Add a concrete detail.
- Clarify the value.
- Mention deadline or condition.
- Reduce ambiguity.

Avoid:

- `View this email in your browser`
- Repeating the subject word-for-word
- Empty preview text
- Random hidden characters without purpose

## Opening lines

The first visible line should answer: why now, why this, and why should the reader care?

Strong openings:

- `You can now {{action}} without {{pain}}.`
- `For {{audience}}, {{problem}} usually starts with {{cause}}.`
- `Your {{event/order/access}} is confirmed. Here are the details.`
- `This week, {{offer/update}} is available for {{segment}}.`

## Body copy

Use short paragraphs, bullets, and a clear hierarchy.

Preferred order:

1. Context
2. Promise
3. Supporting proof or details
4. CTA
5. Conditions/secondary information

Rules:

- One email, one main idea.
- One dominant CTA.
- Use specific nouns and verbs.
- Remove generic filler such as `in today's fast-paced world`.
- Prefer `See the options` over `Click here`.
- Write link text that makes sense out of context.

## CTAs

CTA labels should say what happens next.

Good CTA patterns:

- `Shop the offer`
- `Reserve your spot`
- `Access the guide`
- `Complete your setup`
- `Resume checkout`
- `View order details`
- `Start now`
- `See available dates`

Avoid:

- `Click here`
- `Submit`
- `Learn more` when a more specific action is possible
- Overly aggressive CTAs that mismatch the email type

## Tone by type

### Promotional

Direct, benefit-led, concise, persuasive.

### Premium

Confident, restrained, specific, elegant. Avoid sounding desperate.

### Transactional

Clear, calm, useful, direct. Avoid sales pressure.

### Lifecycle/nurture

Helpful, progressive, educational. One objection or belief shift per email.

### Reactivation

Respectful, low-pressure, preference-aware.

## Personalization

Use personalization only when it adds relevance.

Good personalization:

- Product browsed or purchased
- Category interest
- Lifecycle stage
- Location or language when appropriate
- Renewal date, event date, or account milestone

Avoid:

- First-name-only personalization with no relevance
- Creepy or overly specific behavioral references
- Incorrect dynamic fields without fallback

Use safe fallbacks:

- `{{first_name | default: "Olá"}}`
- `{{product_name | default: "o produto selecionado"}}`

## Plain-text version

Plain-text should be readable, not just HTML stripped badly.

Include:

- Short greeting/opening
- Core message
- CTA URL on its own line
- Important terms
- Unsubscribe/preferences link for marketing
