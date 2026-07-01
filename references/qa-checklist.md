# QA Checklist

Use this before final delivery or when auditing an email.

## Strategy QA

- [ ] Email type is clear.
- [ ] Primary goal is clear.
- [ ] Audience/segment is defined or reasonably inferred.
- [ ] One primary CTA dominates.
- [ ] Offer, deadline, and conditions are explicit when relevant.
- [ ] Message matches lifecycle stage.
- [ ] Transactional content is not buried under marketing content.
- [ ] Frequency and suppression risks are considered for flows.

## Copy QA

- [ ] Subject line is honest and specific.
- [ ] Preheader extends the subject.
- [ ] First screen communicates value.
- [ ] Paragraphs are short.
- [ ] CTA text is specific.
- [ ] No fake urgency or fake personalization.
- [ ] No unsupported claims.
- [ ] Terms and exclusions are not hidden.
- [ ] Plain-text version is readable when provided.

## Design QA

- [ ] Visual hierarchy is clear.
- [ ] Design still works with images blocked.
- [ ] Important information is live text.
- [ ] CTA is visible and tappable.
- [ ] Layout is not overloaded.
- [ ] Mobile reading path is simple.
- [ ] Dark mode risks are considered.

## HTML QA

- [ ] Uses table-based layout for structure.
- [ ] Critical CSS is inline.
- [ ] Container is responsive.
- [ ] Images use absolute URLs.
- [ ] Images include alt attributes.
- [ ] No JavaScript.
- [ ] No external stylesheet dependency.
- [ ] No unsupported browser-only layout reliance.
- [ ] Outlook conditional/VML fallback used if needed.
- [ ] Hidden preheader exists.
- [ ] Unsubscribe placeholder exists for marketing emails.
- [ ] All links are placeholders or valid absolute URLs.

## Accessibility QA

- [ ] Text size is readable.
- [ ] Contrast is sufficient.
- [ ] Link labels are descriptive.
- [ ] Reading order is logical.
- [ ] Layout tables use `role="presentation"` where practical.
- [ ] Color is not the only meaning cue.
- [ ] GIF/motion is non-essential or safe.

## Deliverability QA

- [ ] Sender identity is not misleading.
- [ ] Marketing email includes unsubscribe/preference path.
- [ ] No purchased/scraped list recommendation.
- [ ] Authentication is mentioned when deliverability is part of the request.
- [ ] Complaint, bounce, suppression, and list hygiene are considered for strategy.
- [ ] Transactional and marketing streams are not conflated.
