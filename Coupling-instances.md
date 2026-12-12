# Coupling instances

Two Lighthouse instances stay independent. A coupling always works in **one direction**: one instance accesses the other and sees there what its access grants. For the opposite direction a second coupling with an access of its own is set up.

**Sites and repository are separate.** The access to the sites and the access to the repository each have a key of their own and stand under **Settings → Other instances** in lists of their own: *Coupled instances*, *Access for other instances*, *Coupled repositories*, *Access for other repositories*. Every entry can be removed on its own without touching the other; a key that gets lost opens only its part.

![Coupling with other instances](images/settings-coupling.png)

1. In the instance that is accessed: **Create access**. Further details appear only once they are chosen:
   - **Serve sites of this instance**: with which right (Read, Maintain, Manage), whether the backend sign-in is allowed and – if wanted – limited to single site groups. Without a limit the access applies to all site groups, also future ones.
   - **Obtain plugins from here**: the other instance uses the plugins of this repository on its own sites. They stay at home here.
   - **Transfer own plugins to this instance**: the other instance puts its plugins into this repository as a copy. Transferred versions are either released here, or the release of the other instance counts here too.
   - limited in time if wanted.

   Exactly once, **one** key is shown. If the access covers sites and repository, it carries both keys.
2. In the accessing instance: **Couple instance** with address and key and the choice of what is used: **Couple sites**, **Obtain plugins from there** and **Transfer own plugins there** (none, all or selected ones). From the one key the entries in the lists of the sites and of the repositories are created.

Coupled sites keep their **site group**: they stand in the group of the same name; if it is missing, it is created. Who sees and operates the sites here thus follows the same groups as in the other instance.

Accesses and couplings from versions before 0.19 still cover both parts with one key. They keep working unchanged, appear in both lists, and each part can be removed there on its own.

The rights build on each other: “Read” shows sites, inventory and security, “Maintain” also installs updates, “Manage” also changes plugins, content and users. The same names apply wherever a right is chosen.

Used is only what both sides say: the access sets the scope, the accessing instance can use less, never more. Whoever takes over one instance gets no further in the other than its access reaches.

**Sites**

- Coupled sites are marked with the name of their instance and are synchronised every two minutes.
- The permissions of a coupled site are set only by its own instance. The embedded backend exists only there.
- Every action is passed on to the owning instance and planned and carried out there; its rules apply (channels, permissions of the site) and the scope of the access. In addition the rights of the user in the own instance apply. The owning instance logs user and access.
- Sites are administered (edited, paired again, removed) only in their own instance.
- Coupled sites are not passed on to third instances.

**Repository**

A plugin has one home: the instance in which it is uploaded and released. An instance that may use this repository lists its plugins next to its own (column “Source”) and installs and updates them on its own sites, without anybody uploading them a second time.

- The description of the versions is taken over; the package itself is fetched by the instance from the home on first need, checked against size and checksum of the description, and then kept. The sites still trust only their own instance: it signs the package with its key.
- The release state of the home applies. Uploading, releasing and deleting happen there; here these plugins are read-only. Category, tags and documents can be added here.
- A plugin that already exists here – in the own repository or from an instance coupled before – is not taken over; the dialog of the coupling names such cases. The connector lies in every instance itself and is never taken over.
- Nothing is passed on: an instance offers only what was uploaded to it, not what it uses from others itself. Plugins of foreign origin do not go to sites of coupled instances either.
- When the coupling or the grant ends, the plugins disappear from the repository; copies installed on the sites stay.

**Transferring own plugins**

The opposite way: an instance hands plugins of its repository over to the other one. For the chosen plugins the newest version and the newest released version go over by themselves as soon as they are uploaded or released; nobody has to trigger anything for it.

- Required is an access to the repository with “Transfer own plugins to this instance”. It also decides whether a release comes along or happens separately in the receiving instance.
- A transferred plugin is a copy and belongs to the repository of the receiving instance afterwards; it is independent of its origin. This distinguishes the transfer from providing, where the plugin stays at its home.
- Only plugins uploaded here are transferred – never the connector and never plugins this instance itself uses from others.
- What does not arrive (instance not reachable, a version with other content exists there) is named in the list of coupled instances; the next attempt follows after half an hour or with “Sync now”.
- One way is enough for a plugin: either providing or transferring.
- In the receiving instance such plugins carry “transferred via “…”” with the name of the access they came through. They can be deleted there like own ones; as long as the sending instance keeps transferring, a new version comes again, however. This can be stopped in the sending instance (“Transfer own plugins there: None”) or in the receiving one, by the access no longer allowing the transfer.

Example: an instance A with general plugins and an instance B of a customer. A couples B with sites and repository. B couples A with the repository only – the sites of A stay invisible there, and the general plugins are available to the sites of B all the same.

**Own plugins on sites of the other instance**: own plugins can be distributed to coupled sites only when the other instance has also given the same instance the access to the repository with “Transfer own plugins to this instance”, and that access is coupled here. The package then goes through the coupling of the repository to the owning instance, is checked there like an upload, taken into its repository and signed with its key; it is installed through the coupling of the sites. With “Release here”, versions arrive there as Testing and need a release in the owning instance for Stable sites; with “Adopt release”, a release of the sending instance counts there as well. An existing version with other content is never replaced. Where both instances use the repository of the other, this way is not needed.

A removed access is without effect at once. If one instance fails, the other keeps working with its own sites and the packages already fetched.

The accessing instance has to reach the endpoints under `/api/remote/` of the other instance over HTTPS.

---

← [Accounts and sign-in](Accounts-and-sign-in) · [Contents](Home) · [E-mail](E-mail) →
