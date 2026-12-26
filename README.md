# BaxPay for Claude

Ask Claude to add payments to your shop, your site or your app. It reads BaxPay's guides, writes the code, and tries it in the sandbox with test cards.

<p>
  <img src="baxpay/cover.webp" alt="Claude adds BaxPay to a shop, then tries a card that is declined and one that pays" width="100%">
</p>

- **It reads before it writes**: the current guide, instead of what it remembers.
- **It tries what it wrote**: a declined card, a card that pays, a refund, and what your shop does each time.
- **It finds faults**: the calls of your code that were refused, the orders that stay unpaid, the webhooks that don't arrive.
- **It never moves real money**: with a test key everything is simulated, and with a live key it can only look.
- **Your key stays out of the conversation**: Claude Code asks for it in a box of its own.

[Guides](https://docs.baxpay.com) · [Test cards](https://docs.baxpay.com/sandbox/#test-cards) · [Versions](CHANGELOG.md) · [Contact](https://baxpay.com/contact)

## Contents

[What you need](#what-you-need) · [Install](#install) · [Check it](#check-it) · [Ask for something](#ask-for-something) · [A real example](#a-real-example) · [What is in it](#what-is-in-it) · [How a test payment ends](#how-a-test-payment-ends) · [Look at real payments](#look-at-real-payments) · [Your key and your data](#your-key-and-your-data) · [Update or remove](#update-or-remove) · [If something goes wrong](#if-something-goes-wrong) · [In this repository](#in-this-repository) · [Get help](#get-help)

## What you need

- [Claude Code](https://code.claude.com/docs).
- [Node.js](https://nodejs.org) 22 or later. `node --version` tells you.
- To try payments: a [BaxPay Business](https://baxpay.com) account, and a test key from the [developer portal](https://docs.baxpay.com/developer-portal/). It starts with `bx_test_`. New accounts open on 15 January 2027.

Without a key, Claude can already search and read the guides.

You use another assistant, such as Codex, Cursor or VS Code? The same tools are on npm: [@baxpay/mcp](https://www.npmjs.com/package/@baxpay/mcp).

## Install

In Claude Code, add this repository, then install the plugin:

```text
/plugin marketplace add baxpay/baxpay_claude_connect
```

```text
/plugin install baxpay@baxpay
```

With Claude Code 2.1.275 or later, one line does both:

```text
/plugin install baxpay --marketplace baxpay/baxpay_claude_connect
```

If Claude Code asks who the plugin is for, choose **Install for you**. Then it opens this box:

```text
Configure BaxPay

❯ BaxPay test key
  Look at live payments
  Save configuration
```

Type your test key on the first line, leave the second one off, and save. When Claude Code says so, run `/reload-plugins`.

> [!IMPORTANT]
> Never paste a key in the conversation. BaxPay's tools don't ask for one.

To add the key later, or change it: open `/plugin`, choose BaxPay under **Installed**, then **Configure options**.

From a terminal, `claude plugin marketplace add baxpay/baxpay_claude_connect` and `claude plugin install baxpay@baxpay` do the same, without the box: add the key as above.

## Check it

Ask Claude: "Check the BaxPay connection". It says that BaxPay is connected in test mode, and what your key may do.

## Ask for something

Say what you want in your own words. Claude chooses the skill and the tools.

| You want to | Ask, for example |
| --- | --- |
| Take payments | "Add BaxPay checkout to this Express shop, then try a card that pays and one that is declined." |
| Ask for money without an order | "Create a test payment link for €50, and pay it." |
| Hear about payments | "Verify BaxPay webhooks in this Laravel project, and send me a test event." |
| Give money back | "Add refunds to the order page, then refund half of the last test order." |
| Understand an error | "My call to create a checkout is refused. Find out why." |
| Repair an order | "Order 10452 is paid at BaxPay but not in my shop. What happened?" |

You can also start a skill by its name: `/baxpay:add-payments` or `/baxpay:fix-payments`.

## A real example

We gave Claude Code a small Node.js shop that took no payments, and this request:

> Add BaxPay payments to this shop, so that an order can be paid by card and becomes paid when the money is there. The key and BaxPay's address are in .env (BAXPAY_API_KEY and BAXPAY_API). Then try it with a declined card and a card that pays.

Claude read the guides on checkouts, webhooks and the [Node.js library](https://docs.baxpay.com/sdks/node/), added that library, and wrote the code in the shop's `server.js` and `orders.js`. This is the part that decides if an order is paid, as Claude wrote it:

```js
// True once this checkout really pays this order. Marks it paid, once.
function settle(order, checkout) {
  const pays =
    checkout.id === order.checkoutId &&
    Checkouts.pays(checkout, {
      amountMinor: order.totalCents,
      currency: CURRENCY,
      orderReference: order.number,
    });
  if (pays && order.status !== 'paid') markPaid(order.number); // ship here
  return pays;
}
```

Then it started the shop, placed orders, and played the customer:

| What it tried | What the shop did |
| --- | --- |
| A card that is declined | The order stayed unpaid |
| A card that pays | The order became paid |
| BaxPay's event alone, without the customer coming back | The order became paid |
| An event with a false signature | Refused, with `400` |

At the end it said what it had not tried. BaxPay can't reach a shop that runs on your own computer, so Claude signed the event itself, with a secret made for the test.

Your result will differ with your project and your version of Claude. Read the changes before you publish them, as you would for a colleague.

## What is in it

### Two skills

A skill is a text that tells Claude how to do a job well. You can read them here.

- [`add-payments`](baxpay/skills/add-payments/SKILL.md), for a new integration. The total comes from your server, never from the browser. An order is paid when BaxPay says so, and is shipped once.
- [`fix-payments`](baxpay/skills/fix-payments/SKILL.md), for something that doesn't work. Claude compares what BaxPay recorded with what your code does.

### Twelve tools

These only read:

| Tool | What it does | Permission of the key |
| --- | --- | --- |
| `search_docs` | Finds the right part of the guides | None, works without a key |
| `read_guide` | Reads a guide, or one call of the API reference | None, works without a key |
| `check_connection` | Says which key is connected, and what it may do | None |
| `find_payments` | Finds checkouts and payment links, and their state | Checkouts, Payment links: read |
| `find_events` | Finds the events BaxPay sent, and whether they were delivered | Webhooks & events: read |
| `find_api_requests` | Finds the calls your code made, and why one was refused | Request logs: read |
| `check_webhooks` | Shows your webhook endpoints and their last deliveries | Webhooks & events: read |

These change something, with a test key only:

| Tool | What it does | Permission of the key |
| --- | --- | --- |
| `create_test_checkout` | Creates a checkout, the payment of one order | Checkouts: write |
| `create_test_payment_link` | Creates a payment link | Payment links: write |
| `pay_test_payment` | Pays it with a test card, or has the card declined | Checkouts, Payment links: read |
| `refund_test_payment` | Gives back a test payment, in full or in part | [Can refund payments](https://docs.baxpay.com/refunds/#let-a-key-refund) |
| `send_test_webhook` | Sends a signed test event to one of your endpoints | Webhooks & events: write |

A key with full access has all of these, except refunds, which you turn on yourself.

They can't create or change an API key, a webhook endpoint or its secret, a client, an invoice or a payout. You do that in the developer portal and in BaxPay.

## How a test payment ends

Say it in words, such as "pay it with a card that is declined". Claude can play these endings:

| Ending | What happens |
| --- | --- |
| `paid` | The card pays |
| `declined` | The bank declines the card |
| `insufficient_funds` | There is not enough money on the card |
| `bank_step_passed` | The bank asks for a confirmation (3D Secure), and the customer confirms |
| `bank_step_failed` | The bank asks for a confirmation, and it fails |

After a declined card, the checkout stays open and can be paid again.

## Look at real payments

With a live key, Claude can only look. It can't create, pay, refund or send anything.

1. In the developer portal, create a live key with limited permissions, each on **Read**. A live key that can change anything is refused.
2. In the plugin's settings, put it in place of the test key, and turn on **Look at live payments**.

Your customers' names, emails, phone numbers and addresses are left out of what Claude sees. So are the descriptions and notes of your payments.

Go back to a test key for your daily work.

## Your key and your data

- **Where the key is**: in Claude Code's credential store, on your computer. It goes to BaxPay and nowhere else, and is never in an answer.
- **Where the tools go**: to BaxPay's API with your key, and to docs.baxpay.com without it. They download no code and keep nothing on your disk.
- **What BaxPay keeps**: each call made with your key is in your [request log](https://docs.baxpay.com/conventions/#request-log) for 30 days: its address, its result, the time and your IP address. Never what was sent.
- **Where the answers go**: into your conversation, so to Anthropic, or to the company through which you use Claude.
- **Texts can lie**: a name or a description typed by a customer could try to give orders to Claude. The tools mark these texts as data. Let Claude ask you before it uses a tool that changes something.
- **You can stop it at any time**: revoke the key in the developer portal.

[BaxPay's privacy policy](https://baxpay.com/en/legal/privacy/)

## Update or remove

In a terminal, for the newest version:

```bash
claude plugin marketplace update baxpay
```

```bash
claude plugin update baxpay@baxpay
```

To remove it:

```bash
claude plugin uninstall baxpay@baxpay
```

Start Claude Code again afterwards.

## If something goes wrong

| What you see | What to do |
| --- | --- |
| BaxPay isn't in the list of `/mcp` | Check that `node --version` says 22 or later, then start Claude Code again |
| Only the guides work | The key is missing, or it's a live key. Ask Claude to check the BaxPay connection |
| `HTTP_401` | The key is wrong, expired or revoked. Put a new one in the plugin's settings |
| `API_KEY_PERMISSION` | The key may not do this: change its permissions in the developer portal |
| `API_KEY_IP_NOT_ALLOWED` | The key only works from some IP addresses: change the list, or use another test key |
| `AI_ASSISTANTS_UNAVAILABLE` | BaxPay for AI assistants is not open for your business. The guides still work |
| `LIVE_KEY_CAN_WRITE` | The live key can change things. Make one with every permission on **Read** |
| `TOO_MANY_CALLS`, `HTTP_429` | Too many calls in a minute. Wait a minute, then try once |
| Your code's calls aren't found | The plugin's key and your project's key must be of the same business, and both be test keys |

The tools make at most 60 calls a minute, 20 of them to create or change something. A test card can be used five times a minute.

## In this repository

| | |
| --- | --- |
| [`baxpay/skills/`](baxpay/skills) | The two skills |
| [`baxpay/server/`](baxpay/server) | The tools: the program of [@baxpay/mcp](https://www.npmjs.com/package/@baxpay/mcp), with its libraries in it. It is not minified, so you can read it |
| [`baxpay/.claude-plugin/plugin.json`](baxpay/.claude-plugin/plugin.json) | The version, and the two settings that Claude Code asks for |
| [`baxpay/.mcp.json`](baxpay/.mcp.json) | How Claude Code starts the tools |
| [`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json) | What lets Claude Code find the plugin here |

The files in `baxpay/server/` are built from BaxPay's own code. A change made here would be lost: tell us about the problem instead.

## Get help

- A question or a problem: [open an issue](https://github.com/baxpay/baxpay_claude_connect/issues), without any key in it, or [write to us](https://baxpay.com/contact).
- A security problem: write to [security@baxpay.com](mailto:security@baxpay.com), and please do not open a public issue.

[MIT licence](LICENSE). The licences of the libraries are in [`baxpay/server/LICENSES.txt`](baxpay/server/LICENSES.txt). Claude is a product of Anthropic. This plugin is made by BaxPay.
