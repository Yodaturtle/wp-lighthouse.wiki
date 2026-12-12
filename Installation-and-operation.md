# Installation and operation

## Installation

Requirement: Docker with Compose. The ready image `ghcr.io/yodaturtle/wp-lighthouse` runs on amd64, arm64 and armv7; the example `compose.example.yml` from the repository uses the tag `1`, which follows all 1.x releases.

```bash
docker compose -f compose.example.yml pull
docker compose -f compose.example.yml up -d
```

Every image of a release is rebuilt once a week with the current base packages; `pull` and `up -d` bring an installation up to date. To build the image yourself, use `build: .` instead of `image:` in a clone of the repository.

Inside the container Lighthouse listens on port 8080 and belongs behind a reverse proxy with TLS. On the first visit the interface leads through the setup (language, administrator, address, emergency key).

![Setup on the first visit](images/setup.png)

The setup is possible only once. Afterwards Lighthouse also marks the key directory (file `installed`). If Lighthouse starts with this key directory but an empty database – for instance because the data volume is missing –, the setup can only be completed with the emergency key of this installation; the emergency key stays the same. For a really new installation an empty key directory is used.

### Environment variables

| Variable | Default | Meaning |
|---|---|---|
| `LIGHTHOUSE_LISTEN` | `:8080` | Address the service listens on |
| `LIGHTHOUSE_DATA_DIR` | `/data` | Database and packages |
| `LIGHTHOUSE_KEY_DIR` | `<data directory>/keys` | Key files; mount apart from the data directory, writable for UID 10001 |
| `LIGHTHOUSE_TRUSTED_PROXIES` | empty | Addresses or networks of the reverse proxy (comma-separated) whose `X-Forwarded-For` is trusted |
| `LIGHTHOUSE_RESET_TOTP` | off | `1` removes the second factor of local accounts with their backup codes at start (lost authenticator app, no second administrator); remove it again afterwards |
| `LIGHTHOUSE_LOGIN_LOG` | off | `1` writes sign-in events to `<data directory>/login.log`, an absolute path to that file; for fail2ban, see below |
| `LIGHTHOUSE_OIDC_CLIENT_SECRET` | empty | Client secret of the single sign-on |
| `LIGHTHOUSE_SMTP_PASSWORD` | empty | Password of the SMTP account |
| `LIGHTHOUSE_M365_CLIENT_SECRET` | empty | Client secret for sending through Microsoft 365 (work account) |
| `LIGHTHOUSE_MSA_CLIENT_SECRET` | empty | Client secret for sending through a personal Microsoft account |
| `LIGHTHOUSE_SOURCES_ALLOW_PRIVATE` | off | `1` allows plugin sources (“Add from address”) in private networks |
| `LIGHTHOUSE_ALLOW_INSECURE` | off | `1` allows http instead of https; for development and tests only |
| `LOG_LEVEL` | `info` | `debug`, `info`, `warn`, `error` |
| `TZ` | UTC | Time zone, for example `Europe/Berlin`; applies to the time of automatic updates |

Everything else (name, address, OpenID Connect, rights, site groups, e-mail, automatic updates) is set in the interface.

The four secrets can be entered in the interface or given from outside. Each of these variables also exists with the ending `_FILE`; it then names a file with the value, for instance a Docker secret (`LIGHTHOUSE_SMTP_PASSWORD_FILE=/run/secrets/smtp_password`). Both forms at once, a missing or an empty file end the start with a message that names the variable. A value given from outside takes precedence over the stored one; the field in the interface then shows “Set by the environment” and is locked. The value is read at start; a change needs a restart.

### Ports

| Service | Port | Protocol | Reachability | Purpose |
|---|---|---|---|---|
| lighthouse | 8080 | HTTP | internal only, behind the reverse proxy | Interface, API, connector endpoints |

Outgoing connections: HTTPS to the paired sites, to `api.wordpress.org` and to coupled instances, SMTP to the configured mail server or HTTPS to Microsoft (`login.microsoftonline.com`, `graph.microsoft.com`) when mail is sent through Microsoft 365.

## Backing up Lighthouse

To be backed up:

- the data directory (database `lighthouse.db` and the folders `packages`, `docs` and `backups` with the backups of the sites; `fetched` and `tmp` are dispensable),
- the key directory (`instance.key`, `app.key`, `installed`) – keep it apart and protected,
- the emergency key from the setup – outside the server.

Without `app.key` stored secrets (the client secret of the sign-in, for example) can no longer be decrypted. If `instance.key` is lost, the sites have to be moved over with the emergency key or paired again.

## Login log for fail2ban

With `LIGHTHOUSE_LOGIN_LOG` Lighthouse writes one line per sign-in event:

```
2026-01-01T12:00:00+01:00 auth_failed ip=203.0.113.7 user="admin" reason=invalid_credentials scope=login
2026-01-01T12:00:05+01:00 auth_success ip=203.0.113.7 user="admin" method=password
```

Recorded are successful and failed sign-ins (local, passkey, single sign-on), attempts refused by the limit on failed attempts (`reason=rate_limited`), wrong codes of the second factor, failed confirmations of sensitive actions (`scope=stepup`), refused setups (`scope=setup`) and invalid coupling accesses (`scope=coupling`). For the address to be right, `LIGHTHOUSE_TRUSTED_PROXIES` has to name the reverse proxy. The file is opened anew for every line and may be rotated from outside. A matching fail2ban filter:

```
[Definition]
failregex = ^\S+ auth_failed ip=<HOST> 
```

---

← [Security model](Security-model) · [Contents](Home) · [Connecting sites](Connecting-sites) →
