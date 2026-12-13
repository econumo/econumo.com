URL: https://econumo.com/docs/self-hosting/notifications/

# Notifications: web push and Telegram

Econumo can tell people about things that need their attention without them
opening the app:

- **Low balance**: an account can't cover a payment due in the next three
  days: a recurring payment, or a transaction entered in advance.
- **Daily reminder**: on a day with no new transactions, a nudge to log what
  was spent. Each user turns it on and picks the hour.

Both appear in the app's [Inbox](/docs/user-guide/inbox/), a channel that is
on by default and that each user can turn off. On top of that you, the
operator, can turn on two delivery channels:

- **Web push**: notifications in the browser, and in Econumo installed as an
  app from the browser, on computers and on phones.
- **Telegram**: messages from a bot you create.

Both channels are optional and independent. Set up neither, one, or both. Each
user then chooses in their own settings which channels they use.

**Note**
Notifications arrive in the release after v1.8.1. They are not in v1.8.1 or
earlier.

## In this section

- [Web push](/docs/self-hosting/notifications/#web-push)
- [Telegram](/docs/self-hosting/notifications/#telegram)
- [How often accounts are checked](/docs/self-hosting/notifications/#how-often-accounts-are-checked)
- [What your users do](/docs/self-hosting/notifications/#what-your-users-do)
- [Who gets a low balance warning](/docs/self-hosting/notifications/#who-gets-a-low-balance-warning)

---
## Web push

### Requirements

- `ECONUMO_URL` set to an `https://` origin with no path, for example
  `https://money.example.com`. Browsers allow push only over HTTPS, and the
  server uses this origin to identify itself to the browsers' push services.
- A VAPID key for your instance. You make it once, in the next step.

### Set up

1. Generate the key:

   ```sh
   docker compose exec econumo /app/econumo notify:webpush-key
   ```

   With the [single binary](/docs/self-hosting/cli-commands/), run
   `econumo notify:webpush-key` the way the CLI page shows. The command prints
   two lines, `Private key:` and `Public key:`. You need only the private key.

2. Put the private key in your `.env`:

   ```dotenv
   ECONUMO_URL=https://money.example.com
   ECONUMO_NOTIFY_WEBPUSH_KEY=<the private key>
   ```

3. Apply the change with `docker compose up -d`.

Treat the key as a secret. If the key is malformed, or `ECONUMO_URL` is not an
https origin, the server stops at start-up with an error. The error never
repeats the key.

### Keep the key

Use one key per instance and keep it for good. Store it in your persistent
`.env` or secret store, and don't generate a new one on every deploy. A new
key makes every device turn push on again the next time it opens Econumo.

### How push behaves

- Push is per device. Each user turns it on in the browser or installed app
  they want notified, and can see and remove their other devices.
- Each device gets at most one push per notification. Telegram is a separate
  channel: a user who turns on both gets a push and a Telegram message.
- A push shows the whole message, even when the user has
  [App lock](/docs/user-guide/user-profile/#app-lock) on.
- Signing out removes that device. Devices that haven't been used for more
  than 90 days are removed too.
- On an iPhone or iPad, push works only after the user adds Econumo to the
  Home Screen.

---
## Telegram

### Create the bot

1. In Telegram, open [@BotFather](https://t.me/BotFather) and send `/newbot`.
2. Choose a display name and a username. BotFather replies with a token that
   looks like `123456789:AAE…`.
3. Put the token in your `.env`:

   ```dotenv
   ECONUMO_NOTIFY_TELEGRAM_TOKEN=123456789:AAE...
   ```

4. Apply the change with `docker compose up -d`.

Treat the token as a secret. A malformed token stops the server at start-up
with an error that never repeats it. Each user then links their own chat in
Settings (see [What your users do](/docs/self-hosting/notifications/#what-your-users-do)).

### Rules for the bot

- **No webhook.** Econumo reads the bot's messages by polling. If the bot has
  a webhook set, Telegram refuses the polling and users can't link their
  chats. Remove it once from a terminal. This asks for the token without
  echoing it, so it stays out of the shell history and the process list:

  ```sh
  read -rs TOKEN && printf 'url = "https://api.telegram.org/bot%s/deleteWebhook"\n' "$TOKEN" | curl -sK -; unset TOKEN
  ```

- **One bot per running instance.** Telegram hands a bot's incoming messages
  to only one reader. Two Econumo servers on the same bot (production and a
  test copy, say) fight over them, and a user's **Start** can reach the wrong
  server. Give every instance its own bot.
- **Private chats only.** A user links a one-to-one chat with the bot. Groups
  and channels are not supported.
- **Several processes share one poller.** If you run several Econumo
  processes on one database, only one of them polls Telegram and sends at a
  time.

If you replace the bot (a new token), users see **Reconnect needed** in their
settings and link their chat again.

**Note**
Development builds from before this release used
`ECONUMO_NOTIFY_URL=telegram://<token>@telegram`. That variable is gone: if it
is still set, the server stops at start-up. Move the token to
`ECONUMO_NOTIFY_TELEGRAM_TOKEN`.

---
## How often accounts are checked

The server looks for accounts that can't cover an upcoming payment once an
hour by default:

```dotenv
# A duration from 1m to 1h
ECONUMO_NOTIFY_CHECK_INTERVAL=1h
```

A new shortage is announced only after two checks at least four minutes
apart, so a balance that dips for a moment doesn't wake anyone up. With the
default interval, a warning appears one to two hours after the shortage
starts counting (the payment is due within three days), as long as it falls
within the user's notification hours. Otherwise it waits for those hours. A
shorter interval makes it quicker.

---
## What your users do

Each user opens **Settings → Personal settings → Notifications**. There they:

- turn **Push notifications** on for the device they are using, and see their
  other devices;
- choose **Connect Telegram**, then **Open Telegram** and press **Start** in the
  bot's chat. The bot sends a six-digit code, which they enter in Econumo;
- choose **What to notify about**: low balance warnings and the daily reminder
  with its hour;
- pick the hours notifications may arrive between, in their own time zone;
- send a test message to a channel to check that it works.

A channel you haven't configured on the server doesn't appear, or shows that
it is not available on this server.

Turning the **Inbox** channel off only hides notifications from the Inbox;
push and Telegram still get them. Each warning is sent once. Posting the
recurring payment doesn't send it again, and topping the account up clears
it.

---
## Who gets a low balance warning

Everyone who can add transactions to the account is told: its owner and each
person it is [shared](/docs/user-guide/shared-access/) with, unless their share
is read-only. Each person gets their own warning, on their own settings and
time zone. People who keep the account in a hidden folder are not told.
