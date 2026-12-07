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

On Confita Pro, the connector also offers three playbooks: announcing a new menu, taking holiday
preorders, and a weekly SEO pass. Ask your assistant for one by name.

## What the connector's tools can do

The connector reads and changes your Confita shop, signed in as you. Some of its tools send,
publish, delete, move money or change how you get paid:

- **Send:** email the customer of an order (`message_customer`), tell a customer you declined or
  cancelled their order (`decide_order`), send a newsletter to your subscribers from your own
  Gmail (`send_newsletter`), and tell Confita's team where a tool fell short
  (`send_agent_feedback`). As a customer, it places an order with a shop or withdraws one
  (`place_order`, `cancel_order`).
- **Publish:** put your site or a blog post live, or go back to the last live version
  (`publish_site`); post a public reply to a review, or hide or show a review (`save_review`);
  put listings and drops on your shop for customers to order (`set_up_shop`, `save_listing`,
  `save_drop`).
- **Delete:** delete a listing, drop, page, post, coupon, pickup place or delivery zone
  (`delete_item`). Customers and orders are never deleted.
- **Pay:** charge a customer's card when you accept their order (`decide_order`) and refund all or
  part of a payment (`refund_payment`). A customer pays on the shop's checkout page on
  confita.app, never in the chat.
- **Change access:** start connecting card payments through Stripe or Square (you finish it
  yourself on a Confita page), disconnect them, or change the ways customers pay outside Confita
  (`change_payment_settings`).

These wait until you tap Confirm in Confita: emailing a customer, sending a newsletter, publishing
your site or a post, posting a review reply, deleting, charging a card, refunding, cancelling an
order, deciding a payment receipt, disconnecting card payments and changing a way to pay outside
Confita. Your assistant gives you the link; it cannot confirm for you. Everything else, such as
saving a listing or declining an order, happens straight away, as it does in the app.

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
