---
name: crypto
description: Implement or review cryptographic adapters. Use for password hashing, salts, random tokens, OTP, signatures, public key validation, symmetric encryption, key validation, secret config, and crypto-focused tests.
---

# Crypto

Use this skill before changing security-sensitive crypto code.

## Workflow

1. Read `references/crypto.md`.
2. Keep algorithms and keys explicit.
3. Validate key format and length at the boundary.
4. Test round-trips and failure modes without logging secrets.
