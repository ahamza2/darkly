# Path Traversal — Internal File Disclosure

<!-- > **Category:** CWE-22 (Improper Limitation of a Pathname to a Restricted Directory) -->
> **flag:** `FLAG{d0t_d0t_sl4sh_4ll_th3_w4y_d0wn}`

## Finding

The `/projects/download` endpoint accepts a client-supplied `file` parameter and joins it directly to the base download directory without proper sanitization or canonical path validation. By supplying a relative traversal payload (`file=../private_notes.txt`), it is possible to read files outside the intended webroot/document folder, including an internal operations note and the recovery flag.

Along the way, two information disclosures assisted discovery:
1. A custom 404 page leaks internal route hints (`/robots.txt`, `/staff`, `/backup`, `/internal/config`, `/_/`).
2. A forbidden `/backup` request (HTTP 403) still leaks internal backup metadata via response headers (`X-Backup-Exclude`, `X-Backup-Dest`, `X-Backup-Archive`, etc.).

## Evidence trail

1. **Custom 404 page leaks path hints.**
   While enumerating URLs (e.g. `/ls`), the application returns a custom 404 page that explicitly hints at interesting paths (`/robots.txt`, `/staff`, `/backup`, `/internal/config`, `/_/`).
   This exposes the `/backup` route and helps guide further testing.

   ![Custom 404 page leaks path hints](Resources/1_Information%20Disclosure%20via%20Custom%20404%20Page%20%E2%80%93%20Hint%20List%20Leaks%20Sensitive%20Paths.png)

2. **Denied `/backup` request leaks backup metadata in headers.**
   Requesting `/backup` returns `403 Forbidden` ("Access to localhost was denied"), but the raw response still exposes internal backup configuration through headers:
   - `x-backup-exclude: backup.dat,backup.cfg`
   - `x-backup-dest: /srv/backup`
   - `x-backup-archive: /opt/pocketbase/pb_data`
   - `x-last-backup: 2026-12-01T00:00:00Z`
   - `x-pocketbase: http://localhost:8090`
   - `x-42-internal: campaigns-api`

   A denied request should not disclose internal paths or backup filenames.

   ![Denied backup request exposes metadata in response headers](Resources/2_Path%20Traversal%20%E2%80%93%20Localhost%20Access%20Denied%2C%20Response%20Leaks%20Backup%20Headers%20%28X-Backup-Exclude%20.png)

3. **Path traversal in `/projects/download` discloses internal ops note and flag.**
   Requesting:
   `/projects/download?file=../private_notes.txt`

   returns an internal note outside the public webroot containing:
   - a reminder to rotate the `pb_admin` password after the security audit,
   - a comment from `emilie` confirming that `/projects/download` joins paths without sanitizing,
   - the challenge flag: `FLAG{d0t_d0t_sl4sh_4ll_th3_w4y_d0wn}`

   ![Internal operations note disclosed by the vulnerable download feature](Resources/3_Internal%20Ops%20Note%20Disclosure%20%E2%80%93%20pb_admin%20Credential%20Hint%20%2B%20Path%20Traversal%20Hint%20%2B%20Flag.png)

## Impact

An unauthenticated/unauthorized file read via path traversal allows disclosure of internal notes, backup metadata, configuration files, and secrets readable by the application process. The leaked note also reveals an administrative account (`pb_admin`) password-rotation reminder and confirms unsafe path joining in `/projects/download`, increasing the risk of follow-on compromise. Additionally, verbose error pages and response headers leak internal routes and backup destinations even when access is denied.

## Recommended fixes

- Canonicalize each requested path (`os.path.realpath` / `Path.resolve()`) and verify it stays inside the allowed document root before reading; reject any path that escapes the base directory.
- Do not concatenate user-supplied filenames directly to filesystem paths; use an allowlist of document IDs or safe basenames only.
- Return generic 404/403 responses without internal paths, hints, or debug info.
- Strip backup and internal metadata from response headers (`X-Backup-*`, internal service URLs, etc.), especially on 403/404 responses.
- Run the service with least-privilege filesystem permissions so it cannot read sensitive files outside its dedicated document directory.
- Rotate any real credentials that may have appeared in exposed notes, and add regression tests for traversal payloads (`../`, encoded variants, absolute paths).