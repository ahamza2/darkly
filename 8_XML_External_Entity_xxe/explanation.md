# XML External Entity (XXE) in Agenda Import

## Finding

The agenda importer parses uploaded XML with external entity resolution enabled. The supplied XML defines an external entity that requests the application’s localhost-only `/internal/config` endpoint, then references that entity in an event title. The server resolves it while importing the agenda and renders the returned configuration in the imported-event table.

## Evidence

The first screenshot shows the account with cadet access, used for the authenticated import:

![Cadet account](Resources/1%20in%20privies%20vonabilty%20we%20upgrade%20this%20user%20to%20cadet%20now%20log%20in%20to%20it.png)

The second screenshot shows the agenda XML import page:

![Agenda import page](Resources/2%20now%20we%20go%20to%20agenda%20for%20upload%20our%20ingicted%20jonda.png)

The third screenshot documents that `/internal/config` is intended to be restricted to localhost and that the XML importer can make the request from the server:

![Internal configuration endpoint hint](Resources/3%20as%20what%20you%20see%20in%20code%20the%20path%20internal%20config%20is%20accesble%20only%20localhost%20we%20ned%20to%20curl%20hime%20from%20xml%20file%20that%20xxl%20file%20that%20will%20upload.png)

The import response contains internal configuration data, including the challenge flag:

```text
FLAG{d3fus3dxml_n3xt_spr1nt_pr0m1s3}
```

The fourth screenshot shows the imported configuration and the flag. It also contains credential values, so redact those before sharing the screenshot publicly:

![Resolved configuration and flag; redact credential values before sharing](Resources/4%20after%20we%20uplode%20the%20file%20how%20curl%20config%20we%20git%20db%20use%20and%20password%20and%20flag.png)

## Impact

An attacker who can upload XML can make the server resolve external entities. This can disclose internal configuration and secrets, and may allow server-side requests to other resources reachable by the application.

## Remediation

- Disable DTD processing and external general and parameter entities in the XML parser.
- Use a hardened parser such as `defusedxml` and prohibit network access during parsing.
- Treat uploaded XML as untrusted input and enforce strict size, structure, and field limits.
- Keep secrets out of configuration responses and rotate any credentials that may have been exposed.
