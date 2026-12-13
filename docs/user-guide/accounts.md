URL: https://econumo.com/docs/user-guide/accounts/

# Accounts

This section covers the basics of 'Accounts' in Econumo.

Accounts represent your accounts in financial institutions — for example,
"Savings account" or "Cash". Each account has its own currency, and accounts
are grouped into folders (such as "Personal" and "Family") that structure the
sidebar and the mobile home screen.

## In this section

- [Account creation](/docs/user-guide/accounts/#account-creation)
    - [Account type](/docs/user-guide/accounts/#account-type)
- [Managing your accounts](/docs/user-guide/accounts/#managing-your-accounts)
    - [Organize accounts in folders](/docs/user-guide/accounts/#organize-accounts-in-folders)
    - [Editing an account](/docs/user-guide/accounts/#editing-an-account)
- [Shared access](/docs/user-guide/accounts/#shared-access)

---

## Account creation

Open **Settings → Accounts** and press the **+** button on the folder you want
the account in. Specify the account name, current balance, currency, type and
icon.
The balance field comes with the same built-in calculator (`+`, `−`, `×`, `÷`,
`=`) as the [transaction dialog](/docs/user-guide/transactions/#adding-expenses).

<ScreenshotSet>

</ScreenshotSet>

**Note**
The starting balance is recorded as a regular transaction dated the day you
created the account, so your history starts consistent from day one.

### Account type

The **Type** field is optional. It tells Econumo how far the balance may go
before a payment is a problem, so it can
[warn you about a low balance](/docs/user-guide/notifications/) ahead of time:

| Type | Extra field | You're warned when upcoming payments would leave the balance |
|---|---|---|
| **Not set** | — | below 0 |
| **Checking** | **Overdraft limit** (optional) | below 0, or below your overdraft when you set one |
| **Savings** | — | below 0 |
| **Credit card** | **Credit limit** (optional) | beyond your credit limit. Without a limit there are no warnings |

<ScreenshotSet>

</ScreenshotSet>

With a credit or overdraft limit set, the account shows how much of it is left
(for example *$1,200 left*) or how far you are over it.

---

## Managing your accounts

All your accounts are accessible via **Settings → Accounts**. This screen shows
every folder with its accounts, including the ones shared with you (marked with
the avatars of everyone who has access).

<ScreenshotSet>

</ScreenshotSet>

### Organize accounts in folders

Create folders with the **Create folder** button and drag accounts between them
using the dots handle next to their names. The folder structure is reflected in
the left sidebar on desktop and on the home screen on mobile.

Use the folder menu (the three dots on the folder row) to edit a folder's name,
move it up or down, or hide it. A hidden folder disappears from the main screen —
handy for accounts you rarely use — and can be shown again from the same menu.
Its accounts also stay out of the account pickers when you add or edit a
transaction or a recurring schedule; type three or more letters of an
account's name to find it anyway — it is marked **Hidden folder**. Its
[recurring schedules](/docs/user-guide/recurring-transactions/) still appear
in **Settings → Recurring transactions**, in a group marked **Hidden folder**.

<ScreenshotSet>

</ScreenshotSet>

### Editing an account

Open the account menu to edit or delete an account. On desktop and tablet,
click the three dots next to the account; on mobile, tap the account row to
open its details.

<ScreenshotSet>

</ScreenshotSet>

Editing lets you change the name, balance, currency, type and icon. You can also
open the same dialog from the account page itself via the **Configure** button.

<ScreenshotSet>

</ScreenshotSet>

**Note**
Correcting the balance in the edit dialog records a compensating transaction
for the difference, so your transaction history always adds up.

---

## Shared access

If you are [connected with your partner](/docs/user-guide/shared-access/), you
can share access to specific accounts. On desktop and tablet, choose **Access
control** in the account menu — or press the **Access control** button inside
the edit-account dialog — then select the person and the access level.

<ScreenshotSet>

</ScreenshotSet>

Econumo offers three levels of shared access:

1. **View only** — the invited user can see only the balance and the
   transaction list.
2. **Manage transactions** — the invited user can also add, update, or delete
   transactions.
3. **Full control** — the invited user can manage all aspects of the account,
   including adding categories, tags, and payees on your behalf.

Granting access doesn't add the account to your partner's account list right
away: Econumo sends them a **pending invite** instead of sharing it outright.
They accept it — choosing which folder to file the account under — or decline
it, from their [Inbox](/docs/user-guide/inbox/) — see
[Shared Access](/docs/user-guide/shared-access/#accept-or-decline-a-sharing-request).
Until they respond, the Access control dialog shows **invitation pending**
next to their name. Once accepted, the shared account shows the avatars of
everyone who can use it — both in the sidebar and in **Settings → Accounts**.
