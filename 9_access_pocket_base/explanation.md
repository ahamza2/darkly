# PocketBase Admin Access

## Finding

The application exposes information identifying its PocketBase service, and the credentials disclosed by the preceding XML external entity issue can be used to sign in to the PocketBase superuser console. This grants access to the database collections and their records.

## Evidence

The first screenshot shows the `X-PocketBase` response header identifying the local PocketBase service:

![PocketBase service metadata](Resources/1%20wheen%20you%20search%20in%20apis%20of%20the%20web%20site%20you%20found%20this%20metadata%20that%20say%20the%20web%20site%20use%20pocketbase.png)

The second screenshot shows the PocketBase documentation identifying `/_/` as the superuser dashboard route:

![PocketBase dashboard route documentation](Resources/2%20go%20to%20pocketbase%20docs%20and%20try%20to%20find%20path%20of%20his%20dashbord.png)

The third screenshot shows the sign-in attempt using the admin account details obtained from the previous XML disclosure. The credential values are intentionally not repeated in this write-up:

![PocketBase admin sign-in](Resources/3%20use%20the%20info%20tha%20we%20get%20from%20uplode%20xml%20file%20and%20try%20it%20in%20bocket%20base%20login.png)

The final screenshot shows successful access to the `users` collection:

![PocketBase users collection](Resources/4%20good%20its%20work%20and%20whe%20have%20access%20to%20database.png)

## Impact

Exposure of PocketBase superuser credentials can allow an attacker to read, modify, or delete database records and access administrative functionality. The users collection may contain personal data, password hints, and other sensitive fields.

## Remediation

- Do not expose administrative credentials through application endpoints, error messages, or configuration disclosures.
- Rotate any credentials disclosed through the XML import flaw and review access logs for unexpected use.
- Restrict the PocketBase admin interface to a trusted network and require strong, unique superuser credentials.
- Apply least privilege to application and database accounts, and avoid storing sensitive hints or secrets in user records.

