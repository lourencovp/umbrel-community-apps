# Homelab Apps — Umbrel Community App Store

Private community app store for apps not in Umbrel's official catalog.
Currently packages:

- **homelab-tuwunel** — Tuwunel Matrix homeserver, private (non-federated)
  mode by default.

## One-time setup

1. In umbrelOS: **App Store → (⋮ menu, top right) → Community App Stores →
   Add a community app store**, and paste this repo's URL.

2. The store should now show "Tuwunel (Matrix Homeserver)" as installable.
   Click **Install**.

## After install — do this before registering any accounts

1. Open the app's **Settings** in Umbrel and set `TUWUNEL_SERVER_NAME` to
   your own Matrix subdomain (e.g. `matrix.yourdomain.com`). This becomes
   part of every account's permanent Matrix ID and **cannot be changed
   later without a full data reset** — get it right first.

2. Find the app's auto-generated password in Umbrel — this is the
   **registration token**.

3. From any Matrix client (Element X, Element Web, FluffyChat, Cinny)
   pointed at this app's assigned address/port, register your accounts
   using the registration token. The **first account ever registered
   becomes the server admin** — register the intended admin first.

4. Once every intended account exists, go back to the app's Settings and
   flip `TUWUNEL_ALLOW_REGISTRATION` to `false`, so no one else can create
   an account with the token.

5. `TUWUNEL_ALLOW_FEDERATION` stays `false` until you deliberately turn it
   on later — that needs a DNS record for your Matrix subdomain and port
   8448 reachable, or a `.well-known` delegation.

## Next: bridges

WhatsApp / Signal / Telegram bridges (mautrix-whatsapp, mautrix-signal,
mautrix-telegram) will be added as separate apps in this same store once
the homeserver is confirmed working. Each needs its own one-time
login/linking step from your phone.
