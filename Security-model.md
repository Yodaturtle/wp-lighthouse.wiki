# Security model

> **Developed with AI.** This security model was designed and implemented with the help of AI and has not been audited by an independent party.

Lighthouse is a full remote administration: whoever may install plugins can run code on the site. Its security therefore rests on **who** can trigger actions.

- Every command is signed with the instance key (Ed25519), bound to one site, valid only briefly and usable only once. The connector answers nothing that is not validly signed.
- Every package in the repository is signed. The connector checks size, checksum and signature before the installation and loads packages only from the paired instance.
- The key lies in a file, apart from the database. During setup an **emergency key** is created in addition, which is not stored on the server. Only with it can sites be moved to a new instance key.
- What Lighthouse may do on a site (the **permissions**) is stored on the site. By pairing, the site hands the decision to Lighthouse: it sets the permissions with the pairing package and can change them later. In the connector this can be limited to the site with **Changeable only here**.
- Accounts created centrally have no rights at all without an explicit mapping. Security-relevant actions (releases, permissions of the sites, sign-in settings, accounts) require that the sign-in was confirmed shortly before. For a central account this happens in a window of its own; what was entered in the open form stays.
- Passkeys are bound to the address of the instance and are therefore immune to imitated sign-in pages. Only the public key lies on the server.
- The connector changes WordPress settings only on a signed command, and uses neither application passwords nor XML-RPC.
- The backend of a site can be embedded in Lighthouse (permission “Embed backend”, beta). The site allows this only to the paired instance, and the session is valid only in its window. The frame cannot redirect the Lighthouse window, and the interface loads nothing in frames except the sites with this permission.

## When a site is taken over

A paired site is not trusted by Lighthouse. Whoever takes over a site holds its own key and can claim about it whatever they like – and nothing more:

- **No way into the administration.** The site has no account, no token and no key of Lighthouse. Commands are signed with the instance key, which only Lighthouse has; a site can neither create commands nor speak for another site. It reaches only the endpoints under `/connector/`, and those only with its own signature.
- **From the repository only what is published.** A site receives from the repository what is published for its channel: when Lighthouse distributes and updates and, for plugins it has according to its inventory, also on its own request through the plugin list of WordPress. There is no longer a release per site and plugin (needed up to 0.20). Whoever takes over a site can thus fetch the published packages of the plugins it reports – that is, read program code from the repository. They cannot upload, change or trigger anything for other sites. Whoever keeps plugins in the repository whose code has to stay confidential pairs only sites that can be trusted with it.
- **What a site says stays a statement.** Reports are limited in size and form, shown as text and never run as HTML or script; a Content-Security-Policy forbids foreign scripts in addition. Links a site reports about itself are offered only when they lead to the site itself.
- **Lighthouse follows the site nowhere.** Commands go only to the address fixed at pairing and follow no redirect. Checks follow redirects only within the site; a site therefore cannot send the server to internal addresses.
- **In the frame the site stays by itself.** An embedded site runs under its own address in a sandboxed frame: it can neither read nor redirect the interface of Lighthouse, and Lighthouse hears from it only the message which screen it shows. What stands in the frame is content of the site – no password belongs there either.
- **No flooding.** Requests of the sites are limited per sender, and the same security finding of a site is reported once a day at most, even if it keeps coming and going.

What remains: the site itself is lost then, and what it says (versions, security state, content, settings) may be forged. Whoever opens its backend is on foreign ground – the sign-in there happens with a one-time token, no password is transmitted, and none should be entered there. The settings of such a site are no template for others. It can fetch the plugins that are released for it; internal things therefore do not belong on a site one does not trust.

The WordPress.org tab loads plugin icons directly from the servers of WordPress.org (`ps.w.org`, `s.w.org`); Lighthouse fetches all other data of the directory itself.

If the Lighthouse instance itself is compromised, all paired sites are affected. It therefore belongs behind a strong sign-in with a second factor and, where possible, in a network with restricted access. The endpoints under `/connector/` have to stay reachable for the sites, those under `/api/remote/` for coupled instances and `/auth/oidc/backchannel-logout` for the identity provider. A coupling access works like an account with the scope that was set: it is stored only as a checksum, and the instance that uses it keeps it encrypted.

---

← [Features](Features) · [Contents](Home) · [Installation and operation](Installation-and-operation) →
