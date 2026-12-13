URL: https://econumo.com/docs/self-hosting/

# Self-Hosting

**Econumo Self-Hosted** gives you full control over your financial data by
running Econumo on your own infrastructure. It is free and MIT-licensed, and it
ships as a single self-contained binary: one small Docker image, or one Linux
executable, serving both the API and the web app. It stores data in SQLite by
default, with PostgreSQL as an option.

This section covers installing, configuring and running your instance.

---
## Contents

- [Installation](/docs/self-hosting/installation/): Docker or a single binary, HTTPS, upgrading
- [Configuration](/docs/self-hosting/configuration/): environment variables, database, email, sign-up, optional features
- [Single sign-on](/docs/self-hosting/single-sign-on/): Google, Apple, or your own OpenID Connect provider
- [Notifications](/docs/self-hosting/notifications/): web push and Telegram
- [Import bridges](/docs/self-hosting/import-bridges/): connect banks SimpleFIN doesn't cover, and write your own bridge
- [Multi-Currency Support](/docs/self-hosting/multi-currency/): currencies and exchange rates
- [Backups](/docs/self-hosting/backups/): copying, restoring, continuous replication
- [CLI commands](/docs/self-hosting/cli-commands/): managing users, currencies and data from the terminal
- [Debug](/docs/self-hosting/debug/): logs, health checks, start-up errors

The source code, issue tracker and release notes are on
[GitHub](https://github.com/econumo/econumo).
