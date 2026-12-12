# Accounts and sign-in

## Local accounts

A local account is a system administrator or has restricted rights of its own. Local accounts serve as the emergency access next to the single sign-on or, without a provider, as the only sign-in. They are managed under **Settings → Users**: create, set rights, block, delete, set a new password, set up or switch off the second factor, remove passkeys. These steps require a confirmed sign-in. One local account with full rights always stays as the emergency access: the last one can be neither restricted nor blocked nor deleted.

**Restricted rights:** when creating, remove the tick “System administrator”; then the assignment opens. To choose from are “Maintain plugins in the repository” and, per site group – or for all –, Read, Maintain or Manage, plus the backend sign-in. They are the same rights as with the single sign-on, only directly at the account instead of through groups of the provider. Settings, accounts, couplings and the removal of sites remain reserved for system administrators. A change of the rights ends the sessions of the account; it applies with the next sign-in.

The own account opens with a click on the name at the bottom left:

![The own account: passkeys, second factor, backup codes](images/account.png)

- **Passkeys**: a passkey is a key pair that a device or password manager holds for exactly this address and releases only after it has verified the person itself (PIN, fingerprint, master password). Signing in with it needs neither user name nor password nor code: when the sign-in page opens, the password manager offers the passkey in the name field, and “Sign in with passkey” stands as the first button above the form. If an account has a passkey, the password alone is no longer enough: after the right password the sign-in asks for the passkey, and with an authenticator app set up, alternatively for its code or a backup code. This also applies to confirmations of sensitive actions. An account without a passkey signs in as before; none has to be set up. Only the person themselves can set up a passkey, up to ten per account. The instance has to be reachable under a domain name over HTTPS; a passkey is valid only for the address it was created under. Devices that do not verify their user are not accepted.
- **Second factor**: a one-time code from an authenticator app in addition to the password. An administrator can also set it up for another account: they pass on the QR code or the key, and the factor becomes active with the first valid code.
- **Backup codes**: ten codes, each of which replaces the code of the authenticator app once, at sign-in and for confirmations. They are shown once; only checksums are stored. Creating new ones makes the old ones invalid, switching off the second factor removes them. They stand in the account under a tab of their own. A passkey replaces the sign-in with password and second factor.
- Change the **password**.

Sensitive actions can also be confirmed with a passkey instead of password and code. If a device is lost, a second administrator removes the passkeys of the account (user administration); after that the password applies again. Without a second administrator, `LIGHTHOUSE_RESET_TOTP` removes the second factor, backup codes and passkeys of all local accounts at start; remove the variable again afterwards.

### Failed attempts

After too many failed attempts the sign-in waits: 30 seconds at first, twice as long with every further failure, 15 minutes at most. The count is kept per account (five failures are free) and per address of the caller (twenty are free, because several people may stand behind one address); an hour without a failure resets the count, a successful sign-in resets that of the account. The sign-in with a passkey and the single sign-on do not depend on the count of the account. The answer names the wait (`Retry-After`). The count is kept in memory and starts anew with a restart. For the count per address to be right, `LIGHTHOUSE_TRUSTED_PROXIES` has to name the reverse proxy; if it is missing, a notice in the interface points that out.

## Single sign-on (OpenID Connect)

Under **Settings → Sign-in** a provider is connected. There are three profiles to choose from; each asks only for what it needs and names below it the values and steps to enter at the provider.

![Settings of the single sign-on](images/settings-signin.png)

| Profile | Details | Issuer address | Groups and roles |
|---|---|---|---|
| Keycloak | Server address, realm | `<server>/realms/<realm>` | Groups with full path (mapper “Group Membership”), realm roles, roles of the own client |
| Microsoft Entra ID | Directory ID (tenant) | `https://login.microsoftonline.com/<tenant>/v2.0` | Groups as object IDs, app roles; with more groups than fit into the token, Lighthouse asks Microsoft Graph |
| OpenID Connect (generic) | Issuer address | as entered | from the fields under “Claim for groups/roles” (default: `roles`, `groups`, `realm_access.roles`, `resource_access.{client_id}.roles`) |

Added to this are client ID and client secret, the sign-in behaviour (a button “Sign in with …” next to the local sign-in, or a direct redirect) and whether signing out also signs out at the provider. Under “Advanced details” are scopes, clock tolerance, the maximum session length and, for the generic profile, the claims for user name, name and e-mail.

**Save, check, test, activate:** saving only stores the details. “Check connection” shows single steps: public address, completeness, reachability of the provider, client ID and client secret, directory – and names which parts of the directory are closed to the service account. “Test sign-in” runs a real sign-in in a window of its own and shows the claims received, the groups and roles found, the mappings that apply and what would happen to the account; nobody is signed in by it and nothing is stored. The connection becomes active with the switch “Active”, and only after a passed check. If the provider cannot confirm client ID and client secret in advance, activating requires a passed test.

**Permissions** are in the same form: a group or role of the provider gives a right, for all sites or for one site group. With the directory switched on, groups and roles are picked and linked by their ID: renamings are taken over, and a deleted group or role grants nothing any more, even if one of the same name is created later. Without the directory, or through “Enter manually”, the name counts with its type. For groups it can be chosen whether subgroups are included.

**Accounts:** without a matching mapping nobody is signed in (“This account has no access.”). At the first sign-in Lighthouse creates the account when “Create accounts automatically at first sign-in” is switched on. With the option to link existing accounts by their e-mail address, the sign-in takes over a local account with the same address, confirmed at the provider; system administrators and ambiguous addresses are excepted, and the account loses password, second factor and passkeys in the process. The rights are computed anew at every sign-in. “Create users in advance” creates the members of the mapped groups and roles without a sign-in. “Sync directory” – by hand or at the interval that was set – takes over renamings, marks accounts as orphaned that no longer exist at the provider or that no mapping applies to any more, and ends sessions whose rights have changed. Orphaned accounts can be checked and deleted, automatically after a period if wanted.

**Sessions and signing out:** for actions that require a confirmed sign-in, Lighthouse sends central accounts to the provider with `prompt=login` and `max_age=0`. If the provider ends a session (back-channel logout, with Entra front-channel logout), it ends in Lighthouse at once. Lighthouse never writes to the directory of the provider.

**E-mail address of central accounts:** with it the person opens the backend of a site as their own WordPress account. Lighthouse therefore takes the address over only when the provider confirms it (`email_verified`; in Keycloak the switch “Email verified” at the account, with Microsoft Entra ID the address of the configured tenant counts as confirmed). Without a confirmed address the sign-in page of the site opens instead of the backend. **Accept unverified email addresses from the provider** lifts this – sensible only when people cannot change their address at the provider themselves. The test sign-in shows whether the address is confirmed. When a mapping is removed, the sessions of all central accounts end; they sign in again.

**Local sign-in:** it always stays reachable, also with the direct redirect: `https://<address>/login?local=1`. The address is in the form, ready to copy.

The sign-in is tested against Keycloak 26. The profile for Microsoft Entra ID is tested against a simulated tenant, not against the service itself. Providers that only speak SAML can be connected through a broker with OpenID Connect.

### Keycloak

Settings at the client:

- Client type OpenID Connect, “Client authentication” on, “Standard flow” on; “Direct access grants” and “Implicit flow” off
- Root URL and Web origins: `https://<address>`; Valid redirect URIs: `https://<address>/auth/oidc/callback`; Valid post logout redirect URIs: `https://<address>/logged-out`
- Backchannel logout URL: `https://<address>/auth/oidc/backchannel-logout`, “Backchannel logout session required” on; “Front channel logout” off
- PKCE method S256
- Mapper “Group Membership” with the claim `groups` and “Full group path” on, in ID token, access token and userinfo
- Only with the directory: “Service accounts roles” on; give the service account, at the client `realm-management`, the roles `query-groups` and `view-clients`, for members of realm roles `view-realm`, for creating users in advance and for orphaned accounts `query-users` and `view-users`. Keycloak 26 shows groups only with `view-users`. No `manage` roles.

### Microsoft Entra ID

- App registration “Accounts in this organizational directory only”, platform “Web” with the redirect URI `https://<address>/auth/oidc/callback`, front-channel logout URL `https://<address>/auth/oidc/frontchannel-logout`
- Create a client secret; its expiry date can be stored in Lighthouse
- Token configuration: add the groups claim (format group ID) and the optional claim `sid` for the ID token; optionally define app roles
- Enterprise application: “Assignment required” = Yes
- API permissions, delegated: `openid`, `profile`, `email`. Only with the directory, as application with admin consent: `Group.Read.All`, `Application.Read.All`; for users `GroupMember.Read.All`, `User.Read.All`

---

← [Working in the interface](Working-in-the-interface) · [Contents](Home) · [Coupling instances](Coupling-instances) →
