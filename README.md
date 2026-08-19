# hybrid-identity-lab

Notes and templates I use when talking through hybrid identity: on-prem AD still exists, Entra ID is the control plane, Intune handles the device.

There is **no live tenant** in this repo. No client secrets, no real object IDs, no Conditional Access JSON exported from production. If a file looks like a placeholder, it is.

I work this stack day to day (M365, Entra, Intune, Azure). This folder is the public version of how I would start a lab — not a dump of a company directory.

## What you will find

| Path | Content |
| --- | --- |
| `docs/lab-topology.md` | What talks to what |
| `docs/conditional-access.md` | Baseline CA ideas, not a copy of a real policy set |
| `docs/intune-baseline.md` | Device compliance / Autopilot checklist |
| `docs/autopilot-profile.md` | The Autopilot knobs I actually set in a lab |
| `docs/break-glass.md` | Accounts you should have before you lock yourself out |
| `templates/naming.md` | How I name groups and devices in a lab |
| `templates/ca-mfa-report-only.json` | CA skeleton, report-only, no real group IDs |

## How I would stand this up (high level)

1. Separate lab tenant. Do not experiment in production.
2. Cloud-only break-glass accounts, excluded from CA, stored offline.
3. Sync (cloud sync or classic) only after OU filtering is boring and correct.
4. Hybrid join **or** Entra join. Pick one story per device type. Mixing without a matrix is how helpdesk tickets explode.
5. CA in report-only first. Then enforce on a pilot group, then everyone else.
6. Intune compliance before you require compliant device on CA.

## Out of scope

- Password dump / hash tools
- Bypassing MFA
- Anything that would help attack a tenant that is not yours

## Related

- [BIA-SHELL](https://github.com/IranRibeiro55/BIA-SHELL) — PowerShell helper I use on Windows endpoints
- [azure-aks-platform](https://github.com/IranRibeiro55/azure-aks-platform) — cluster / IaC lab
- [github-oidc-azure](https://github.com/IranRibeiro55/github-oidc-azure) — Actions login with no client secret
- [entra-intune-ops](https://github.com/IranRibeiro55/entra-intune-ops) — Graph scripts, read only

MIT. Same as the other public repos.
