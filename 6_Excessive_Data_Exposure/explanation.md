### Excessive Data Exposure in `/api/grades`

**Flag:** `FLAG{md5_1s_4_n4m3pl4t3_n0t_4_l0ck}`

#### Summary

The `GET /api/grades` endpoint properly scopes data to the currently authenticated user, returning only records belonging to the logged-in student (`z4p1cnx47mfy50f` / `jdoe`). However, the API violates the principle of least privilege by serializing and returning the full internal database object—including a sensitive internal `flag` field that the frontend intentionally strips from the UI.

Because field hiding is handled purely on the client side (security by obscurity), an authenticated user can inspect the raw JSON response and read the fields hidden by the UI. Since the endpoint remains scoped to the logged-in user and other users' records are not accessible, this is **Excessive Data Exposure**, not BOLA.

#### Steps to Reproduce / Discovery

I authenticated using a standard student account (`jdoe@student.42.tech`).

## 1. Information Disclosure on the 404 Page**

While checking a non-existent route such as `/ls`, I found that the custom 404 page discloses application structure and directs visitors to `/robots.txt`:

![Custom 404 page disclosing internal path hints](Resources/1-info-disclosure-404-internal-paths-hints.png)

## 2. `robots.txt` hands over the route map

The file itself is harmless — it's a plain-text note addressed to search engine crawlers, telling them which parts of the site to ignore. The problem is that "ignore this" reads very differently to a human: every `Disallow:` line is a signpost pointing at something the developers considered worth hiding.

In other words, the file is doing the opposite of its job. It's not protecting those paths (nothing in `robots.txt` stops a request — it's a polite suggestion, not an access control), and it's not hiding them either, because the file is served publicly at `/robots.txt` and read by anyone who asks. What it actually does is publish a shortlist of the most interesting endpoints in the application.

The contents:

```text
User-agent: *
Disallow: /admin
Disallow: /staff
Disallow: /internal
Disallow: /backup
Disallow: /api/grades      <-- interesting
Disallow: /_/
Disallow: /static/uploads/
```

![robots.txt listing internal paths, including the grades API](Resources/2-info-disclosure-robots-txt-internal-paths.png)

## How I exploited it

The endpoint was already named in `robots.txt`, so there was nothing to guess — the only question was what it would return when called directly, outside the UI. That's the whole point of probing an API instead of trusting the page: the browser renders a curated view, but the request behind that view is just HTTP, and anything the session is allowed to fetch can be fetched by hand.

I was signed in as `jdoe`, so I reused that session cookie and sent the request straight to the endpoint:

```http
GET /api/grades        (authenticated as jdoe)
```

The server came back **200** with a JSON array of jdoe's grade records. Looking at the `student` field on every row, they all carry the same id — `z4p1cnx47mfy50f`, which is jdoe. So the scoping is correct: the endpoint returns the caller's own data and nothing else. That distinction matters, because it rules out an IDOR/BOLA reading of this finding — there's no other user's record being pulled in. The flaw is not *whose* data comes back; it's *how much of it* comes back in each record.

And that's where the gap between the page and the API shows up. The UI renders grades as a tidy list — project name, score, maybe a date. But the JSON behind that list is the database row, serialized nearly wholesale: collection metadata, raw record ids, the expanded `project` object with its internal fields, timestamps, the student id — and, on the Darkly row, a `flag` field that the page never displays:

![Grades API response exposing internal fields and the flag](Resources/3-bola-excessive-data-exposure-grades-flag-leak.png)

The page's silence about `flag` is a rendering choice, not a server-side one — the value was already in the payload the moment the response left the server. Anything the browser can be told to hide, the wire has already shown.

#### Why It Matters

- **Client-side filtering isn't security.** The API dumps the raw database object straight to the client, leaking internal metadata (`flag`, raw collection/record IDs) that should never leave the backend. Just because the UI hides a field doesn't protect it—anyone can inspect the network tab in DevTools or curl the endpoint directly.
- **Reliance on security by obscurity.** Trying to keep routes hidden by omitting them from the UI or putting them in `robots.txt` offers zero protection. `robots.txt` is publicly accessible and essentially acts as a map for attackers looking for sensitive paths.
- **Systemic risk.** This "return everything" anti-pattern rarely happens in isolation. If `/api/grades` is leaking internal fields, other endpoints across the app are likely exposing far worse—such as user emails, password hashes, roles, or session tokens.

#### Remediation: How to Fix It

- **Use Data Transfer Objects (DTOs).** Stop returning raw database models directly. Define explicit response schemas (DTOs) that whitelist only the fields the frontend actually needs (e.g., `score`, `project`, `updated`).
- **Enforce filtering at the API layer.** Secrets and internal fields must never cross the wire. Strip sensitive data on the server before serialization rather than relying on the client to ignore it.
- **Stop treating `robots.txt` as access control.** It only instructs well-behaved search engines; attackers read it for recon. Secure sensitive endpoints with proper authentication/authorization, and use `X-Robots-Tag: noindex` headers if you don't want them indexed.
- **Sanitize error pages.** Ensure custom 404 or error responses remain generic and never leak internal routes, debug info, or hints about the application's architecture.