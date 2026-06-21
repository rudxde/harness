# Crypto Reference

Use this for password hashing, tokens, signatures, random values, and encryption. Keep crypto behind small, testable adapters.

## Principles

- Prefer platform-approved libraries and algorithms.
- Do not invent protocols.
- Validate key sizes and encodings at startup.
- Keep secrets out of logs.
- Make rotation possible before it is urgently needed.
- Use constant-time comparison for secrets and signatures where applicable.

## Boundaries

Expose crypto through explicit ports:

```ts
export abstract class PasswordHasherPort {
  abstract hash(password: string): Promise<string>;
  abstract verify(password: string, hash: string): Promise<boolean>;
}
```

Use cases call ports. Adapters own algorithm details.

## Password Hashing

Rules:

- Use a password hashing algorithm approved by the project security policy.
- Include salt and parameters in the stored hash format.
- Tune cost parameters for production hardware.
- Never log raw passwords or hashes.
- Provide a path to rehash when parameters change.

If using PBKDF2, validate:

- Salt length.
- Iteration count.
- Digest algorithm.
- Derived key length.

## Random Values And Codes

Rules:

- Use cryptographically secure random bytes.
- Encode with URL-safe base64, hex, or decimal only when the UX requires it.
- Avoid modulo bias for numeric codes.
- Store only hashed one-time codes when possible.
- Apply expiry and attempt limits.

## Signatures

Rules:

- Verify algorithm, key type, and key length.
- Bind signatures to exact bytes or canonicalized payloads.
- Reject unsupported algorithms explicitly.
- Use key IDs for rotation.
- Keep public/private key parsing centralized.

## Encryption

Prefer authenticated encryption such as AES-GCM when available.

Rules:

- Use a unique nonce/IV per encryption under the same key.
- Authenticate associated data when context matters.
- Store algorithm, key ID, nonce, and ciphertext together.
- Validate key length at startup.
- Do not decrypt and ignore authentication failures.

Legacy modes such as CBC need a separate authentication strategy. Do not add new unauthenticated encryption.

## Key Rotation

Support:

- Active key for new writes.
- Previous keys for reads/verifications.
- Key IDs on encrypted or signed payloads.
- Removal after all old payloads expire or are migrated.

## Tests

Required tests:

- Known-valid hash verifies.
- Wrong password fails.
- Random outputs differ and have expected size/format.
- Invalid key size fails startup.
- Signature verification rejects tampered payloads.
- Encryption round trip works.
- Decryption rejects tampered ciphertext.
- Rotation reads old key and writes new key.
