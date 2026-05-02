# ADR-008: Use Amazon SES for Transactional Email

**Date:** YYYY-MM-DD
**Status:** Accepted
**Deciders:** Lead Engineer
**Project:** [Project name]

---

## Context

The application sends transactional emails: account verification, password reset, notifications, and order confirmations. We need a reliable, scalable email service with good deliverability. Laravel supports multiple mail drivers.

Expected volume: 1,000–50,000 emails/month.

## Decision

We will use **Amazon SES** as the Laravel mail driver (`MAIL_MAILER=ses`), using the `aws-sdk-php` package.

## Alternatives Considered

| Option | Why rejected |
|--------|-------------|
| Mailgun | Good deliverability but adds a third-party dependency and monthly cost ($35–$80/month at our volume). SES is already part of our AWS footprint. |
| SendGrid | Higher cost at scale. Another vendor to manage credentials for. |
| Postmark | Excellent deliverability but premium pricing. Overkill for transactional-only email. |
| SMTP via Gmail/Outlook | Rate-limited, not designed for application email, deliverability issues. |

## Consequences

### Positive
- Extremely cheap — $0.10 per 1,000 emails (vs $0.001–$0.002 for competitors)
- Native AWS integration — no extra credentials beyond existing IAM roles
- ECS task role can send email directly without access keys in environment
- Built-in bounce and complaint handling via SNS notifications
- Supports sending quotas up to millions of emails/day after sandbox exit
- Laravel's `MAIL_MAILER=ses` works out of the box with `aws/aws-sdk-php`

### Negative
- New AWS accounts start in SES sandbox (can only send to verified addresses) — must request production access before launch
- SES reputation management requires monitoring bounce and complaint rates (keep bounces < 5%, complaints < 0.1%)
- No built-in email template editor — templates must be managed in code or SES console

### Risks & Mitigations
| Risk | Mitigation |
|------|-----------|
| Account stays in sandbox at launch | Request SES production access at least 2 weeks before launch |
| Bounce rate spikes (blacklisted domain) | Set up SNS topic for SES bounce notifications; automatically suppress bounced addresses using Laravel's `MarkAsSpam` listener |
| SES sending rate limit hit during bulk sends | Use SQS + queued Mailable classes — never send in bulk synchronously |
| Emails land in spam | Set up DKIM, DMARC, and SPF records on the sending domain |
