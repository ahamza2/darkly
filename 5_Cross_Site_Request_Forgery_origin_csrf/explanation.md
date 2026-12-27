# Cross-Site Request Forgery: Origin Validation

## Finding

The profile settings endpoint accepts an authenticated form submission even when its `Origin` header is changed from the application's origin to `http://local.com`. The response redirects back to the settings page and includes the challenge flag in the `csrf_flag` query parameter. This indicates that the endpoint does not correctly restrict cross-origin state-changing requests.

## Evidence

The first screenshot shows the normal `POST /profile/me/settings` request and a successful response with the application's own origin:

![Baseline profile settings request](Resources/1%20take%20some%20post%20requist%20and%20his%20body%20and%20header.png)

The second screenshot shows the same request with `Origin: http://local.com`. The server still accepts it and returns the flag in the `Location` header:

![Settings request with a changed Origin](Resources/2%20change%20his%20origin%20he%20not%20proticted%20from%20csrf.png)

The flag shown in the redirect is:

```text
FLAG{csrf_4ny_0r1g1n_1s_w3lc0m3}
```

## Impact

If a victim is signed in, a malicious site may be able to cause their browser to submit a settings change with the victim's automatically attached session cookie. The screenshots demonstrate the server accepting a changed `Origin`; they do not, on their own, demonstrate a browser-based exploit.

## Remediation

- Validate `Origin` against an exact allowlist of trusted scheme, host, and port values. Reject missing or untrusted origins for state-changing requests.
- Use a cryptographically random, session-bound CSRF token and validate it on every state-changing request.
- Set session cookies with an appropriate `SameSite` policy as defense in depth; do not rely on it as the only CSRF control.
