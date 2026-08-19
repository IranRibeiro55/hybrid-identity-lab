# Intune — lab baseline

## Autopilot (Entra joined laptops)

- Deployment profile: user-driven, Entra join, skip privacy, don't use AD for these devices.
- ESP: blocking apps only if you can live with the extra 20 minutes. I usually keep ESP thin in a lab.
- Enrollment status: test with one device that is not your daily driver.

## Compliance (Windows)

I keep this short so devices can actually become compliant:

- BitLocker required (or a lab exception group if the VM has no TPM)
- Secure Boot
- Minimum OS version you can still buy in 2026
- Defender on, real-time protection on
- Jailbroken / rooted N/A for Windows — don't cargo-cult Android settings onto Win32

## Configuration

- Disable local admin for standard users (or LAPS if you still need a local admin)
- Windows Update rings: one ring called `lab-fast`, 0-day deferral. This is a lab.
- Cloud trust / passwordless: FIDO2 key on the break-glass is optional; a second cloud-only admin with MFA is not.

## Hybrid join machines

Do not Autopilot-hybrid unless you already know GPO vs MDM conflict. In this lab, hybrid join is for servers and a couple of VMs that still need AD.

## Sanity checks

```
dsregcmd /status
```

Look at `AzureAdJoined`, `DomainJoined`, `PRT`. If PRT is NO, CA with "require device" will feel like a brick wall.
