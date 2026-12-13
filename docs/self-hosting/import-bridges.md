URL: https://econumo.com/docs/self-hosting/import-bridges/

# Import bridges: connect any bank

Econumo imports bank transactions through [SimpleFIN](/docs/user-guide/simplefin/).
For a bank SimpleFIN doesn't cover, you can run a **bridge**: a small HTTP
service that reads your bank and speaks the same protocol. Econumo treats each
bridge as one more import source. Users connect it in Settings, map its
accounts, sync, and see its import history, exactly as with SimpleFIN. (An
import bridge is something you run yourself. It is not SimpleFIN Bridge, the
paid service.)

Econumo ships no bank connectors itself. A bridge lives in its own repository,
written by you or by someone in the community. The
[example bridge](https://github.com/econumo/bridge-example) serves made-up data
and is the template to copy.

**Note**
Import bridges arrive in the release after v1.8.1. They are not in v1.8.1 or
earlier. Until that release is out, build an Econumo image from the
[source](https://github.com/econumo/econumo) to try them.

## In this section

- [Add a bridge to your instance](/docs/self-hosting/import-bridges/#add-a-bridge-to-your-instance)
- [Security](/docs/self-hosting/import-bridges/#security)
- [Renaming and removing bridges](/docs/self-hosting/import-bridges/#renaming-and-removing-bridges)
- [Write your own bridge](/docs/self-hosting/import-bridges/#write-your-own-bridge)
- [The protocol in short](/docs/self-hosting/import-bridges/#the-protocol-in-short)
- [Check your bridge](/docs/self-hosting/import-bridges/#check-your-bridge)
- [Share it with the community](/docs/self-hosting/import-bridges/#share-it-with-the-community)

---
## Add a bridge to your instance

### The setting

List your bridges in `ECONUMO_IMPORT_BRIDGES` as comma-separated `Name=URL`
entries:

```dotenv
ECONUMO_IMPORT_BRIDGES=Monobank=http://mono-bridge:8192,City Bank=https://city-bridge.example.net
```

- **Up to 10 entries.**
- **Name**: 1–32 characters: letters, digits, spaces and dashes, starting with
  a letter or a digit. Users see it as you wrote it: as the row in Settings,
  the page title, and the source of imported transactions.
- **URL**: an origin only. `http` or `https`, a host name or IP address, and
  an optional port, with no path, user, password or query. Host names can't
  contain underscores, so a Compose service called `city_bridge` won't work;
  name it `city-bridge`.
- **No duplicates.** Two entries can't have names with the same id (see
  [Renaming and removing bridges](/docs/self-hosting/import-bridges/#renaming-and-removing-bridges)),
  such as `City Bank` and `City-Bank`, or point at the same origin.

Plain `http://` and private or LAN addresses are allowed, because you chose
them. You don't need `ECONUMO_IMPORT_ALLOW_PRIVATE_HOSTS` for bridges.
Bridges work whether SimpleFIN is on or off.

A mistake in the setting stops the server at start-up with a message such as
`ECONUMO_IMPORT_BRIDGES: entry 2: has an invalid address`. The message gives
the entry's position and never repeats its URL.

### Run a bridge next to Econumo with Docker Compose

Add the bridge as a service in the same Compose project as Econumo, so Econumo
reaches it by its service name. For the example bridge:

```sh
git clone https://github.com/econumo/bridge-example
printf 'BRIDGE_TOKEN=%s\n' "$(openssl rand -hex 32)" > bridge.env
chmod 600 bridge.env
```

`bridge.env` holds the token, which gives access to the bank feed: keep it out
of version control (add it to `.gitignore` if the folder is a Git checkout).

In `docker-compose.yml`, next to the `econumo` service:

```yaml
services:
  econumo:
    # ... unchanged ...

  example-bridge:
    build: ./bridge-example
    env_file:
      - bridge.env
    restart: unless-stopped
```

In Econumo's `.env`:

```dotenv
ECONUMO_IMPORT_BRIDGES=Example=http://example-bridge:8192
```

Then run `docker compose up -d`. Compose builds the bridge's image the first
time. The bridge publishes no port, so only containers in the project can
reach it, and its token stays in `bridge.env`, not in Econumo's `.env`.

Without Docker, run the bridge on the same machine and use
`ECONUMO_IMPORT_BRIDGES=Example=http://localhost:8192`.

### Connect it in the app

The person whose bank the bridge reads opens **Settings**. The bridge has its
own row, named as in the setting, next to SimpleFIN. They open it, paste the
bridge's token (the value of `BRIDGE_TOKEN`), and continue as for
[SimpleFIN](/docs/user-guide/simplefin/): a passphrase, account mapping,
**Sync now** and the import history.

As with SimpleFIN, the page needs Econumo opened over HTTPS or on `localhost`:
the browser encrypts the bridge's access address with the user's passphrase
before it is stored.

**Disconnect** deletes that user's connection: its account mappings and import
history. Transactions already imported stay. Nothing is revoked at the bridge
or the bank. To cut access off, change the bridge's token.

### Pending transactions

A bridge can also send the bank's holds: purchases the bank shows but hasn't
booked yet. Econumo shows them read-only on the mapped account, never counts
them in balances, and imports the purchase once the bank books it. Each
connection's page has a **Show pending transactions** switch, on by default.
Whether you get holds depends on the bridge.

---
## Security

- **Plain `http://` sends the token in clear text** between Econumo and the
  bridge, and so does every request's access password. That's fine on a
  Compose network or on one machine. Across a LAN or the internet, use
  `https://`.
- **Keep the token out of logs.** The claim request carries the token in its
  path (`/claim/<token>`). If a proxy in front of the bridge logs request
  paths, leave `/claim/` out of its logs.
- **Give the bridge its own origin.** Don't put anything else on that scheme,
  host and port: Econumo sends requests to paths on it.
- **One bridge serves one person's bank.** Whoever holds a bridge's token can
  read that feed. Every user of your instance sees every bridge's row in
  Settings, but only someone with its token can connect. A second person's bank
  is a second bridge instance, with its own token and its own entry.
- Econumo sends what a user enters for a bridge only to that bridge's address.
  It never follows a redirect from a bridge and uses no proxy from the
  environment.

---
## Renaming and removing bridges

Econumo derives an id from each name: lowercase, with spaces turned into
dashes (`City Bank` becomes `city-bank`). Every user's connection, account
mappings and import history are stored under that id, so:

- **Keep names stable.** If a new name changes the id (`Monobank` to
  `Mono Bank`), the old connections are hidden and users must connect again.
  Putting the old name back brings them back.
- **Changes that keep the id** (`city bank` to `City-Bank`) change nothing
  stored. Users see the new name within about 10 minutes.
- **A different bank needs a different id.** If you point an entry at another
  bank, give it a name with a new id, or reconnecting users keep the old
  bank's mappings and history.
- **Removing an entry** hides its row and connections. The data stays until
  you delete it, and comes back if the entry returns.

Three [CLI commands](/docs/self-hosting/cli-commands/#import-bridges) manage
stored connections for every user at once. `bridge:list` only reads, so it
works on a running server:

```sh
docker compose exec econumo /app/econumo bridge:list
```

To rename a bridge without anyone reconnecting, stop Econumo, run
`bridge:rename`, then change the name in `.env`:

```sh
docker compose stop econumo
docker compose run --rm --entrypoint /app/econumo econumo bridge:rename Monobank "Mono Bank"
# now change Monobank to "Mono Bank" in ECONUMO_IMPORT_BRIDGES in .env
docker compose up -d
```

To delete every user's connection to a bridge you no longer run, stop Econumo,
remove the entry from `.env`, then run `bridge:delete`. Without `--force` it
only prints what it would delete:

```sh
docker compose stop econumo
# now remove "Old Bank" from ECONUMO_IMPORT_BRIDGES in .env
docker compose run --rm --entrypoint /app/econumo econumo bridge:delete "Old Bank" --force
docker compose up -d
```

Use `docker compose run`, not `exec`: `run` starts a fresh container that reads
the edited `.env`. Only rename a bridge onto the same bridge. The stored
credentials belong to the address they were claimed from.

---
## Write your own bridge

A bridge is an HTTP server that answers two requests. It needs no database,
and it can be written in any language. To start:

1. Copy the [example bridge](https://github.com/econumo/bridge-example). It is
   one small Go package with no dependencies beyond the standard library.
2. Keep `main.go`: it handles the token, the protocol and the JSON, and knows
   nothing about banks.
3. Replace `connector.go`. It has three functions:
   - `ListAccounts` returns the accounts the bank shows.
   - `ListTransactions` returns one account's booked transactions between two
     moments.
   - `ListPending` returns the account's holds, or nothing if the bank doesn't
     show them.
4. Read the bank's own settings, such as an API key, from environment
   variables.
5. Run the tests while you work: `go vet ./... && go test ./...`.

To try the example as it is, make a token and run it:

```sh
openssl rand -hex 32
BRIDGE_TOKEN=<your token> go run .
```

It listens on port 8192 (set `PORT` to change it) and serves an "Example Bank"
with a Checking and a Savings account.

Writing in another language? The repository's
[PROTOCOL.md](https://github.com/econumo/bridge-example/blob/main/PROTOCOL.md)
is the whole contract. Using a coding agent? Point it at the repository's
`AGENTS.md`.

---
## The protocol in short

[PROTOCOL.md](https://github.com/econumo/bridge-example/blob/main/PROTOCOL.md)
is the source of truth. This is the shape of it.

**Settings.** `BRIDGE_TOKEN` is the secret the operator sets and the user
pastes into Econumo. It must be at least 32 characters from
`A-Z a-z 0-9 . _ ~ -`; refuse to start otherwise.

**1. Claim: `POST /claim/<token>`**, with an empty body.

- If the token matches, answer `200` with the **access URL** as plain text, for
  example `http://bridge:<password>@bridge.example.com:8192`. It must be on the
  same origin as the address in `ECONUMO_IMPORT_BRIDGES` (build it from the
  request's `Host` header and `X-Forwarded-Proto`), and carry a user and a
  password that is not the token. Derive the password from the token, for
  example with an HMAC, so nothing is stored and the claim can be repeated.
- A wrong token gets `403`. Compare tokens in constant time.

**2. Accounts: `GET <access URL>/accounts`**, with Basic authentication from
the access URL.

- `balances-only=1`: the account list, without transactions.
- Otherwise `start-date` and `end-date`, in Unix seconds, with the end
  excluded. Return every booked transaction with
  `start-date <= posted < end-date`. Filter by the timestamp, not by the day:
  Econumo asks from the user's local midnight, which is rarely midnight in UTC.
  Econumo asks for at most 400 days at a time.
- `pending=1` comes with every transaction request. A bridge that can see the
  bank's holds adds them with `"pending": true`; one that can't ignores it.
- A wrong password gets `401` or `403`, and Econumo asks the user to reconnect.
  Any other error (say `502` when the bank is down) means "try again later".
  Econumo never follows a redirect.

The answer is JSON:

```json
{
  "errors": [],
  "accounts": [
    {
      "org": { "name": "Example Bank" },
      "id": "checking",
      "name": "Checking",
      "currency": "USD",
      "balance": "1520.37",
      "transactions": [
        {
          "id": "checking-20260301",
          "posted": 1772366400,
          "amount": "-4.50",
          "description": "Card payment",
          "payee": "Corner Coffee",
          "pending": false
        }
      ]
    }
  ]
}
```

`amount` and `balance` are decimal strings; a negative amount is money out.
Strings in `errors` are shown to the user with the sync in Import history.

**Rules.**

- Account ids and transaction ids never change, and they are unique: account
  ids across the bridge (ignoring case and spaces), transaction ids within an
  account. Econumo imports a row once and recognizes it by its id afterwards,
  so two payments that share an id import as one. If the bank gives no id,
  build one from fields that never change and tell payments apart.
- A booked transaction keeps its id, time and amount. Return a row as booked
  only once it won't change.
- Holds are the full list the bank shows **now**, whatever the date range.
  After a sync with no `errors` whose range reaches today, a hold you stopped
  returning disappears from Econumo. After other syncs it stays, and a hold
  not seen for 14 days is dropped. Never send the same id as both pending and
  booked.
- Every response is under 16 MiB.
- No response or error text contains a secret, except the access URL in the
  claim answer.
- Behind an HTTPS proxy, the proxy must pass the original `Host` header and
  send `X-Forwarded-Proto: https`. Otherwise the bridge hands out an access URL
  on another origin, and Econumo refuses it.

---
## Check your bridge

The example repository includes a checker that sends these requests to a
running bridge, in any language, and prints PASS or FAIL for each rule. It
needs only Go:

```sh
BRIDGE_TOKEN=<your token> go run github.com/econumo/bridge-example/check@latest http://localhost:8192
```

It reads real data through the bridge, so run it against your own bank feed.
It never prints the token, and it exits with status 1 when a rule fails. It
can't tell whether an id stays the same over weeks or whether the bank's
amounts are right. Those are yours to check.

---
## Share it with the community

Wrote a bridge for a real bank? Make sure the checker passes, then
[open an issue](https://github.com/econumo/econumo/issues/new?title=Community%20bridge%3A%20&body=Bank%20or%20service%3A%0ACountry%3A%0ARepository%3A%0A) in the Econumo repository with the bank or service,
the country, and a link to your repository. We add it to the
[Community bridges](https://github.com/econumo/econumo#community-bridges) list
in Econumo's README, where other self-hosters find bridges.
