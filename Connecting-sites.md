# Connecting sites

## The view of a site

![The page of a site](images/site-overview.png)

- **Head:** search, “Scan site”, “Install all updates” (when some are pending), “Open backend” and **Actions** with Edit, Pair again, Move domain, Hide and the two ways of removing.
- **Key figures:** pending updates, security findings, availability and the last backup in Lighthouse (without the right “Manage” the WordPress version instead). A click leads to the matching tab.
- **Tabs:** Overview, Extensions (Plugins, Themes), Content (Content, Media, Menus), Users, Settings, Security (Checks, Protection), Backups, Files, History (parts Jobs, Versions, Notifications, Audit log). The addresses of the parts stay: `#/sites/{id}/plugins`, `/themes`, `/media`, `/menus`, `/log`, `/security/protection`.
- **Overview:** cards for state, backup and staging, connection, system, protection (protection of the connector, unlock code, recovery key, technical user), permissions with further instances, and notes – in rows of equal height, two or three side by side depending on the width – and below them the last jobs.
- **Settings:** on the left WordPress, the connector and the plugins, below the open one its tabs; on the right the form in sections. Save and Reset stand at the top.
- **Search:** the field at the top (key `/`) finds the settings of all plugins with plugin, tab and section, the areas and functions of the site (also by keywords such as “fingerprint” or “test copy”) and the installed plugins and themes. A hit opens plugin and tab and marks the field; functions of the overview are jumped to there. The settings are read from the site on first use and kept for ten minutes.

## Pairing a site

Domain names with umlauts and other special characters (`https://bücher.example`) are accepted. The technical spelling (`xn--…`) is stored and used, the readable one is shown.

1. Install and activate the connector plugin on the site.
2. In Lighthouse, add a site under **Sites** and choose the permissions. Copy the pairing package that is shown.
3. On the site, paste the package under **Settings → WP Lighthouse** and pair. The chosen permissions apply from then on; no further step is needed on the site.
4. Compare the fingerprint on both sides and confirm the pairing in Lighthouse.

![Adding a site: permissions and pairing package](images/site-add.png)

![The connector in WordPress: pasting the pairing package](images/connector-pair.png)

## Connector with pairing package

Whoever does not set up the site personally passes on the finished connector instead of the package: in the dialog with the pairing package, choose the validity under **Connector with pairing package** (1 to 30 days, 7 by default) and **Download connector**. The archive is the connector of this instance with the pairing package inside; it is uploaded and activated on the site like any plugin.

- On activation the site pairs itself, takes over the chosen permissions and deletes the package. After that it is an ordinary connector that updates like any other.
- Lighthouse confirms the pairing itself as soon as the site answers a signed command at its registered address. If it does not answer (or is in polling mode), the confirmation with the fingerprint stays a manual step.
- **Presets** (connector 0.41 and later): under “Presets from” a connected site with the permission “Settings” can be chosen. The settings of its connector then go along: protective switches, functions, e-mails, security headers, display, retention and the management of the site. What belongs to that one site is not taken over: trusted proxies and the heir of content. The new site checks the values like settings from Lighthouse and leaves out what does not fit there (for example roles it does not have). Only the first instance of a site brings presets.
- The package works once, only for the registered address and only until it expires. Downloading makes the package shown before invalid; a new pairing package or a new archive revokes the old one, and so does deleting the site.
- The package lies in the plugin as a PHP file and cannot be read through the web server. The archive itself is as confidential as a pairing package: whoever gets hold of it before the setup can only pair a site at exactly this address with it.
- If Lighthouse cannot be reached on activation, the connector tries again with the next view of the backend and shows that on its page.

## Permissions

| Permission | Allows |
| --- | --- |
| Inventory | Read WordPress, PHP, plugins, themes and updates (always) |
| Updates | Install updates |
| Manage plugins and themes | Install, activate, deactivate and delete plugins and themes |
| Settings | Read and change the settings of WordPress and of prepared plugins |
| Content and media | Manage pages, posts, the media library and menus |
| Users | Create, change and delete users |
| Backend sign-in | Open the backend with the own WordPress account (same e-mail address) |
| Sign-in as Lighthouse user | “Open backend” signs in as the technical user of the connection, without an own account on the site (connector 0.32 and later); requires the backend sign-in, off by default |
| Embed backend (beta) | Show backend and preview inside Lighthouse; requires the backend sign-in and HTTPS on the site |
| Staging copies | Create and delete staging copies |
| Files | Read, change and delete the files of the WordPress folder (off at first; see “Files of the site”) |
| Back up and restore | Fetch the database and the files of the site as a backup and replace them by a backup (off at first; see “Backups of the site” and “Restoring”). Lighthouse grants both only together (connector keys `backup` and `restore`). |

For the sign-in as Lighthouse user: the only way in is the one-time link from Lighthouse, not a password, an application password or “Lost your password”. A session lasts 8 hours at most and ends at once when the permission is withdrawn. Lighthouse and the connector log who signed in. Who may use “Open backend” is decided in Lighthouse, as before, by the group right “Backend sign-in”.

The permissions are changed in the settings of the site under **WP Lighthouse Connector → Permissions** (system administrator, connector 0.12 and later); **Change** in the overview of the site leads there. The section is there even when the site does not have the permission “Settings” yet. The site takes them over at once. If the connector says **Changeable only here**, Lighthouse shows “locked on the site” and offers no change.

## Several Lighthouse instances on one site

A site can be managed by several instances, for example by one's own and by that of a service provider (connector 0.13 and later). For this the site is created in every instance and the pairing package is pasted in the connector under **Connect another instance**. The site does not have to be removed from any instance.

- **Separate connections:** every instance has its own key on the site, its own permissions, its own technical user (`lighthouse-service`, `lighthouse-service-2`, …), its own operating mode and its own log. The signature of a command decides the connection; a command takes effect only there. No instance can read or change the permissions, the settings or the technical user of another one.
- **Primary instance:** the first instance is the primary instance. Only it updates the connector, switches the protection against deactivation and issues unlock codes, reaches the protective switches and the display of the connector, and removes it completely. For every further instance “Remove connector” means: only its own connection. Which instance is the primary one can be changed in the connector (**Make primary instance**).
- **What the instances know of each other:** the primary instance sees name, address and permissions of the further instances in the overview of the site. A further instance learns that it is not the primary one, and the name of another instance only once that instance has left security notes on the site (see below).
- **Shared security notes** (connector 0.24 and later): every instance leaves on the site what it decided about the findings (accepted, not relevant, intended, confirmed manually, with person, note and date), its exceptions for this site and its way of checking from outside. Every instance writes only its own entry; the report of the site brings every instance the entries of the others. A decision of another instance applies here as long as this instance has decided nothing itself, and is marked “Decided in the instance …”; for findings with files only for the same files, confirmations by hand for a year. **Reopen** sets it aside for this instance until the other instance decides anew; its entry stays untouched. Exceptions of other instances stand in the list of exceptions with their origin and can be set to **Do not apply here** there. The check from outside of another instance applies as long as this instance has chosen nothing of its own for the site. The instances do not talk to each other in this; the site is the only meeting point. Whoever has taken over a site can also forge such entries – like its other reports.
- **Sites reachable twice:** if a site is connected to this instance directly and also arrives through a coupled instance, it is listed only once: as an own site. It is recognised by the fixed identifier the connector reports (0.24 and later), not by its address. The coupling names such sites (“Connected directly here, therefore not adopted”).
- **Permissions:** every instance sets for its own connection what it may do on the site, at pairing and afterwards from Lighthouse – also upwards. On the site this can be locked per connection (“Changeable only here”).
- **Managing further instances:** with **Manage further Lighthouse instances of this site** (settings of the site → WP Lighthouse Connector → Access, or in the connector under “Access”) the primary instance takes over the supervision: every new connection waits until the primary instance approves it in the overview of the site; until then the site carries out none of its commands. There the primary instance also sets what a further instance may do (“Change”) and whether that instance can change it itself; it can also remove a connection. Without this setting the administrator in WordPress alone decides about further instances.
- **Locking the settings in WordPress:** with **Lock the connector settings in WordPress** the site only displays “Settings → WP Lighthouse”: no new pairing, no changed permissions, no disconnecting. Changes are made, and the lock is lifted, in the primary instance. Without a connected primary instance the lock does not hold; in an emergency `define( 'LIGHTHOUSE_CONNECTOR_UNLOCK', true );` in `wp-config.php` lifts it.
- **Plugins from a repository:** every instance installs from its repository onto the site without further questions. A plugin stays with the instance that delivered it. Another instance sees it with the source “Other instance” and the version offered there, and can trigger the update. The site fetches the package itself from the owner, in the version released for it there; the triggering instance receives neither the package nor any view of the other repository. An own package for such a plugin is not distributed.
- **Order:** changing commands of all instances run one after another through a queue on the site.

Limit: the separation applies to everything that goes through the connector. Whoever has “Backend sign-in” (with an administrator account of their own) or “Users” acts on the site as an administrator, however, and could change the pairings there; the lock of the settings closes this way in the interface. Whoever may install or update plugins brings program code onto the site – no setting of the connector protects against that. Give these permissions only to instances the site is entrusted to; for all others the inventory and, where wanted, settings or content are enough.

## Updating the connector

Lighthouse brings the connector that belongs to its version. After the start it is available under **Plugins → Own** as a released version (unless the same or a newer version is there already) and appears on the sites as an update. It is distributed like every own plugin: through “Distribute” or a policy for automatic updates with the scope Repository. If an update fails, the connector restores the previous version.

## Queue on the site

From connector 0.6 on, the site takes changing commands (install, update, activate, deactivate, delete) into a queue of its own, confirms them at once and then works through them itself. It reports the result to Lighthouse (`/connector/`); if that does not succeed, the result stays in the outbox of the site and goes out with the next contact. A broken request therefore no longer aborts an update. When the connector updates itself, the rest of the queue goes on in a new request with the new code.

## Protecting and removing the connector

Under **Sites → site → Overview** (connector 0.6 and later):

- **Protect from deactivation**: on the site the connector can no longer be deactivated or deleted, not even by administrators. For an exception Lighthouse creates an **unlock code**, which is entered in the connector under **Settings → WP Lighthouse**. It is valid for 30 minutes, usable once, and allows deactivating and deleting for 15 minutes. The emergency stop through `wp-config.php` always remains possible.
- **Recovery key** (connector 0.33 and later, primary instance): Lighthouse creates a long random key (256 bits) per site and keeps it encrypted; the site knows only its hash. Under **Overview → Recovery key** Lighthouse shows identifier and state (“stored on the site” or “being transferred”); **Show** names the key after the sign-in was confirmed again, **Regenerate** replaces it; both are logged. If Lighthouse does not reach the site, the site gets the new key with the answer to its next report. On the site an administrator enters it under **Settings → WP Lighthouse → Access**: the settings lock and the protection against deactivation are then lifted for good, the settings can be changed, the connector can be deactivated and deleted – even if the primary instance is never reachable again. After five wrong entries there is a pause of 15 minutes. The use stands in the log of the site; Lighthouse takes over the unlocked state with the next report, logs it and recommends a new key. It is locked again only when that is switched on explicitly in Lighthouse.
- **Remove connector completely**: Lighthouse has the connector remove itself: the technical user (its content goes to the recipient that was set), options, schedules and caches; then the plugin is deactivated and deleted. What could not be removed is reported. The site then disappears from Lighthouse.

## Polling mode

If Lighthouse cannot reach a site (in an internal network, for example), “The site fetches its jobs” is chosen under **Edit → Connection** (connector 0.5 and later). The site then asks Lighthouse for work about once a minute, carries out the commands and reports the results. Every command is signed only when it is fetched, and the connector checks it exactly as in direct operation.

- Polling runs through WP-Cron, that is, only when PHP runs on the site. Behind a page cache, visitors often do not start the cron. The connector (0.34 and later) therefore also asks with every view of the backend, once a minute at most and only after the page went out. It becomes reliable with a cron job at the hosting provider that calls, every minute, the address the connector shows under **Settings → WP Lighthouse** in the connection as “Cron job (every minute)” (then set `define( 'DISABLE_WP_CRON', true );` in `wp-config.php`).
- Changes (settings, permissions, protection, content, media, users, roles) are saved by Lighthouse at once as a job with a closing inventory; the site fetches them with its next poll, and the result stands in the job. Jobs wait up to 24 hours to be fetched.
- Requests from the interface (inventory, lists, reading settings) wait 40 seconds at most; what was not fetched by then is withdrawn. The inventory is caught up with the next poll in that case.
- The recovery key arrives with the answer to the next poll.
- **Session poll** (connector 0.35 and later): as long as somebody works on the site in Lighthouse (view of the site, settings, jobs, and for five more minutes), a scheduled poll stays and asks with requests that wait up to 20 seconds for work. New commands then run at once instead of with the next minute. A poll lasts four minutes at most this way and triggers the next one right after; Lighthouse holds 64 such requests at the same time at most. A proxy in front has to keep requests to `/connector/` open for at least 40 seconds (with Nginx the default of 60 seconds).
- The backend access works without asking the site: Lighthouse signs a sign-in ticket that is valid for one minute and only once; the browser carries it to the site.
- Instead of the availability of the address, Lighthouse watches the polls: if a site fetches nothing for ten minutes, it counts as disturbed.
- The site has to reach Lighthouse over HTTPS (`/connector/`); Lighthouse does not have to reach the site.

## Gateway

If a site refuses connections from the Lighthouse server, or lies in a network that can only be reached from another place, Lighthouse goes through a **gateway**: the same container, started with the command `gateway`. Lighthouse sends every request as a signed envelope over HTTPS to the gateway, which passes it on to the site and hands back the answer. The gateway can stand behind an ordinary reverse proxy.

- **Setting up:** under **Settings → Gateways** enter name and address. Lighthouse creates a token and shows it (later again through **Token**, after a confirmed sign-in; every display is logged). The token goes into the gateway container, see `compose.gateway.example.yml`. **Test** checks address and token.
- **Per site** under **Edit → Connection route**: *Direct*, *Via gateway* or *Direct, otherwise via gateway*. With the last choice Lighthouse tries the direct way first; if the site refuses the connection or does not answer while connecting, the same request goes through the gateway, and for the next ten minutes straight there. Nothing has to be entered on the site.
- **Security:** commands to the connector stay signed end to end; a gateway can delay or drop them, but neither forge nor change them. Envelope and answer are signed with the token (HMAC-SHA256, time stamp, a one-time value against replay). The gateway sees content a site returns. Outside the own network Lighthouse requires an HTTPS address. `LIGHTHOUSE_GATEWAY_ALLOW` (host names or endings such as `.example.org`, separated by commas) sets which sites a gateway may call at all.
- **Answers to strangers:** the gateway knows only `/relay`, `/check`, `/healthz` (answers `ok`, for monitoring and the proxy) and `/robots.txt` (keeps search engines out). Every other address – also the front page – gets an empty 404, so nobody learns what runs there. The gateway hangs only in the network of its reverse proxy, without a port of its own to the outside.
- **Messages** name the gateway when the gateway itself is the problem (not reachable, token refused), so that it does not appear as a fault of the site.

Environment variables of the gateway: `LIGHTHOUSE_GATEWAY_TOKEN` or `LIGHTHOUSE_GATEWAY_TOKEN_FILE` (required), `LIGHTHOUSE_LISTEN` (default `:8080`), `LIGHTHOUSE_GATEWAY_ALLOW` (hosts or endings like `.example.org` the gateway may reach; without it, every host – the example sets it). The gateway never relays to its own machine or to link-local addresses; a site there is reported as “the gateway may not call this site”.

## A locked REST API

Plugins that close the REST API to visitors who are not signed in would cut Lighthouse off. The connector excepts only its own addresses (`/wp-json/lighthouse/v1/…`) from such a lock: there it checks the signature of Lighthouse with every request and needs no signed-in user. For all other addresses the lock stays.

## Updates in the plugin list of WordPress

Plugins from the repository show their updates in the normal plugin list of the site as well; an administrator of the site can install them there as usual. Offered is the newest version the channel of the site allows. The connector fetches the package from Lighthouse only when the update starts, and checks size, checksum and signature. For these plugins only Lighthouse counts; updates from WordPress.org are hidden. The display can be switched off in the settings of the connector (locally or from Lighthouse).

The connector can be shut down on a site at once by setting `define( 'LIGHTHOUSE_CONNECTOR_DISABLED', true );` in `wp-config.php` or by deactivating the plugin.

## Site Health

The connector (0.43 and later) runs the checks of Site Health of WordPress once a day in the background and puts the results into its report. The overview of a site shows how many checks are critical and how many recommendations are open; **Show** lists all checks with result, area and description. This also works when the switch “Hide Site Health” hides the page in WordPress. After pairing, the results appear with the first background run (WP-Cron). Lighthouse takes over only known results (passed, recommended, critical), 60 checks at most, as plain text of limited length.

---

← [Installation and operation](Installation-and-operation) · [Contents](Home) · [Managing a site](Managing-a-site) →
