# Lab topology

Keep it small.

```
[ Windows client ]
       |  (Intune / Entra join or Hybrid join)
       v
[ Entra ID ] ---- Conditional Access ---- [ M365 / Azure apps ]
       ^
       |  (cloud sync, filtered OUs)
[ AD DS lab forest ]
```

## Decisions that matter more than the diagram

- **One forest, one lab UPN.** `lab.example` is fine. Do not reuse a production domain.
- **Sync scope.** Only `OU=LabUsers` and `OU=LabComputers`. If you sync the whole domain you will spend the weekend cleaning it.
- **Device path.** Laptops in this lab are Entra joined + Autopilot. Servers stay hybrid or stay out of Intune.
- **Admin path.** PIM if you have it. If you don't, a dedicated cloud group and a named account — not your everyday mailbox.

## What I do not put in git

Tenant IDs, CA policy GUIDs, connector logs, `AADConnect` exports with real names.
