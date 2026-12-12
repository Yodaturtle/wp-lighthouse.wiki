# WP Lighthouse – Manual

Central management for WordPress sites: inventory, updates, an own plugin repository and backend access – without additional ports and without making the sites less secure.

Lighthouse consists of two parts:

- **Lighthouse** – the central application (Go, one binary with the interface embedded, SQLite), run as a container.
- **WP Lighthouse Connector** – a WordPress plugin on every managed site.

> **Developed with AI.** This software – code, tests, texts and this manual – was developed with the help of AI. The code is tested automatically (unit, API and end-to-end tests against a real WordPress), but it has not been audited independently. Check it yourself before you use it in production.
>
> **Logo.** The Lighthouse logo (the lighthouse on the blue tile) was generated with AI. The lighthouse symbol on the settings page of the connector is the icon “lighthouse” from [Lucide](https://lucide.dev) (ISC License).

![Overview of a Lighthouse instance](images/overview.png)

This manual describes WP Lighthouse 0.74.4 with the WP Lighthouse Connector 0.52.2. The screenshots show a local demonstration environment with example data.

## Contents

1. [Features](Features)
2. [Security model](Security-model)
3. [Installation and operation](Installation-and-operation)
4. [Connecting sites](Connecting-sites)
5. [Managing a site](Managing-a-site)
6. [Security](Security)
7. [Backups and restoring](Backups-and-restoring)
8. [Plugins, themes and updates](Plugins-themes-and-updates)
9. [Working in the interface](Working-in-the-interface)
10. [Accounts and sign-in](Accounts-and-sign-in)
11. [Coupling instances](Coupling-instances)
12. [E-mail](E-mail)
13. [Retention and privacy](Retention-and-privacy)
14. [Interface for own plugins](Interface-for-own-plugins)
15. [Development and limits](Development-and-limits)
