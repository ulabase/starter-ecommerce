# Ulabase Starter — Ecommerce

[![CLA assistant](https://cla-assistant.io/readme/badge/ulabase/starter-ecommerce)](https://cla-assistant.io/ulabase/starter-ecommerce)

A real online shop: product catalogue, cart, card payments through Stripe, and orders you can
look up afterwards. People can buy without creating an account, and the ones who do get sign-up,
login, password reset and teams.

It is a React app plus a [Ulabase](https://ulabase.com) service. There is no
server of yours to write, deploy or pay for.

![The shop, with the demo catalogue](./starter-shop.png)

## Get it running

**You need:** [Node.js](https://nodejs.org) 22.18 or later (it runs the TypeScript setup file) and a free Ulabase service. For payments,
later, a free [Stripe](https://stripe.com) account.

### The short way

```bash
npx ulabase login --new-token
npx ulabase app new --name my-app --starter ecommerce
cd my-app
npm run dev
```

`app new` downloads this starter into the folder `my-app` and installs its packages. It asks which
of your services the app uses, sets that service up and writes its address into the app.

No account or no service yet? `npx ulabase signup` and `npx ulabase srv new` open the pages where
you create them.

The steps below do the same by hand.

### 1. Clone it

```bash
git clone https://github.com/ulabase/starter-ecommerce.git
cd starter-ecommerce
npm install
```

### 2. Create a service

Create a **free service** at [ulabase.com](https://ulabase.com). Its id is the six characters at the
start of its URL: you give it to the setup below.

### 3. Set the service up

This installs the payment feature, creates the collections, opens the shop to visitors without an
account, turns on sign-up, login and password reset, and puts a few demo products in the
catalogue.

```bash
npm install -g ulabase   # the ulabase command; the setup file's own copy came with npm install
ulabase login
ulabase setup --srv <srvId>
```

The last step writes the service URL into `.env.development` (`VITE_API_URL`), the file `npm run dev`
reads, so the app talks to it when you start it. The production build reads `.env.production`:
`ulabase setup --srv <prodSrvId> --env production` writes the URL of your production service there.
Commit both files when you publish your app.

`ulabase login` asks for a **personal access token**: in [ulabase.com](https://ulabase.com), open
your profile, then Tokens, and create one. It carries the `cli` role, so it configures services and
cannot buy one, and revoking it touches nothing else.

`<srvId>` is the six characters at the start of your service URL.

The shop now works: catalogue, cart, accounts. Checkout stays off until Stripe is set up, and the
cart says so.

**Payments, when you want them.** You need two things from Stripe, both in **test mode** (the
toggle at the top right of the Stripe dashboard says *Test mode*).

**The secret key.** [Developers → API keys](https://dashboard.stripe.com/test/apikeys), copy the
one starting `sk_test_`.

**The webhook signing secret.** Stripe has to know where to tell your service that a payment went
through, and your service has to know the message came from Stripe.

In [Developers → Webhooks](https://dashboard.stripe.com/test/webhooks), add an event destination:

1. **Events**: scope *Your account*, then select these six:
   ```
   checkout.session.completed
   checkout.session.async_payment_succeeded
   checkout.session.async_payment_failed
   checkout.session.expired
   charge.refunded
   charge.dispute.created
   ```
   The first marks an order paid. The rest cover slow payment methods, abandoned checkouts,
   refunds and disputes. Leave the API version as Stripe suggests it.
2. **Destination type**: *Webhook endpoint*.
3. **Destination**: your service plus `/stripe/webhook`:
   ```
   https://xxxxxx.ulabase.app/stripe/webhook
   ```

Save it, then reveal the **signing secret** on the destination. It starts `whsec_`.

> Your service is on the public internet, so Stripe reaches it directly. The Stripe CLI and
> `stripe listen` are for a webhook arriving at your laptop, and you do not need them here.

Then run the setup again with the two keys:

```bash
export STRIPE_SECRET_KEY=sk_test_...
export STRIPE_WEBHOOK_SECRET=whsec_...
ulabase setup --srv <srvId>
```

The service keeps the keys: later runs ask for nothing.

**Google sign-in, when you want it.** The app starts with email and password, so it runs
without any Google setup. To add the Google button:

1. In the Google Cloud console, create an OAuth client of type *Web application* with this
   redirect URI: `https://<srvId>.ulabase.app/auth/oauth/callback/google`.
2. In `src/environments/environment.ts`, set `oauthLogin: true` (`oauthProviders` already lists `google`).
3. Run the setup again with the client's credentials. They go to the service, never into the app:

```bash
GOOGLE_CLIENT_ID=… GOOGLE_CLIENT_SECRET=… ulabase setup --srv <srvId>
```

### 4. Start it

```bash
npm run dev
```

Open [localhost:5173](http://localhost:5173) and the shop is there, with four demo products.
Buy one with Stripe's test card `4242 4242 4242 4242`, any future expiry date, any CVC.

## Going live

Three things change, and nothing else:

1. **Real Stripe keys.** Swap the test keys for live ones and run `ulabase setup --srv <srvId>`
   again. Take payments only once you have tested the whole flow.
2. **Your own products.** Replace the demo ones in the `catalog` collection, from the Ulabase
   console. A product needs a name, a price and `purchasable: true` to be sold.
3. **Your own look.** Everything visual is in `src/styles.css` and is meant to be replaced.

## Making it yours

| To change | Look in |
|---|---|
| Colours, fonts, spacing | `src/styles.css` |
| The shop pages | `src/pages/shop/` |
| What is on the catalogue | the `catalog` collection, in the console |
| What the service must have | `ulabase.setup.ts` — run `ulabase setup` after editing |

### With a coding agent

Add the Ulabase documentation to your coding agent as an MCP server. The agent reads it while it
changes the app, so the code it writes uses the real Ulabase API. In Claude Code:

```bash
claude mcp add --transport http ulabase-docs https://d0c5a1.ulabase.app/mcp
```

Cursor reads it from `.cursor/mcp.json`, VS Code from `.vscode/mcp.json`. Any other agent takes the
address `https://d0c5a1.ulabase.app/mcp` as an MCP server over HTTP. It needs no account and no key.

## Something not working?

**The shop is empty.** The catalogue has no products with `purchasable: true`. Run
`ulabase setup --srv <srvId>` to add the demo ones.

**Everything fails, or you see a login page you did not ask for.** `apiUrl` is probably pointing
at `api.ulabase.com` instead of your own service — see step 2.

**Payment goes through but the order stays "pending".** The webhook is not arriving. In Stripe,
open your event destination and look at the recent deliveries: a `401` or `404` means the URL is
wrong — it must end in `/stripe/webhook` — and a `400` means the signing secret does not match the
one you gave `ulabase setup`. If `checkout.session.completed` is not in the selected events, nothing is
sent at all.

## More

[NOTES.md](./NOTES.md) has how the app is put together, the route map, what each part does, and
the things worth knowing before this becomes a real shop.

[SEO.md](./SEO.md) has how product pages get their own title, price and preview image — what a
single-page app cannot do on its own, and what this one does about it.

- [Ulabase documentation](https://ulabase.com/docs/)
- [The `ulabase` command line](https://ulabase.com/docs/cli)
- [Stripe on Ulabase](https://ulabase.com/docs/stripe)
