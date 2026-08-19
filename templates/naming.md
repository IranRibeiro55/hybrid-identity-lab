# Naming (lab)

I don't care about the prefix as long as it is consistent.

| Object | Pattern | Example |
| --- | --- | --- |
| Device group (dynamic) | `sg-intune-<os>-<ring>` | `sg-intune-win-lab` |
| User group (assigned) | `sg-ca-<purpose>` | `sg-ca-pilot` |
| Exclusion group | `sg-ca-exclude-<reason>` | `sg-ca-exclude-breakglass` |
| Autopilot profile | `ap-<join-type>-<region>` | `ap-entra-lab` |
| Compliance policy | `cp-win-<bar>` | `cp-win-baseline` |
| CA policy | `ca-<n>-<verb>-<audience>` | `ca-01-mfa-admins` |

Number CA policies. Future you will thank present you when Entra shows 40 policies named "MFA".
