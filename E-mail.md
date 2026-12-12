# E-mail

Everything about sending is under **Settings → Email**. Lighthouse has three operating modes:

![Mail settings](images/settings-mail.png)

- **Off** (default after setup): nothing is sent; triggered messages appear in the log as “not sent”.
- **Simulation**: messages are built completely and logged, but not delivered. A notice in the interface reminds of that.
- **Live**: sending. Switching to Live succeeds only after a successful check of the connection.

Ways of sending:

- **SMTP** with STARTTLS or TLS; credentials go only over an encrypted connection.
- **Microsoft 365 (application)**: an application registered in Microsoft Entra sends through Microsoft Graph from exactly the sender mailbox (OAuth 2.0, client credentials; permission through Exchange “RBAC for Applications”, not through Entra).
- **Microsoft account (connected)**: an account signs in at Microsoft once and grants the delegated permission `Mail.Send` (authorization code with PKCE). Lighthouse then sends as this account through Graph or through SMTP with XOAUTH2, renews the connection itself and reports when it has expired.

Messages go through a queue: if delivery fails temporarily, further attempts follow after 1, 5 and 30 minutes. The log shows sender, recipient, subject, trigger, way and result of every message, never its content. “Check connection” goes through the chain step by step, the test e-mail sends one message after a confirmation. Secrets are stored encrypted and never shown again; an expiry date can be stored, and Lighthouse reminds 30 days before.

Setup at the provider: the form shows in the panel “Setup at the provider” a checklist with the values filled in, ready to copy.

- **Microsoft 365 (application):** app registration “Accounts in this organizational directory only” with a client secret. Grant **no** Graph permission `Mail.Send` in Entra: Entra and Exchange rights add up, and a consent in Entra would allow sending from every mailbox. Instead, restrict to the sender mailbox in Exchange Online PowerShell with “RBAC for Applications” (`New-ServicePrincipal`, `New-ManagementScope`, `New-ManagementRoleAssignment -Role "Application Mail.Send"`, check with `Test-ServicePrincipalAuthorization`). The object ID comes from “Enterprise applications”; the assignment takes effect after up to two hours.
- **Microsoft account (connected):** app registration with the matching account type, platform “Web”, redirect URI `<public address>/mail/oauth/callback`, a client secret and delegated permissions matching the transport (Graph: `Mail.Send`, `offline_access`, `User.Read`; SMTP: `SMTP.Send` from “Office 365 Exchange Online”, `offline_access`, `openid`, `email`). A change of the transport requires “Connect again”.

Outgoing, the server needs HTTPS to `login.microsoftonline.com` and `graph.microsoft.com` for this (with SMTP and XOAUTH2 also `smtp.office365.com:587`).

---

← [Coupling instances](Coupling-instances) · [Contents](Home) · [Retention and privacy](Retention-and-privacy) →
