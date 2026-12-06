# Confita

Confita is the shop, website and order book for home bakers. This plugin connects your AI
assistant to your Confita shop, so you can run it from a chat: log the orders you took in your
DMs, set up your shop from a photo of your baking, change your website and write to your
customers.

## What the skills do

| Skill | What you say | What happens |
| --- | --- | --- |
| `log-orders` | "Log these" and paste DMs, screenshots or a voice note | Each message becomes an order with its price. You see the total before anything is saved. |
| `photo-to-shop` | Send a photo of your bake, or paste your menu | A look and colors from the photo, your first products with the prices you give, and a preview of your site. |
| `build-site` | "Change the title on my homepage", "add my pickup hours" | The change goes into a draft, you get a preview link, and it goes live when you tap Confirm. |
| `write-newsletter` | "Tell my list the cardamom buns are back" | A newsletter in your shop's style, a test in your own Gmail, and the send when you tap Confirm. |
| `announce-menu` (Pro) | "My new holiday menu is ready, tell everyone" | The drop on your site with a post, a newsletter to your list and a caption you post yourself. |
| `holiday-preorders` (Pro) | "I want to take Christmas preorders" | Listings, the order window, pickup times and limits, a post, a newsletter and days off. |
| `weekly-seo` (Pro) | "Do my weekly SEO" | New listing text and page titles in the words people search for, shown to you before anything goes live. |

The three Pro skills read their steps from your shop, so they work on a shop with Pro. On Free,
your assistant tells you what the skill does and helps with what you asked.

Nothing reaches a customer and nothing goes public until you tap Confirm in Confita. Your
assistant gives you the link; it cannot confirm for you.

## Install

**Claude Code:**

```
claude plugin marketplace add Sebastian-Koning/confita-plugin
claude plugin install confita@confita
```

Or, inside a session, `/plugin marketplace add Sebastian-Koning/confita-plugin`, then
`/plugin install confita@confita`.

**ChatGPT:** open
[chatgpt.com/plugins/plugin_asdk_app_6af9f9619db48191b3efa53f69510c11](https://chatgpt.com/plugins/plugin_asdk_app_6af9f9619db48191b3efa53f69510c11)
and add Confita.

## How to connect

The plugin adds Confita's connector, `https://mcp.confita.app/mcp`. The first time a skill
uses it, your assistant asks you to sign in with your Confita account.
Without the plugin, you can add the same address as a custom connector in any assistant that
takes one.

You need a Confita shop: [confita.app](https://confita.app).

## What it sends

The skills are instructions for your assistant. They run nothing on your computer. Your
assistant sends what you ask it to save (orders, products, site text, photos you choose) to
Confita's connector over HTTPS, signed in as you. Confita never sees the rest of your chat.
Privacy: [confita.app/privacy](https://confita.app/privacy).

## Help

Write to support@confita.app, or read the guides at [confita.app/docs](https://confita.app/docs).
