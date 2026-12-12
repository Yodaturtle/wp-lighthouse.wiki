# Managing a site

## Settings of WordPress

In the **Settings** tab of a site, WordPress comes first (connector 0.12 and later): General, Writing, Reading, Discussion, Media, Permalinks and Privacy, with the same details as in the backend. The same form changes the settings of several sites at once (select sites → Settings).

![Settings of a site: WordPress, the connector and the plugins](images/site-settings.png)

- The addresses of the site are shown but not changed: a wrong value would cut the site off, also from Lighthouse.
- A new administrator address applies at once; WordPress sends no mail for it.
- The installed languages are offered. Pretty permalinks cannot be changed to plain ones, because Lighthouse reaches the site through them.
- The tab first names only the plugins with settings; the settings of a plugin are read only when it is clicked (connector 0.46 and later, older ones send everything at once). Lighthouse remembers the plugins it read and the one opened last per site for ten minutes; on opening again it reads the plugin anew in the background.

## Pages of the plugins in the backend

In the **Plugins** tab of a site, **Open** opens the backend pages of a plugin directly, signed in and, with embedding switched on, inside Lighthouse; if there are several pages, the choice appears first, with the menu they stand under (connector 0.16 and later, permission “Backend sign-in”).

- The connector notes the pages when an administrator opens the backend, also through Lighthouse. They are assigned by the code that draws them: it lies in the folder of the plugin.
- After the sign-in the connector opens only pages it has seen in the menu itself. Anything else leads to the dashboard.
- Pages of WordPress itself and menu items that only point to a list of entries do not appear.

## Content, media and users

The view of a site has the tabs **Content**, **Media** and **Users** (connector 0.7 and later). The lists are read live from the site every time they are opened; Lighthouse stores nothing of them.

![Pages of a site in their structure](images/site-content.png)

- The permissions “Content and media” and “Users” are required. They apply on the site at once, also when they are withdrawn.
- Pages stand in their structure: sub-pages indented under their page, in the order of WordPress (connector 0.12 and later, up to 1000 pages). Posts stay a list by date of change.
- An entry shows its **media** beside its content: the featured image and the files of the media library that the content uses. A file of the media library names its **usage**: as a featured image, in the content of pages and posts (also of other content types), in fields as page builders create them, and as logo or site icon. From both places a click leads to the other.
- With the permission “Embed backend”, **Preview**, **Editor** (per entry in the list and in the dialog of an entry) and **Open backend** open the site inside Lighthouse instead of in a new tab; for sites of a coupled instance, that instance allows this one the frame (both instances 0.30 and later, connector 0.18 and later); drafts appear as a preview. If the site does not report in the frame, for instance because its web server forbids every embedding, Lighthouse offers the new tab.
- **Own account:** the backend sign-in signs in the WordPress account with the e-mail address of the person. If there is none, the sign-in page of the site opens and the person signs in there. The technical user works only inside the commands of Lighthouse, which are logged; it has neither a password sign-in nor a browser session (connector 0.23 and later; Lighthouse does not offer the backend sign-in to older connectors). Central accounts bring the address from the identity provider; for local accounts a system administrator enters it.
- If the frame stays empty, **Check cause** (connector 0.17 and later; for sites of a coupled instance through that instance, both 0.31 and later) looks for the reason: whether the site allows the embedding (permissions, HTTPS), whether Lighthouse is opened at the address the site was paired with, whether its web server forbids frames in general (`X-Frame-Options`, `frame-ancestors`), and what the site noted at the last attempts: did the sign-in arrive, and did requests with a session follow? If the sign-in arrives but no session, the browser does not keep the cookies in the frame. From connector 0.19 on it also names the size of the answer to the sign-in: proxies with a small buffer for headers (Nginx default 4 KB) answer larger ones with **502 Bad Gateway**; the remedy is a larger buffer, for example `proxy_buffer_size 16k; proxy_buffers 8 16k; proxy_busy_buffers_size 32k;`.
- The connector carries out the actions through the REST interface of WordPress as the technical user. Checks, revisions and hooks behave as in the backend.
- Content is edited as source text. If somebody has changed the entry on the site in the meantime, nothing is overwritten. For the block editor, “Edit in the backend” or “Open in the editor” leads straight into the editor of the entry.
- The media library loads page by page; **Load all** fetches all files at once if wanted.
- Uploads go through Lighthouse: the site fetches the file and checks size and checksum from the signed command. The upload limit of the site applies, 64 MB at most. Previews come along as small embedded images; the browser loads nothing directly from the site.
- Users: e-mails go out from Lighthouse only after an explicit confirmation (access details for new users, the link for a new password). Lighthouse never sets passwords itself. The technical user and the last administrator of a site are protected. When deleting, it has to be decided whether the content is handed over or deleted as well.
- Rights: viewing content and media from “Read”, changing them from “Manage”. Users only with “Manage”; creating, changing and deleting require a confirmed sign-in. The audit log names the action, never the content.
- Sites of coupled instances are managed through the owning instance (coupling access with the right “Manage”); both instances log.

## Menus

The **Menus** tab of a site (connector 0.46 and later, permission “Content and media”) manages classic menus with the locations of the theme, and the navigations of block themes. The menus stand on the left, the entries of the chosen one on the right as a tree.

- **New menu** creates a classic menu or a navigation (what fits the active theme is suggested). **Delete menu** removes a classic menu; a navigation moves to the trash.
- Entries point to pages, posts, categories and other content WordPress offers for menus (search while typing), or as a custom link to an address with `http`, `https`, `mailto`, `tel`, a path or `#`. An empty label takes the title of the content. “Open in a new window” per entry.
- Entries can be dragged with the mouse: onto the upper or lower edge of another entry to place them before or after it, onto its middle to place them below it (with everything below them; a line or a frame shows where the entry lands). The arrows of a row move an entry up or down, below the entry above it, or one level up (up to eight levels). Removing an entry lets the entries below it move up to its place. Nothing is saved before **Save**; **Reset** discards.
- Classic menus: the name and the **Locations in the theme** stand above the entries. What Lighthouse does not edit (CSS classes, description, title attribute) is kept.
- Navigations: blocks that are no links (page list, home link, search, social icons …) stand in the list as a block and can be moved and removed, but not edited. Formatted labels stay as long as the text stays the same. Which navigation a block theme shows is decided by the theme.
- If somebody has changed the menu on the site in the meantime, nothing is overwritten; after every save Lighthouse reads the menu anew, because the entries of a navigation get their identifiers from the content. Viewing from “Read”, changing from “Manage”; changes are in the audit log, the content of the entries is not. Sites of coupled instances go through the owning instance.

## Roles and capabilities

Under **Settings → WordPress** there is the tab **Roles** (connector 0.31 and later, permission “Users”, “Manage” in Lighthouse; if the site does not share its settings, **Roles** stands on the left as an entry of its own). On the left are the roles with the number of their users and, below them, the groups of capabilities with “total/assigned”: **Core** (General, Themes, Posts, Pages, Plugins, Users, Deprecated), **Custom content types** (the capabilities of every content type with a backend screen) and **Custom capabilities** (all other capabilities, grouped by the installed plugin whose folder name occurs in the capability, otherwise by their first word). On the right are the capabilities of the chosen role as switches in columns, with a quick filter, “Assigned only”, a switch for all capabilities shown, and the choice between plain names (core capabilities with names of their own) and technical names.

![Roles and capabilities of a site](images/site-roles.png)

- Above the list: **New role** (empty or with the capabilities of another one), **Copy**, **Rename**, **Delete**, **Own capability**, **Remove capability**.
- **Review changes** lists the capabilities that are added and removed; nothing is saved before this confirmation. Everything applies at once to the users of the role.
- The **Administrator** keeps every capability it has (adding is possible) and cannot be deleted; all administrators and the technical user of Lighthouse depend on it. The default role for new users can only be deleted once another one is chosen under “General”. If a role has users, deleting it requires a replacement role.
- An own capability is first given to the administrator. Capabilities that belong neither to WordPress itself nor to a content type can be removed; they disappear from all roles.
- The audit log names every change with before and after: name old → new, capabilities added and removed, and on deletion the capabilities of the role and the replacement role.
- Changes require a confirmed sign-in. Sites of coupled instances go through their instance (Lighthouse 0.46 and later there).

## Users across all sites

The menu item **Users** lays the WordPress accounts of all sites on top of each other: one row per person, with the sites on which the person has an account, and the roles. It appears for accounts that may manage at least one site.

![WordPress users across all sites](images/users.png)

- The sites with the permission “Users” for which the right “Manage” exists are read, live at every opening. Lighthouse stores no user lists. The view names sites that are missing or do not answer.
- Accounts are merged by their e-mail address (ignoring case); accounts without an address by their user name. The technical users of the connections are not in the list.
- Filters by site and role, search over name, e-mail and user name.
- Which accounts of a site appear is set in the settings of its connector (section “User overview”, in Lighthouse and in WordPress): only accounts with the chosen roles, all of them without a selection. A site with many read-only accounts can thus be limited to its administrators. The user list of a site always shows all accounts (connector 0.23 and later).
- The dialog of a row shows user name and role per site. From there: create the account on further sites, change the role on the selected sites, or remove the account. “Create user” creates a new account on any number of sites at once.
- Only roles that exist on all selected sites can be chosen. On removal the content goes to a person who has an account on all selected sites, or it is deleted as well.
- Every site carries out its command itself, with the same checks as in the “Users” tab of the site (confirmed sign-in, protection of the last administrator, audit log). If one site refuses, the others go on; the result stands per site in a table.
- Access details go out by e-mail only after ticking a box and a confirmation; then every selected site sends its own e-mail.

## Files of the site

The **Files** tab of a site opens its WordPress folder: folders and files with size, time of change and permissions, a path bar, search. A click opens a folder; text files up to 1 MB open in a plain editor, everything else is downloaded. **Upload** puts files into the open folder (an existing file only after a confirmation), **New folder** creates one, **Delete** removes files and – after a confirmation, with their content – folders.

![The files of a site](images/site-files.png)

- **Requirements:** connector 0.44 and later, the site grants the permission **Files** (a permission of its own, not part of the defaults; to be granted under settings of the site → Permissions or in WordPress), the site is called directly, and in Lighthouse the right “Manage”.
- **Sites of coupled instances** (both instances 0.60 and later): the tab works the same way there. Every piece goes through the instance that manages the site; it checks path and permission once more and logs who read, wrote or deleted through which coupling access. The coupling access has to be allowed to manage the site (right “Manage”) – with it plugins can be installed there anyway. The same applies to “Fetch folder as ZIP”: the archive ends up with the instance that asked for it. For everything but the look into a folder the sign-in has to be freshly confirmed.
- **What the permission means:** whoever may write files of a site can run code there – as with the permission “Plugins”. It belongs only on sites where that is intended. `wp-config.php` can be read and changed like any other file.
- **Limits on the site:** everything stays inside the WordPress folder. Steps upwards (`..`) are refused, and so are paths that lead out through a link; a link is deleted as a link, its target stays. The folder of the connector and its early-loaded file can be read but neither changed nor deleted this way, not even through a folder that contains them.
- **Transfer:** files go in pieces through signed commands, in both directions without being stored in Lighthouse; the upload limit of PHP plays no role (limit per file: 2 GB). An uploaded file takes its place only when all pieces are there and size and SHA-256 fit; a replaced file keeps its permissions. If a file changes while it is downloaded, the transfer stops.
- **Editor:** it saves only over the file it opened: if the file was changed on the site in the meantime, nothing is overwritten.
- **Audit log:** Lighthouse logs reading, writing, deleting and creating with the path; the site notes every file once in its log.

Through the interface (all under `/api/sites/{id}/files`): `GET ?path=` list; `GET /text?path=` and `PUT /text` with `{"path", "text", "sha256"}` (editor); `POST /ticket` with `{"path"}`, then `GET /download?ticket=…` (valid once, for one minute); `PUT /content?path=…[&overwrite=1]` with the file as content; `POST /folder` with `{"path"}`; `DELETE ?path=…[&recursive=1]`.

## Fetching a plugin or theme as a ZIP

In the tabs **Plugins** and **Themes** of a site, **ZIP** fetches the folder as it lies on the site (connector 0.43 and later, permission “Plugins”, the site is called directly, in Lighthouse the right “Manage”; also for sites of coupled instances). The job shows the progress; when it is finished, the job offers **Download**.

- **Procedure:** the site builds the archive once in its temporary folder (random name, 20,000 files and 512 MB at most, links stay out), Lighthouse reads it in pieces of 768 KB with one signed command each and has it deleted afterwards; an archive left behind is removed by the site after an hour. So the upload limit of PHP plays no role, and a piece that gets lost on the way is simply read again.
- **Check:** size (600 MB at most) and SHA-256 have to match what the site named beforehand, and the file has to open as a ZIP; otherwise it is discarded. Lighthouse never unpacks the archive and hands it out only as a file to save.
- **Retention:** 7 days, to be set under **Settings → Retention** (“Fetched archives”). Whoever may manage the site may download; every download is in the audit log.

Through the interface: `POST /api/jobs` with `"action": "code.pack"` and `"file"` (plugin) or `"theme"`, then `GET /api/jobs/{id}/files` and `GET /api/job-items/{item_id}/file`.

## Staging copy

In the overview of a site, **Create staging** makes a copy of the site to try out updates, plugins or changes without risk (connector 0.17 and later, permission “Staging copies” of the site, right “Manage” in Lighthouse; not in polling mode).

- **Place:** a subfolder of the site (`/staging`, the name can be chosen) or an empty folder on the same webspace with an address of its own, for instance a subdomain that the hosting provider points to this folder beforehand. Before copying, the connector checks with a test file that the address serves exactly this folder.
- **Copy:** files and database of the site. The tables lie in the same database under a prefix of their own; addresses and paths are rewritten, also in serialized data. Caches, the backup folders of UpdraftPlus, BackWPup, WPvivid, All-in-One WP Migration and Duplicator, and version control stay out.
- **The database in detail** (connector 0.41 and later): foreign keys in the copy point to the tables of the copy. Tables are read in the order of their key, also with a key of several columns; computed columns are filled by the database itself. Views and triggers are not copied; their number stands in the result and at the copy in the overview.
- **Addresses:** the address of the site is rewritten with `http` and `https`, with and without `www.`, in JSON, URL-encoded and without a scheme (`//…`). Content packed as Base64 stays as it is.
- **Files:** large files (from 64 MB) are copied in parts over several steps. Before every file the free space is checked; if it is not enough, the copy stops with a message.
- **While it is built** (connector 0.46.1 and later) the folder of the copy answers with 503; the WordPress installer is never reachable, not even after an abort. A backup of the site leaves the copy out, folder and tables.
- **Sealed off:** the copy shows itself only to signed-in users (the same accounts as on the site), sends no e-mails, runs no schedules, asks search engines to stay away and does not know the pairing with Lighthouse; its connector stays switched off.
- **Procedure:** Lighthouse has the copy built in steps of a few seconds and shows the progress under “Current jobs”. A site has one copy at most. **Rebuild** replaces it with the current state, **Delete** removes tables and files; only a folder that carries the mark of this copy is deleted, a folder of its own stays in place, empty.
- **Limits:** the copy is no frozen state: what is changed on the site while copying may partly be in the copy and partly be missing. Changes do not flow back to the site. For Nginx the address rules of the server apply; a copy in a subfolder needs a rule of its own there. Sites whose WordPress lies in a folder of its own beside the address, and multisite, are not supported.

---

← [Connecting sites](Connecting-sites) · [Contents](Home) · [Security](Security) →
