# Working in the interface

## Quick search

The title bar holds a search field for sites, plugins (installed ones and those of the own repository with its archive), WordPress users and the areas of the application including the tabs of the settings. Lighthouse does not store users: an entry “search in users” opens the user list with the search word, and what that list has already read in the open window is found by the search by name. **Ctrl+K** (⌘K) leads into it from anywhere as long as no dialog is open; arrow keys and Enter choose, Escape empties the field and closes the list.

## Messages

Messages at the bottom right disappear by themselves. A click on a message closes all of them at once; what lies below is not clicked.

## Notifications

The **bell** in the title bar collects what Lighthouse has to tell. The number says what the own account has not seen yet; opening the bell or the list counts as seen. **Activity → Notifications** shows everything with filters by urgency, kind and site; the history of a site (view “Notifications”) only its own. A click opens the notification with its full text.

![Notifications](images/notifications.png)

- **What appears:** failed jobs, automatic updates, outages, new security findings and advisories – regardless of whether an e-mail is sent about them as well –, plus the two kinds below.
- **Changes made directly on the site** (connector 0.42 and later): the connector notes what happens in the backend of the site or through WP-CLI without Lighthouse having triggered it: plugins and themes installed, activated, deactivated, updated or deleted, updates of WordPress, new and removed administrators. What a command from Lighthouse does is not noted. The notes come with the next report of the site; who made the change is told only to an instance with the permission “Users”.
- **E-mails of the sites:** see “Report stopped e-mails to Lighthouse” under the functions of the connector. Such notifications go only to the primary instance of the site.
- **Who sees them:** notifications of a site are seen by accounts with access to its site group; likewise jobs that concern only sites of one group. All others are seen by system administrators only.
- **By e-mail as well:** under **Settings → Email** it can be chosen per kind whether it also goes to the recipients; “Changes made directly on a site” and “Reported emails of the sites” are off there at first.
- **Recipients per group:** in the dialog of a group (**Settings → Site groups**), “Also send notifications to” takes further addresses. They receive the same kinds as the general recipients, but only what concerns sites of this group: for jobs only their parts, for vulnerability advisories only those that hit one of their sites.
- **What comes from the site is text:** names, subject and content of a message of the site are limited, stored and shown as plain text, and only inserted as a value into fixed sentences. Every message counts once, even if the site repeats it; messages from the time before the pairing are discarded.
- **Retention:** 90 days, to be set under **Settings → Retention**; on the site the connector keeps its notes as long as its log.

Through the interface: `GET /api/notifications` (with `?site=` for one site) returns `items`, `unread` and `seen`; `POST /api/notifications/seen` with `{"id": …}` remembers up to where the account has seen them.

## Hiding

Every account can hide groups and single sites **for itself**: a site with “Hide” at the top of its page, a group in **Settings → Site groups**. What is hidden no longer appears anywhere for this account – not in lists, overview, search, plugins, security, jobs, bell and exports –, and direct requests end with “not found” as well, for system administrators also for their own actions (edit, delete, keys). E-mails to the address of the account leave it out. For all other accounts nothing changes; automatic updates, backups and monitoring carry on.

- **Showing again:** **My account → Hidden** lists everything with kind, group and time; “Show” brings it back.
- **Notice:** on hiding and on showing, all accounts with access to the group except the own one receive an e-mail; both are in the audit log.
- **Rights stay:** whoever edits the rights of an account does not see hidden groups; the rights on them stay as they were when saving. No sites can be put into a hidden group.
- **Limits:** hiding is a view, not a protection: a system administrator can show things again at any time and has access to server and database. Audit log and mail log stay complete, and notifications without a site (vulnerability advisories, for example) show all affected sites under the bell.

Through the interface: `GET /api/account/hidden`, `POST /api/account/hidden` with `{"kind": "group"|"site", "ref": …}`, `DELETE /api/account/hidden/{kind}/{ref}`.

## Right click

A right click opens a menu everywhere with what is possible at that place: on a table row Open, the buttons of the row and – for sites, plugins, security findings, jobs and users – further ways and actions; on a link Open, in a new tab and copy address; on a value Copy; in a dialog its buttons; on free space the actions of the page, Back and Reload. The entries trigger the same as the buttons, with the same confirmations. The menu can be operated with the keyboard (context menu key or Shift+F10, arrow keys, Enter, Escape). In input fields the menu of the browser stays.

## Current jobs

The overview shows under **Current jobs** what is happening on the sites right now: every running job with a progress bar and its parts (site, action, state: waiting, waiting for the poll of the site, running, done, failed), then those finished in the last 15 minutes. A click opens the job with all its parts.

![A job with its parts](images/job.png)

- **Live:** the server reports every change at once to all open windows (server-sent events under `/api/events`). This also applies to jobs a coupled instance triggers on own sites: they run here as a job of their own and appear at once, even if nobody does anything here. A job on a site of another instance shows its progress there (“Running at “Partner”: 2 of 3 done”).
- **Resources:** at rest every window holds only one open connection; there are no requests then. A message only says *that* something changed; the window reads the new state through the usual interface with the rights of the account. Messages are bundled briefly, so even a job with many parts wakes a window a few times a second at most. A window in the background closes the connection after a minute; 200 connections are open at the same time at most.
- **Without the live connection** (behind a proxy that buffers answers, for example) the window asks every few seconds as before; the overview then shows “Periodic refresh” instead of “Live”. Nginx passes the messages on without further settings, because Lighthouse sets `X-Accel-Buffering: no`; a read timeout of the proxy below 30 seconds cuts the connection regularly, and it is then set up again.

Failed parts of a job can be repeated or **discarded** when the fault was settled another way; the job then no longer counts as failed.

## Customizing the overview

**Overview → Customize** sets per account which key figures appear in which order, whether the list of sites shows the sites that need action or all sites, and whether the current and the last jobs are shown. Besides the seven preset key figures there are also sites with updates, connector not reporting, website not reachable, certificate expiring and running jobs to choose from. The switch above the list of sites remembers the last choice. “Default” restores the presets.

**Charts** (can be switched off under Customize, where it is also set how many stand side by side: automatically by width, or 2 to 6): state of the sites as a ring (fine, updates pending, disturbed, not connected), parts of jobs done and failed in the last 14 days, WordPress and PHP versions, the sites with the most pending updates, the slowest answers and – for sites with the right “Manage” – the space of their backups. Bars lead to the site concerned. Only what the own account sees is counted.

## Language

Lighthouse is available in English and German.

- **Language of the instance:** it is chosen at setup and can be changed under **Settings → General** (“Default language”). The sign-in page, e-mails, the privacy report and its exports, the instructions in the backups and everything Lighthouse stores as finished text (progress messages, for example) appear in it. The setup itself starts in the language of the browser.
- **Own language:** every account can choose another language at the bottom of the sidebar, or follow the instance. This applies to the interface, to messages and error texts, to CSV exports and to the file names of downloaded backups. The choice is stored with the account and also in the local storage of the browser, so that the interface already appears in the right language while loading.
- **Audit log and jobs** are stored by Lighthouse as a reference to the text and shown to every person in their language.
- **Plugins:** WP Lighthouse Connector and WP Lighthouse Restore have English source texts and a German translation; they follow the language of the WordPress site or of the signed-in WordPress account. What the connector reports to Lighthouse comes in the language of the site.
- **A further language:** one more file `internal/lang/<code>.json` with the same keys, entered in `internal/lang/lang.go` and `web/src/lib/i18n.js`.

---

← [Plugins, themes and updates](Plugins-themes-and-updates) · [Contents](Home) · [Accounts and sign-in](Accounts-and-sign-in) →
