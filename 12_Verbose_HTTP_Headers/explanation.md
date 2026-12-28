# Information Disclosure via Verbose HTTP Headers

<!-- > **Category:** CWE-200 (Exposure of Sensitive Information to an Unauthorized Actor)  
> **OWASP:** A05 — Security Misconfiguration  
> **Severity:** Low / Informational (enabler — not directly exploitable)   -->
> **Flag:** None — this is a misconfiguration challenge, not a flag challenge.

## Finding

Every response returned by the application carries debug and metadata headers
that should never reach clients in production:

```text
x-powered-by: Python/3.11 FastAPI/0.104 <- stack + exact versions
x-pocketbase: http://localhost:8090 <- backend database address
x-42-internal: campus=paris <- internal metadata
x-backup-exclude: data/private_notes.txt <- exact sensitive file path
```

On their own, none of these headers grants access to anything. Each one,
however, shortens the path to a real compromise elsewhere in the platform by
handing an attacker reconnaissance they would otherwise have to guess.

The application's own source comments confirm this is unfinished cleanup
rather than intended behaviour:

```html
<!-- TODO: remove debug headers before v1.4 release — wil -->
```

## Evidence

### 1. Dumping the response headers of the root route

```bash
curl -s -D - -o /dev/null http://localhost:4942/
```

Observed output (headers only, body discarded):

```text
x-powered-by: Python/3.11 FastAPI/0.104
x-pocketbase: http://localhost:8090
x-42-internal: campus=paris
```

- `x-powered-by` discloses the exact runtime and framework versions.
- `x-pocketbase` points at the PocketBase backend and its admin console (`/_/`).
- `x-42-internal` leaks internal naming/metadata used for fingerprinting.

### 2. Dumping the response headers of the `/backup` route

```bash
curl -s -D - -o /dev/null http://localhost:4942/backup
```

Observed output:

```text
x-backup-exclude: data/private_notes.txt
```

Even though the `/backup` request itself is denied (HTTP 403), the response
still discloses the exact path of a sensitive file that is deliberately kept
out of backups. That path is precisely the file targeted by the path-traversal
breach (see challenge 10).

## Why each header matters

| Header | Discloses | Feeds into |
|---|---|---|
| `x-powered-by: Python/3.11 FastAPI/0.104` | Web stack and exact version numbers | CVE lookup and targeted exploits against known FastAPI/Python bugs |
| `x-pocketbase: http://localhost:8090` | PocketBase backend address and admin console (`/_/`) | PocketBase administrative access / privilege escalation (challenge 09) |
| `x-42-internal: campus=paris` | Internal naming and metadata | Fingerprinting, inference of internal conventions |
| `x-backup-exclude: data/private_notes.txt` | Exact path of a sensitive file excluded from backups | Path traversal / LFI (challenge 10) — it literally names the file to target |

The clearest example is `x-backup-exclude`: it points straight at
`data/private_notes.txt`, the file the traversal breach exfiltrates.

## Related misconfigurations

The same "shipped the debug/insecure defaults" problem appears in two other
places, each of which independently enables a separate breach:

1. **Session cookie is not `HttpOnly`.**

   `document.cookie` returns the raw JWT, so any XSS can read and exfiltrate
the session token (demonstrated in the stored-XSS challenge). The source
comments flag it:

   ```html
   <!-- TODO: migrate session cookie to httponly=true — ticket #4201 -->
   ```

2. **PocketBase admin UI is reachable on `:8090/_/`.**

   The backend's superuser console is exposed on the network instead of being
bound to localhost. Combined with the admin credentials leaked through the
XXE challenge, this leads directly to database / privilege-escalation
takeover.

Together these form the platform's security-misconfiguration surface:
verbose headers, a non-`HttpOnly` auth cookie, and an exposed admin backend.

## Root cause

The application ships development defaults to production. Debug and metadata
headers, framework version banners, and internal paths are emitted by the
framework and by application code without being stripped at the reverse proxy
or in the app itself. The same "temporary" debug settings survive into
production because nothing in the release pipeline enforces their removal.

## Impact

**Severity: Low / Informational.** No header here grants access by itself;
they are *enablers*, not exploits. However, each one removes guesswork from
an attacker's recon phase:

- **Security by obscurity, inverted.** The headers advertise exactly what an
  attacker would otherwise have to discover: the tech stack to attack, where
the database lives, and the name of a secret file.
- **Defence in depth.** A hardened service never discloses its stack,
  versions, internal hostnames/ports, or filesystem paths. Removing these
headers does not fix the deeper bugs, but it removes the free reconnaissance
that makes those bugs easy to find and chain.
- **Chaining.** In this lab the headers explicitly feed challenges 09
  (PocketBase access) and 10 (path traversal): one names the backend admin
console, the other names the exact file to read.

## Recommended fixes

- **Strip all non-essential response headers in production.** Remove
  `x-powered-by`, `x-pocketbase`, `x-42-internal`, `x-backup-exclude`, and
  any other `x-*-internal` / debug headers. Add them to the reverse proxy's
  response-header deny list so they cannot reappear.
- **Never place internal hostnames, ports, or filesystem paths in
  client-visible responses or HTML comments.** Treat comments and headers as
public.
- **Suppress framework version banners.** Disable or override `Server` and
  `x-powered-by` at the application or proxy layer.
- **Set the session cookie `HttpOnly` (plus `Secure` and `SameSite`)** so
  scripts cannot read the JWT — this closes the XSS-to-session-theft path.
- **Bind the PocketBase admin UI/API to localhost only** (behind the network
  boundary); never expose `:8090/_/` to clients.
- **Treat header output as part of the attack surface** in code review and
  CI: add a regression test that asserts the production response does not
  contain internal headers, version banners, or filesystem paths.

## Reproduction

```bash
# Root route — leaks stack, backend address, internal metadata
curl -s -D - -o /dev/null http://localhost:4942/

# /backup route — leaks the exact path of the sensitive file
curl -s -D - -o /dev/null http://localhost:4942/backup
```

No flag is associated with this challenge. It is documented because it is the
misconfiguration layer that makes challenges 09 and 10 easier to reach, and
because it demonstrates how debug defaults leak into production.
