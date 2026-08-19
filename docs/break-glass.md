# Break-glass

Create these **before** you turn on CA that can lock the tenant.

## Accounts

- Two cloud-only accounts. Not synced. Not your personal mailbox.
- Long passwords in a sealed note / password manager offline copy. Not in this repo.
- Exclude from every CA policy, including report-only once you start enforcing.
- No mailbox license if you can avoid it. Less phishing surface.

## Roles

Permanent Global Administrator on these two only. Everyone else: PIM or a lower standing role.

## Test

Once a quarter, sign in with one of them from a machine that would fail CA. If you cannot, you do not have break-glass — you have a story.

## Alert

If the tenant has Log Analytics / Sentinel, alert on sign-in from these UPNs. If someone uses them and it wasn't you, that is the incident.
