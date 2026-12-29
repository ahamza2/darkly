# Leaked JWT Signing Secret

## Summary

This challenge demonstrates how exposing a JWT signing secret can undermine
authentication. If an application signs session tokens with a secret that is
available to users, a token's signature can no longer be trusted to prove that
the server issued it. A forged token may be accepted with privileges its
creator does not have.

## Challenge walkthrough

The screenshots below follow the local challenge investigation. They are
redacted copies: signing secrets, encoded JWTs, session cookies, and account
identifiers are hidden.

### 1. Find the exposed signing secret

Inspecting the client-delivered page source reveals a deployment comment that
exposes the JWT signing key. The value is redacted in this copy.

![Page source with the exposed signing key redacted](Resources/1%20after%20i%20login%20as%20student%20user%20in%20code%20searce%20he%20leake%20the%20secret%20it%20was%2042%20and%20is%2042network.png)

### 2. Inspect the browser session

The browser's Application panel shows that the application stores its session
in a cookie. The cookie value is intentionally hidden.

![Browser session cookie](Resources/2%20so%20i%20go%20to%20the%20application%20part%20in%20devlop%20console%20of%20google%20chrome%20and%20i%20get%20my%20session.png)

### 3. Understand the token claims

Decoding the current session token shows the JWT header and the kinds of claims
the application uses, such as subject, login, role, and expiration. The token
and signing material are redacted.

![JWT structure](Resources/3%20so%20as%20what%20you%20see%20the%20in%20for%20or%20data%20we%20need%20to%20create%20jwt%20is%20logint%20and%20role%20and%20sub%20and%20exp%20and%20algo%20is%20h256%20typ%20jwt%20.png)

### 4. Identify the elevated account

The profile page provides evidence of the account's elevated role. Account
identifiers are hidden in this copy.

![Elevated-role profile](Resources/4%20get%20the%20info%20from%20some%20god%20profile%20i%20found%20in%20platforme%20.png)

### 5. Demonstrate the signing weakness

In the authorized challenge, the proof of concept demonstrates that knowledge
of the exposed key lets a token be signed with claims the application treats
as elevated. The generated token and key are hidden here.

![JWT proof](Resources/5%20so%20i%20generate%20and%20jwt%20using%20this%20info.png)

### 6. Verify the impact

After the local challenge accepts the modified session, the profile displays
the elevated role. The cookie and its value are redacted.

![Elevated profile after the local session test](Resources/6%20i%20past%20the%20jwt%20in%20my%20session%20and%20i%20refrsh%20and%20i%20log%20and%20sophie.png)

The original screenshots in `Resources/` are retained unchanged for the local
challenge. They include sensitive token/session material; use only the
redacted copies above when sharing this write-up.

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