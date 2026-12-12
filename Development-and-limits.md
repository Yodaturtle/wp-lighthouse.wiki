# Development and limits

## Development

> **Developed with AI.** Source code, tests, language files and translations were produced with the help of AI. Review changes and contributions accordingly.

```bash
go test ./...                     # tests of the server
cd web && npm ci && npm run build # build the interface (it is embedded into the binary)
go run ./cmd/lighthouse           # start; LIGHTHOUSE_ALLOW_INSECURE=1 for http
```

For development and tests only: the constant `LIGHTHOUSE_CONNECTOR_ALLOW_INSECURE` in the `wp-config.php` of a site allows a Lighthouse address without HTTPS.

Structure:

```text
cmd/lighthouse     entry point
internal/api       HTTP layer, sessions, connector endpoints
internal/app       business logic: pairing, commands, repository, jobs, monitoring, notifications
internal/bundle    packs the shipped plugins as installable archives
plugins            WP Lighthouse Connector and WP Lighthouse Restore (source, embedded into the binary)
internal/auth      passwords, second factor, rights, OpenID Connect, rate limiting (passkeys and backup codes: internal/app/passkeys.go)
internal/keys      keys, signatures, encryption of stored secrets
internal/lang      language files (de.json, en.json) for interface and server
internal/mail      e-mail: building the messages, SMTP, Microsoft Graph and the sign-in at Microsoft
internal/protocol  message format between Lighthouse and the connector
internal/repo      checking plugin packages, comparing versions
internal/store     SQLite, migrations, queries
internal/wporg     adapter for the plugin directory of WordPress.org (read-only)
web                interface (Svelte)
```

All visible texts of interface and server are in one language file per language, `internal/lang/de.json` and `internal/lang/en.json`, structured by areas and with English keys. German is the base language: if a language lacks a text, the German one appears; a test (`internal/lang/packs_test.go`) keeps keys, placeholders and line breaks of all languages congruent. The interface reads them through [i18next](https://www.i18next.com/) (`tr('common.save')`, with values `tr('common.failed_of_total', { failed, total })`). The server embeds the same files: error messages carry keys and values, it renders e-mails itself (`lang.T`), and what it stores or passes on (audit log, results of jobs, security findings) it keeps as a reference – `@` + key, followed by the values as JSON –, which the interface translates into the chosen language when displaying. Older entries without a reference appear unchanged. A test (`internal/webui/lang_test.go`) checks that every key used exists and no key is unused. A further language is a further file with the same keys.

The connector follows the WordPress standard: English source texts with the text domain `lighthouse-connector`; the German translation is in `languages/` (`.po`, `.mo` and `.l10n.php`, also for de_DE_formal, de_AT and de_CH). Messages of the connector to Lighthouse appear in the language of the site.

## Limits

- WordPress multisite is not supported.
- Paid plugins are updated only through their own licence on the site concerned.
- The check after an update recognises faults that affect the front page; it does not recognise faults that occur only in the backend.

---

← [Interface for own plugins](Interface-for-own-plugins) · [Contents](Home)
