# Privilege Escalation: Self-Service Role Update

## Finding

An authenticated student can change their own account role through the profile API. The server accepts a client-supplied role instead of restricting role changes to a trusted administrative operation. After changing the role to `cadet`, the account can open the staff dashboard and view its internal flag.

## Evidence

The first screenshot shows the ordinary student login:

![Student login](Resources/1%20%20login%20as%20sume%20student%20profile%20.png)

An unrecognized route reveals paths in the page and points to `robots.txt` for more route hints:

![Route discovery hint](Resources/2%20type%20sime%20raondon%20path%20for%20see%20hint%20of%20intersting%20pathes.png)

The `/staff` page is accessible to the student and explicitly hints that `PATCH /api/profile` can be used to obtain cadet access:

![Staff page role-update hint](Resources/3%20try%20staff%20path%20and%20as%20what%20you%20see%20%20a%20heant%20of%20Patch%20api%20profile%20.png)

The next screenshot records the profile update being accepted and the response showing the changed role:

![Profile role update](Resources/4%20now%20try%20to%20sent%20patch%20requist%20and%20upgrade%20the%20role%20to%20cadit%20is%20work.png)

After refreshing the staff page, cadet access is granted and the dashboard link becomes available:

![Cadet access granted](Resources/5%20back%20to%20the%20browser%20and%20refrich%20and%20you%20wile%20found%20your%20dashbord%20updated.png)

The dashboard then displays the challenge flag:

![Staff dashboard flag](Resources/6%20click%20on%20%20dashbord%20and%20you%20found%20the%20flag.png)

```text
FLAG{just_p4tch_y0ur_0wn_r0l3_lol}
```

## Impact

This is a broken authorization and mass-assignment issue. A low-privileged user can elevate their own privileges, access staff-only functionality, and view data intended for staff.

## Remediation

- Never accept authorization roles from ordinary profile-update requests. Keep role assignment in a separate, privileged administrative flow.
- Allowlist profile fields on update and reject protected fields such as `role` even if a client submits them.
- Enforce authorization on every staff endpoint on the server; hiding links or relying on the interface is not access control.
- Add tests confirming that a student cannot change their role or access cadet/staff resources.
