---
name: mail
description: Implement or review outbound mail adapters. Use for SMTP configuration, mail provider boundaries, localized templates, subject/body rendering, domain-to-template mapping, test mail routing, and avoiding secret or token leakage.
---

# Mail

Use this skill when sending email from a domain workflow.

## Workflow

1. Read `references/mail.md`.
2. Keep templates outside domain logic.
3. Pass only required template data.
4. Test rendering and provider calls without real SMTP.
