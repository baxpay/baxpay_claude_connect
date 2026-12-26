# BaxPay for Claude

Add [BaxPay](https://baxpay.com) payments to a shop, a site or an app with Claude. It reads the right guide, writes the code, then tries it in BaxPay's sandbox with test cards. It never moves real money.

## Start

1. Install [Node.js](https://nodejs.org) 22 or later.
2. Make a test key in the [developer portal](https://developers.baxpay.com). It starts with `bx_test_`.
3. Put it in the plugin's settings when Claude Code asks for it. To change it later, open `/plugin` and choose BaxPay.

Without a key, Claude can still read the guides. Never paste a key in the conversation.

## Ask for something

- “Add BaxPay checkout to this Express shop, then try a card that pays and one that is declined.”
- “Verify BaxPay webhooks in this Laravel project.”
- “My call to create a checkout is refused. Find out why.”
- “Order 10452 is paid at BaxPay but not in my shop. What happened?”

## What is in it

- **Two skills.** `add-payments` for a new integration, `fix-payments` when something doesn't work.
- **BaxPay's tools**, a program that runs on your computer. It reads the guides; creates, pays and refunds payments in the sandbox; looks at events, webhooks and the calls your code made; sends a test event.

The tools work in Claude Code, and in Cowork on your computer. Cowork doesn't ask for a key, so there they only read the guides. In a chat, Claude has the skills and reads the guides on the web.

## Real payments: look only

With a live key, the tools only look. They can't create, pay, refund or send anything. Give the key read permissions only, and turn on **Look at live payments** in the plugin's settings. A live key that can change something is refused.

## Your data

- The program talks to two places: BaxPay's API, with your key, and docs.baxpay.com, without it. It downloads no code and keeps nothing on your disk.
- Claude Code keeps the key in its credential store. The tools never show it.
- What the tools answer goes to Claude. Customers' names, emails, phone numbers and addresses are left out, and so are the descriptions of live payments.
- A text typed by a customer could try to give orders to Claude. The tools mark these texts as data. Let Claude ask you before it uses a tool that changes something.

[BaxPay's privacy policy](https://baxpay.com/en/legal/privacy/)

## Help

- Only the guides work: the key is missing, or it's a live key. Ask Claude to check the BaxPay connection.
- BaxPay isn't in the list of `/mcp`: check that `node --version` says 22 or later, then restart Claude Code.
- `API_KEY_PERMISSION`: change the permissions of the key in the developer portal.

Questions: developers@baxpay.com. A security problem: security@baxpay.com. Guides: [docs.baxpay.com](https://docs.baxpay.com).

MIT licence. The licences of the libraries in `server/` are in `server/LICENSES.txt`.
