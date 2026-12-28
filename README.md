# Darkly — Web Security Learning Project

Darkly is a hands-on learning project for reviewing common web application security weaknesses in a deliberately vulnerable training application. This repository collects eleven challenge write-ups, supporting screenshots, and (where present) local helper scripts. Each write-up describes the observed issue, its security impact, and recommended mitigations.

> **Scope:** Use this material and any included scripts only with the authorized Darkly training instance running in your own lab. Do not test these techniques against public services, real accounts, or systems you do not own or have explicit permission to assess. Redact credentials, tokens, cookies, and other secrets before sharing evidence.

## Challenge index

| # | Topic | What the write-up documents |
|---|---|---|
| 1 | [Broken access control / IDOR](1_Broken_Access_Control/) | A profile lookup returns private profile data without verifying that the requester may view that account. |
| 2 | [Weak password-reset token](2_upprotected_Reset_password/) | A predictable reset token undermines the account-recovery flow and can enable account takeover. |
| 3 | [Unrestricted file upload](3_upnproticter_file_upload/) | The avatar upload accepts content that has not been safely validated as an allowed image. |
| 4 | [Stored cross-site scripting (XSS)](4_xss_vulnerability/) | Persisted comment content is rendered as executable markup; the write-up also discusses the moderation bot and session exposure. |
| 5 | [Cross-site request forgery (CSRF)](5_Cross_Site_Request_Forgery_origin_csrf/) | A state-changing settings request is accepted with an untrusted `Origin`; the evidence notes that this alone does not prove a browser-driven attack. |
| 6 | [Excessive data exposure](6_Excessive_Data_Exposure/) | The authenticated `/api/grades` response is scoped to the current student but includes internal fields the UI does not need. The write-up distinguishes this from BOLA. |
| 7 | [Privilege escalation / mass assignment](7_upgrade_role_to_cadet/) | A profile update accepts a protected role field, allowing a student to obtain elevated access. |
| 8 | [XML External Entity (XXE)](8_XML_External_Entity_xxe/) | XML import processing resolves external entities and exposes internal configuration. Treat the captured evidence as sensitive. |
| 9 | [PocketBase administrative access](9_access_pocket_base/) | The write-up documents how exposed service information and credentials from the preceding XXE challenge lead to database administration access. |
| 10 | [Path traversal — internal file disclosure](10_Path_Traversal/) | A client-controlled `file` parameter is joined to the download directory without canonicalization, allowing reads outside the webroot. Custom 404 pages and denied `/backup` headers leak route hints and backup metadata. |
| 11 | [Leaked JWT signing secret](11_Leaked_JWT_Signing_Secret/) | A JWT signing secret exposed in client-visible content lets a user forge tokens and escalate privileges. The write-up covers token structure, root cause, and key rotation. |

## How to use this repository

1. Run the deliberately vulnerable application only in the authorized local training environment described by the course materials.
2. Open a numbered challenge directory and read its `explanation.md` for the finding, evidence, impact, and defensive recommendations.
3. Use screenshots in each `Resources/` directory as supporting evidence. Review them for sensitive information before publishing or sharing.
4. Treat any `exploit.sh` or other helper as lab-only material; inspect it before use and do not point it at third-party systems.

Challenges 7–9 form a related chain in the documented lab: role escalation provides access used in the XXE scenario, and the configuration exposure described there supplies context for the PocketBase finding. Challenges 10 and 11 extend the theme of information disclosure: path traversal exposes internal notes and metadata (including credential hints), while the leaked JWT signing secret turns a single disclosure into full token forgery and privilege escalation. Each challenge remains a separate security lesson and should be assessed independently when validating a fix.

## Defensive themes

- Enforce authorization on the server for every requested object and privileged action; never treat hidden UI elements as access control.
- Return explicit response schemas containing only the data the client needs. Keep secrets and internal metadata out of API responses.
- Use cryptographically random, single-use, short-lived password-reset tokens and protect account-recovery workflows.
- Validate uploads by inspecting and safely re-encoding file content; store uploads so they cannot be executed as application code.
- Encode untrusted output, protect session cookies, use a strict Content Security Policy, and apply CSRF defenses to state-changing requests.
- Disable DTD and external entity resolution in XML parsers, and keep administrative interfaces and credentials isolated.
- Treat `robots.txt`, error pages, and route names as public information—not as security boundaries.
- Canonicalize user-supplied paths and verify they remain inside the intended root; reject traversal payloads (`../`, encoded variants, absolute paths).
- Strip internal metadata and backup configuration from response headers, especially on 403/404 responses, and never leak route hints in error pages.
- Keep signing secrets and credentials in server-side secret storage; rotate any exposed key and invalidate tokens signed with it.
- Verify JWT signatures and standard claims (expiration, issuer, audience) on every protected request, and derive roles from trusted server-side records rather than client-controlled claims.
- Add regression tests for authorization, response-field allowlists, parser settings, path canonicalization, header sanitization, token validation, and security-sensitive workflows.

## Repository layout

- `1_.../` through `11_.../` — numbered challenge reports and available lab materials.
- `Resources/` — screenshots and other evidence associated with individual challenges.
- `en.subject.pdf` — project subject document.

These examples are educational and are not an exhaustive security checklist or a substitute for a full security assessment.