# Conditional Access — lab baseline

Start with report-only. Enforce last.

## Policies I would create in a greenfield lab

1. **MFA for admins**  
   Users: directory roles (Global Admin, Security Admin, Privileged Role Admin, User Admin).  
   Cloud apps: All.  
   Grant: MFA.  
   Session: sign-in frequency 8 hours for those roles.

2. **MFA for everyone else**  
   Users: All users. Exclude: break-glass, maybe a service account group you actually documented.  
   Grant: MFA.

3. **Block legacy auth**  
   Client apps: Exchange ActiveSync, other clients.  
   Grant: Block.  
   Do this after you know nothing important still uses basic auth.

4. **Require compliant or Hybrid joined device for Office 365**  
   Only after Intune compliance is actually reporting. Otherwise you lock people (and yourself) on day one.

5. **Admin portals from a known network or compliant device**  
   Target Microsoft Admin Portals. This is the one people skip and then wonder why a phished Global Admin still works from a random café.

## Exclusions

Break-glass accounts. That's it, until you have a written exception.

## What this file is not

It is not an export from Entra. Copying production CA into GitHub is how you leak group IDs and user names.
