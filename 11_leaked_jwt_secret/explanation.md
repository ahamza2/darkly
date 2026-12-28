# Leaked JWT Signing Secret

## Summary

This challenge demonstrates how exposing a JWT signing secret can undermine
authentication. If an application signs session tokens with a secret that is
available to users, a token's signature can no longer be trusted to prove that
the server issued it. A forged token may be accepted with privileges its
creator does not have.

## Evidence and observation

The supplied screenshots document the investigation: a client-visible
configuration/comment leak, the structure of the application's JWT, and a
profile displaying the elevated role. The profile screenshot is included here:

![Profile showing the elevated role](<Resources/4 get the info from some god profile i found in platforme .png>)

Some of the other screenshots contain session-cookie or token material. They
are intentionally not embedded in this write-up; redact those values before
sharing the screenshots outside the local challenge environment.

## Impact

An attacker who can obtain the signing secret may be able to create a token
that the application accepts as another user or with an elevated role. This can
lead to unauthorized access to protected pages and administrative functions.
The impact depends on which claims the server trusts and how it checks
authorization.

## Root cause

- A signing secret was exposed in content delivered to the client.
- The application trusted authorization information carried in a JWT without
  adequately ensuring that the token was issued by a trusted server.

JWT claims are not encrypted by default. A signature protects their integrity
only while the signing key remains secret and the server validates the token
correctly.

## Remediation

- Remove signing secrets from client-visible code, comments, and static assets.
- Rotate the exposed key and invalidate existing tokens signed with it.
- Keep signing keys in server-side secret storage and use a strong,
  randomly-generated key.
- Verify the signature and relevant standard claims (including expiration,
  issuer, and audience) on every protected request.
- Derive roles and permissions from trusted server-side records rather than
  accepting client-controlled authorization claims as sufficient proof.
- Add regression tests that reject tokens signed with the exposed key and
  reject attempts to elevate privileges through token claims.

## Local challenge validation

The included `exploit.sh` is intended only for the local challenge instance
configured at `localhost`. Run it only in that authorized environment. A
successful result is the challenge application's elevated-role page; do not
reuse tokens or credentials against other systems.