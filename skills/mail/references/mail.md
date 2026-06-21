# Mail Reference

Use this for email templates, localization, and outbound delivery adapters.

## Boundaries

Mail sending should be an outbound adapter behind an application port.

```ts
export abstract class MailPort {
  abstract send(message: MailMessage): Promise<void>;
}
```

Use cases decide when mail is sent. The mail adapter decides how it is rendered and delivered.

## File Shape

```text
outbound/mail/
  mail.adapter.ts
  mail.config.ts
  templates/
    welcome.template.ts
    password-reset.template.ts
  mail.mapper.ts
  mail.adapter.spec.ts
```

## Message Model

```ts
export interface MailMessage {
  to: string;
  subject: string;
  html: string;
  text?: string;
  metadata?: Record<string, string>;
}
```

Rules:

- Keep `from`, reply-to, provider IDs, and environment routing in config.
- Do not let use cases construct provider-specific payloads.
- Keep templates deterministic and testable.

## Templates

Rules:

- Keep subject and body generation together.
- Support localization explicitly when user-facing.
- HTML templates should have a text fallback where practical.
- Escape user-provided content.
- Do not include secrets directly; include short-lived links or codes when required.
- Keep branding in project-owned variables, not copied source-project names.

Template pattern:

```ts
export function renderWelcomeMail(input: WelcomeMailInput, locale: Locale): MailMessage {
  return {
    to: input.email,
    subject: translate(locale, 'welcome.subject'),
    html: renderHtml(input, locale),
    text: renderText(input, locale),
  };
}
```

## Delivery

Rules:

- Use provider SDKs or SMTP through a dedicated adapter.
- Configure timeout and retry policy.
- Use idempotency or provider message IDs when duplicate sends are risky.
- Do not retry permanent failures such as invalid recipient.
- Log message metadata, not full content.

## Environments

Rules:

- Route non-production mail to a sink or allowlist.
- Make sender identity environment-specific.
- Disable real delivery in tests.
- Keep provider credentials in secrets.

## Security And Privacy

- Never log reset tokens, one-time codes, or full message bodies.
- Keep links short-lived.
- Validate redirect targets for links.
- Avoid putting personal data in provider tags unless required and approved.

## Tests

Required tests:

- Template renders expected subject and safe body.
- Localization fallback behavior.
- User input is escaped.
- Adapter maps message to provider payload.
- Permanent provider failures are not retried.
- Non-production routing policy works.
