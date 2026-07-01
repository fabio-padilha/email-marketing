# Deliverability and Compliance-Aware Reference

This skill provides practical deliverability guidance, not legal advice and not a guarantee of inbox placement.

## Authentication baseline

Recommend checking:

- SPF configured for the sending domain
- DKIM enabled for the sending domain
- DMARC published and aligned with the visible From domain
- Valid forward and reverse DNS for sending IPs when self-hosted or dedicated infrastructure is involved
- TLS where required by the sender platform/infrastructure
- Separate tracking/link domain alignment when the ESP supports it

For high-volume/bulk senders, recommend stronger controls:

- SPF + DKIM + DMARC
- DMARC aggregate reports
- Complaint monitoring
- Bounce processing
- Suppression lists
- Domain/IP warmup
- List hygiene
- Preference center
- One-click unsubscribe support where the ESP supports it

## Unsubscribe and consent

For marketing and subscribed messages:

- Include a visible unsubscribe link or preference link in the body.
- Do not hide or obscure unsubscribe.
- Do not make users log in just to unsubscribe unless legally/platform required and unavoidable.
- Honor unsubscribes quickly.
- Never recommend purchased, scraped, or non-consented lists.
- Avoid pre-checked opt-in boxes.
- Preserve suppression lists across migrations.

Transactional emails usually do not require the same marketing unsubscribe pattern, but must not be used as a loophole for promotional blasts.

## Sender reputation

Protect reputation by:

- Sending wanted mail to consenting recipients.
- Segmenting by engagement and lifecycle stage.
- Suppressing hard bounces.
- Managing soft bounces.
- Monitoring spam complaint rates.
- Reducing frequency for disengaged users.
- Running reactivation before suppression.
- Avoiding sudden volume spikes on new domains/IPs.

## Content risks

Content alone does not determine deliverability, but poor content can increase complaints and filtering risk.

Avoid:

- Misleading subjects
- Deceptive sender names
- Excessive punctuation and all caps
- Image-only emails
- URL shorteners
- Broken personalization tags
- Too many unrelated links
- Hidden text tricks
- Mismatched link domains
- Attachments in bulk marketing unless expected

## Infrastructure separation

When volume matters, recommend separating:

- Transactional mail
- Marketing/promotional mail
- Sales/user-to-user mail
- Support/operational mail

Separation can be by subdomain, DKIM domain, IP pool, ESP stream, or account depending on platform capability.

## Metrics to monitor

- Delivered rate
- Bounce rate
- Spam complaint rate
- Unsubscribe rate
- Click rate
- Click-to-open rate, with caution
- Conversion rate
- Revenue or goal completion
- Engagement by segment
- Inbox placement tests when available
- Domain reputation tools where available

Treat open rate carefully because privacy features and image proxying can distort it.

## Legal/compliance note

Rules vary by jurisdiction and industry. For regulated contexts, prompt the user to validate requirements with legal/compliance owners, especially around consent, health/financial claims, children, political content, cross-border data, and retention.

## Public references to monitor

- Gmail sender guidelines: https://support.google.com/mail/answer/81126
- Yahoo Sender Hub best practices: https://senders.yahooinc.com/best-practices/
