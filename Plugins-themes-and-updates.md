# Plugins, themes and updates

## Uploading

When own plugins are uploaded (list **Own** or the view of a plugin), a dialog asks what is to happen afterwards. The button has an arrow at its right edge for the choice; the explanation appears on hover:

![The own repository](images/repo.png)

- **Upload only**: the version is ready in the channel Testing.
- **Upload and update Testing sites**: sites in the channel Testing on which the plugin is installed get the version at once.
- **Release and update everywhere**: the version is released for Stable and installed on all sites on which the plugin already runs.

One click carries out everything; the result stands per file in the overview of the upload, with “View job” to the job that was started. After closing, the view of the plugin opens only when nothing is being distributed yet. The view of the plugin shows running jobs at the site concerned (“scheduled”, “running …”), also sites on which the plugin is only just being installed; there is no further updating there meanwhile. The release requires a confirmed sign-in as usual when the last one is too long ago. The choice stays in the browser for the next upload.

![The dialog of a plugin: installations, versions, documents](images/plugin-dialog.png)

## Withdrawing a release

A version released for Stable can be set back to Testing in the **Versions** tab. Sites in the channel Stable are then no longer offered it; sites that already have it keep it. The package stays what it was: no other one can be uploaded under the same version number. Releasing again is possible at any time.

## Successors and replacing

When a plugin gets a new name or is merged into another one, the successor is entered at the old plugin under **Classification → Replaced by**. This changes nothing on any site: the old plugin is still updated there but no longer installed on any further site, and the list **Plugins → Installed** shows under “Replaced” where it still runs; so do the tile “Replaced, still installed” of the overview and the plugin table of every site (column “Replaced by”, with “Replace” in the row).

The successor can enter itself: if the header of its main file says `Lighthouse Replaces: old-plugin, another-one`, it is noted on upload as the successor of these plugins, provided they are in the own repository and have no other successor yet. The result stands in the upload dialog.

**Replace** (above the table of installations and in every row) puts the successor in the place of the old plugin on the chosen sites, in single steps: install the successor, deactivate the old plugin, activate the successor and – only if chosen – delete the old plugin. The successor takes over the state; where the old plugin was inactive, it stays inactive too. If a step fails, the following ones are not carried out; if the successor does not start, the old plugin is activated again. A failed step is not repeated on its own: a new start of “Replace” plans what is still missing on the site. Between deactivating and activating there is a short moment without the plugin, in polling mode until the next poll. On sites of a coupled instance, that instance takes over the replacing with the successor from its repository (Lighthouse 0.44 and later there).

The site needs connector 0.29.0 or later for this: after a plugin is switched on or off it carries on in a fresh request, so the successor also starts when it defines the same functions or classes as the old plugin. On deletion the uninstall routine of the old plugin runs; if it removes data the successor still uses, that data is gone. Sites of coupled instances are replaced in their instance.

## Plugin archive

A plugin of the own repository that is no longer installed on any site can be archived (view of the plugin, or right click in the list). It disappears from the list “In use” and stands under **Plugins → Own → Archive**, with all versions and documents to view and download. An archived plugin is not distributed, not offered as an update, takes no new version and is not offered to coupled instances. “Restore from the archive” brings back the previous state. The WP Lighthouse Connector cannot be archived.

## Themes

The **Themes** tab of a site shows the installed themes and manages them: **Install theme** searches the theme directory of WordPress.org, **Activate** makes an installed theme the theme of the site (with a confirmation; the site looks different at once afterwards), **Delete** removes a theme that is not active. Several themes can be ticked: **Update** and **Delete** above the table act on the chosen ones (only inactive ones are deleted, as one job with one step per theme). The active theme and its parent theme cannot be deleted; a theme that WordPress reports as broken or that requires a newer WordPress or PHP version is not activated. Themes fall under the permission **Manage plugins and themes**; the site needs connector 0.29.0 or later.

**Own themes** are uploaded as a ZIP like own plugins (list **Own**; recognised by the style.css with “Theme Name” in the main folder) and have versions, channels and releases like plugins. They stand in “Install theme” under **Own**, are only installed, not switched on, and are updated through Lighthouse – singly, with “All updates” or through a policy. If the update of the active theme fails and the site no longer answers afterwards, the previous version comes back. WordPress does not offer a theme of the same name from WordPress.org for such a theme. Own themes need connector 0.30.0 or later; they go to coupled instances from Lighthouse 0.45 on.

## Bundles

Under **Plugins → Bundles** are named sets of plugins. A bundle names plugins from the own repository and from WordPress.org; a plugin occurs in it only once. Bundles are created and changed by whoever maintains the repository.

- **Version:** by default every site gets the current version – from the repository the one released for its channel, from WordPress.org the current one there. Per plugin a version can be fixed instead. A fixed version from the repository has to be released for the channel of the site. A fixed version from WordPress.org needs connector 0.39.0 or later on the site, and for sites of a coupled instance Lighthouse 0.54.0 or later there.
- **Installing:** “Install” in the row of the bundle chooses the sites; in the list of sites, **Actions → Install bundle** offers the bundles for the ticked sites. The bundle runs as one job, every plugin in it as a step of its own – technically the same as installing the plugins one by one.
- **Installing again:** what a site already has stays untouched, whatever its version; only what is missing is installed. An extended bundle can thus be brought to the same sites once more. Updates run as for every other plugin.
- Changing or deleting a bundle changes nothing on the sites.

## Plugins from an address (sources)

A plugin of the own repository can have a **source**: the address where its package lies as a ZIP. **Plugins → Own → Add from address** loads the package, checks it like an upload and puts it into the repository; in the dialog of a plugin the source stands under **Classification**. Lighthouse loads it itself and keeps every version permanently in the repository – sites never receive plugins directly from the foreign address, but signed from the repository.

- **Check again** first asks the address whether the file changed (identifier, date of change and size the server names for the file) and loads only then. Lighthouse reads the version number from the package. A new version is stored as after “Upload only”: it is in the repository but is not released or distributed by itself.
- **Check daily** (off by default) repeats this once a day. If the address names nothing by which a change could be recognised, the daily check loads the file only up to the **size limit** of the source (50 MB by default); above that it reports “Please check” and leaves the loading to a click. The limit applies to this case only, not to the size of a plugin.
- If another plugin lies at the address, the same version with other content, or no valid package, the repository stays unchanged and the source shows “Failed” with the reason.
- Addresses begin with `https://` and contain no credentials. Lighthouse follows five redirects at most, only to `https://`, and requests no addresses of its own machine, of the link-local range or of private networks (10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16, 100.64.0.0/10, fc00::/7); `LIGHTHOUSE_SOURCES_ALLOW_PRIVATE=1` allows private networks. The size of an upload applies (200 MB).

## Choosing updates

“Install all updates” (overview, site, bulk action of the list of sites, security finding) first shows what is pending: per row site, kind, name, installed and new version. Plugins, themes and translations are preselected; WordPress itself is listed and has to be ticked specially. Only the selection is installed; the job is then called “Selected updates”. Rows without a box name the reason (missing right, updates not switched on for the site, scope of the coupling access).

![Choosing the updates to install](images/updates.png)

Through the interface: `POST /api/updates/pending` with `{"site_ids": […]}` returns the list with a key per update; `POST /api/jobs` with `"action": "update.all"` and `"only": [key, …]` installs exactly these. Without `only` it stays at all updates except WordPress itself.

### Ignoring updates

In the tabs **Plugins** and **Themes** of a site, **Ignore** takes an offered update out of the running: only the offered version or every version, for this site or – as a system administrator – for all sites, with a note. An ignored update

- no longer counts among the pending updates of the site and of the overview,
- is left out by “Install all updates” and by the automatic updates, and stands in the selection with the reason “Ignored”,
- stays visible in the list (“1.2.3 ignored”) and can still be installed there singly on purpose; **Offer update again** takes the rule back.

Security findings and vulnerability advisories about the plugin are not affected by this. A rule for a site requires the right “Manage” on its site group. Through the interface: `GET /api/update-ignores`, `POST /api/update-ignores` with `{"site_id", "kind": "plugin"|"theme", "slug", "version", "note"}` (empty `site_id`: all sites, empty `version`: every version), `DELETE /api/update-ignores/{id}`.

## Automatic updates and notifications

- **Automatic updates** are set up per site group under **Settings → Site groups**. At the time that was set, Lighthouse fetches the inventory of the sites and creates a job with all updates the chosen scope covers. Sites in the channel Stable receive only released versions from the repository. If Lighthouse was out of operation for more than three hours at that time, the run is skipped until the next slot.
- **Availability:** Lighthouse requests the public address of every paired site regularly (sites in polling mode: see there). A site counts as disturbed after two failed checks in a row. Certificates that expire in less than 14 days are reported. The check runs from the Lighthouse server: “connection refused” means the other side does not let it in – visitors may reach the site all the same, for instance when a protection system has blocked the address of the server, or server and site lie behind the same public address. Polling mode suits such sites.
- **Keyword check:** in the form of a site a keyword can be stored (up to 100 characters). The availability check then reads up to 2 MB of the front page and looks for the keyword in the source text, ignoring case. If it is missing, the check counts as failed (“Keyword … is missing on the page”) – so a site that answers but shows an error or maintenance page is noticed too. The search runs on the source text: umlauts the site outputs as HTML entities stand there differently.
- **Inventory by itself:** Lighthouse reads the inventory of a site anew as soon as it is older than six hours (to be set under Settings → General, 0 switches it off). A site that does not answer is tried again after an hour. The period applies to the own sites; sites of coupled instances are read by their instance. “Including sites of coupled instances” takes them in. Under “Periods per site” a single site gets a period of its own or is taken out – for example a site of a coupled instance that is read there only once a day, every two hours.
- **Filters above lists** take several values at once; shown is what matches one of them. The first entry of the list clears the filter; an active filter is framed in colour.
- **Sites worked on at the same time:** inventories, updates and checks run on up to three sites at once; the number can be set under Settings → General (1 to 20) and applies at once.
- **History of the plugins:** every inventory carries on which version of a plugin is installed on a site. The view of a plugin shows under “History” the versions per site with beginning and end; the installations name “Version since”. WordPress keeps no installation date; the connector (0.27 and later) reports when the files of a plugin were last written, which corresponds to the time of the installation or of the last update. If this time does not fit the inventories – for instance because files keep the time of their archive –, or the site reports none, the inventory that first showed the version counts (“detected …”). What was already installed when the recording began is noted as existing stock. Earlier versions from the time before the recording cannot be added.
- **Inventory after changes:** every job that changes something on a site ends with a step “Inventory” per site. It runs in a request of its own after all changes of this site are finished – also across several jobs started at the same time only once. Lighthouse thus shows the state the site really has afterwards.
- **Actions:** above every list with a selection there is a button “Actions”; its menu first names what is possible for the ticked rows, then, under a heading of its own, what applies to the whole list. Entries that do not fit at the moment are greyed out; if nothing is possible, the button is. Only the main action stays in the head of the page. List of sites: “Scan”, “Install updates” (with a selection), “Install plugins”, “Update WordPress”, “Plugin settings”, group and channel, “Delete inactive plugins”, and for all sites “Scan all” and “Export”. “Install plugins” opens the same selection as the view of a site: own plugins or WordPress.org, several at once, activated right away if wanted; everything runs as one job, and sites on which a plugin already runs or the right is missing are skipped with the reason. Plugins → Installed: “Install updates” shows the pending updates of the ticked plugins on all sites for selection. Plugins tab of a site: update, activate, deactivate or delete several plugins – each as one job with one step per plugin; the connector itself stays out of it.
- **Notifications by e-mail** (failed jobs, automatic updates, availability, new security findings, and if wanted changes made directly on a site and reported e-mails of the sites) go to the recipients entered under **Settings → Email**; they are under the bell in any case (see Notifications).

---

← [Backups and restoring](Backups-and-restoring) · [Contents](Home) · [Working in the interface](Working-in-the-interface) →
