# Autopilot profile — what I actually fill in

Lab only. Entra joined laptops, not Hybrid.

| Setting | Lab value | Why |
| --- | --- | --- |
| Deployment mode | User-driven | Self-deploy needs extra hardware attestation I do not bother with here |
| Join type | Microsoft Entra joined | Hybrid join belongs on the server story |
| Language / region | en-US or pt-BR | Pick one; do not leave "operating system default" if you care about ESP screenshots |
| User account type | Standard | Local admin via LAPS if you still need it |
| Skip privacy | Yes | Lab |
| Hide Windows license agreement | Optional | Your legal people will have an opinion in production |

ESP: keep it thin. One required app max. If ESP is a Christmas tree, Autopilot demos fail and you blame Intune.

Assignment: a group that only has lab devices. Never "All devices" on the first try.
