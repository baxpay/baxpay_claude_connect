# BaxPay for Claude

Ask Claude to add [BaxPay](https://baxpay.com) payments to your shop, your site or your app. It reads the guides, writes the code, then tries it in the sandbox with test cards.

![Claude adds BaxPay to a shop, then tries a card that is declined and one that pays](https://raw.githubusercontent.com/baxpay/baxpay_claude_connect/main/cover.webp)

- **It reads before it writes**: the current guide, instead of what it remembers.
- **It tries what it wrote**: a declined card, a card that pays, a refund, and what your shop does each time.
- **It finds faults**: the calls of your code that were refused, the orders that stay unpaid, the webhooks that don't arrive.
- **It never moves real money**: with a test key everything is simulated, and with a live key it can only look.

## Start

1. Install [Node.js](https://nodejs.org) 22 or later.
2. Make a test key in the [developer portal](https://developers.baxpay.com), with a BaxPay Business account. It starts with `bx_test_`. New accounts open on 15 January 2027.
3. Install this plugin. In Claude Code, `/plugin install baxpay --marketplace baxpay/baxpay_claude_connect` does it too.
4. Put the key in the plugin's settings when Claude Code asks for it. To change it later, open `/plugin`, choose BaxPay, then **Configure options**.
5. Ask Claude: "Check the BaxPay connection".

Without a key, Claude can already search and read the guides. Never paste a key in the conversation.

## Ask for something

- "Add BaxPay checkout to this Express shop, then try a card that pays and one that is declined."
- "Verify BaxPay webhooks in this Laravel project, and send me a test event."
- "Add refunds to the order page, then refund half of the last test order."
- "My call to create a checkout is refused. Find out why."
- "Order 10452 is paid at BaxPay but not in my shop. What happened?"

## A real example

We gave Claude Code a small Node.js shop that took no payments, and asked it to add BaxPay. It read the guides, wrote the code, started the shop, and played the customer:

| What it tried | What the shop did |
| --- | --- |
| A card that is declined | The order stayed unpaid |
| A card that pays | The order became paid |
| BaxPay's event alone, without the customer coming back | The order became paid |
| An event with a false signature | Refused, with `400` |

Your result will differ with your project. Read the changes before you publish them, as you would for a colleague.

## What is in it

**Two skills**, texts that tell Claude how to do a job well:

- `add-payments`, for a new integration.
- `fix-payments`, for something that doesn't work.

**Twelve tools**, in a program that runs on your computer. Seven only read:

- `search_docs` and `read_guide`: the guides and the API reference. They work without a key.
- `check_connection`: which key is connected, and what it may do.
- `find_payments`: checkouts and payment links, and their state.
- `find_events`: the events BaxPay sent, and whether they were delivered.
- `find_api_requests`: the calls your code made, and why one was refused.
- `check_webhooks`: your webhook endpoints and their last deliveries.

Five change something, with a test key only:

- `create_test_checkout` and `create_test_payment_link`: a payment to try.
- `pay_test_payment`: pays it with a test card, or has the card declined.
- `refund_test_payment`: gives back a test payment, in full or in part.
- `send_test_webhook`: has BaxPay send a signed test event to one of your own endpoints.

The tools work in Claude Code, and in Cowork on your computer. Cowork doesn't ask for a key, so there they only read the guides. In a chat, Claude has the skills and reads the guides on the web.

## Real payments: look only

With a live key, the tools only look. They can't create, pay, refund or send anything. Give the key read permissions only, and turn on **Look at live payments** in the plugin's settings. A live key that can change something is refused.

## Your data

- **Where the program goes**: to BaxPay's API with your key (sandbox-api.baxpay.com with a test key, api.baxpay.com with a live one), and to docs.baxpay.com without it. Nowhere else. It downloads no code and keeps nothing on your disk.
- **What BaxPay keeps**: each call made with your key is in your [request log](https://docs.baxpay.com/conventions/#request-log) for 30 days: its address, its result, the time and your IP address. Never what was sent.
- **Where the key is**: in Claude Code's credential store. The tools never show it.
- **What Claude sees**: what the tools answer. Customers' names, emails, phone numbers and addresses are left out, and so are the descriptions of live payments.
- **Texts can lie**: a text typed by a customer could try to give orders to Claude. The tools mark these texts as data. Let Claude ask you before it uses a tool that changes something.

[BaxPay's privacy policy](https://baxpay.com/en/legal/privacy/) · [Terms](https://baxpay.com/en/legal/terms/)

## Help

- Only the guides work: the key is missing, or it's a live key. Ask Claude to check the BaxPay connection.
- BaxPay isn't in the list of `/mcp`: check that `node --version` says 22 or later, then restart Claude Code.
- `HTTP_401`: the key is wrong, expired or revoked. Put a new one in the plugin's settings.
- `API_KEY_PERMISSION`: change the permissions of the key in the developer portal.
- `TOO_MANY_CALLS` or `HTTP_429`: wait a minute, then try once.

Questions: developers@baxpay.com. A security problem: security@baxpay.com. Guides: [docs.baxpay.com](https://docs.baxpay.com).

MIT licence. The licences of the libraries in `server/` are in `server/LICENSES.txt`. Claude is a product of Anthropic. This plugin is made by BaxPay.
