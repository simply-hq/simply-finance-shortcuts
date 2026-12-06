# Simply Finance for iPhone

Simply Finance is free, private, and ad-free. These guides show how to log spending, track bills, and record supported bank alerts.

[Get Simply Finance for iPhone](https://apps.apple.com/us/app/simply-finance-budget-tracker/id6757169112?pt=128408632&ct=github_shortcuts_sms&mt=8) · [Get Simply Finance in the Philippine App Store](https://apps.apple.com/ph/app/simply-finance-budget-tracker/id6757169112?pt=128408632&ct=github_shortcuts_readme_ph&mt=8)

## Start here

- [Log a ₱100 lunch from your Lock Screen](quick-add-iphone.md).
- [Log a peso expense with Back Tap, the Action button, or a Lock Screen control](log-expense-action-button-iphone.md).
- [Start with your current cash and GCash balances](getting-started-philippines.md).
- [Track a recurring bill](recurring-bill-iphone.md) or [record a credit card payment](credit-card-payment-philippines.md).
- [Turn supported bank texts into expenses](#turn-bank-texts-into-expenses-on-iphone).
- [Log Apple Pay purchases from an eligible Philippine Wallet card](apple-pay-iphone-philippines.md).

[Deutsch](README.de.md) · [Español de México](README.es-MX.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-Hant.md) · [한국어](README.ko.md) · [日本語](README.ja.md)

## Regional setup guides

- **Philippines** — [Watch a fictional ₱1,250.50 purchase get logged and follow the Taglish setup](bank-sms-philippines.md#halimbawa-ng-sms-na-na-log) · [See how Monthly pulse works after bills](monthly-pulse-iphone.md) · [Track a ₱1,299 monthly internet bill](recurring-bill-iphone.md) · [Track a GCash cash-in and purchase](gcash-cash-in-iphone.md) · [Start with your current cash and GCash balances](getting-started-philippines.md) · [Record a credit card payment](credit-card-payment-philippines.md)
- **Brasil** — [Registre um Pix entre suas contas ou um Pix para uma compra](pix-transferencia-iphone.pt-BR.md).
- **India** — [Set up a matching UPI purchase SMS](bank-sms-india.md).
- **Malaysia** — [Rekod bayaran DuitNow QR dan pindahan antara akaun sendiri](duitnow-iphone.ms-MY.md).

## Turn bank texts into expenses on iPhone

When your bank sends a purchase alert, an iPhone Shortcuts automation can pass the message to Simply Finance. A rule reads the amount and merchant and puts the expense in the account you choose. Simply Finance is free and works without a bank login.

[Add the official shortcut for iOS 26 and earlier](https://www.icloud.com/shortcuts/befc8b3c25a1426da11161b12a4898c0)

For cash purchases or spending without a matching alert, [log an expense from your iPhone Lock Screen](quick-add-iphone.md) · [Panduan widget dalam Bahasa Indonesia](quick-add-iphone.id.md) · [Hướng dẫn tiện ích bằng tiếng Việt](quick-add-iphone.vi.md) · [Guide du widget en français](quick-add-iphone.fr.md) · [Guia do widget em português do Brasil](quick-add-iphone.pt-BR.md) · [Guía del widget en español](quick-add-iphone.es.md) · [Anleitung auf Deutsch](quick-add-iphone.de.md) · [한국어 위젯 안내](quick-add-iphone.ko.md) · [日本語のウィジェットガイド](quick-add-iphone.ja.md).

## Make a rule in Simply Finance

1. In Simply Finance 3.1, open **Settings → Manage Money → Auto Transactions → Messages** on your iPhone.
2. Paste a purchase alert in **Paste a bank alert**. Check the detected amount in the preview, then tap **Make Rule From Message**. Pasting the sample just previews the details.
3. Check the detected pattern, choose the charged account under **Default Account**, and tap **Save**. Use one rule for each message format your bank sends.

If two cards use the same alert format, open **Auto Transactions → Smart Routing → Accounts**. Enter a phrase such as `Card ending in 4321`, tap **Add**, and choose the account for that card. A matching account suffix takes priority. The rule’s **Default Account** handles any alert that matches the rule and has no account match. [See the fictional two-card example](bank-sms-philippines.md#dalawang-card-pareho-ang-format-ng-sms).

| Example | What you enter or see |
|---|---|
| Fictional purchase text | `Paid 45.67 to Corner Shop` |
| Rule template | `Paid {amount} to {merchant}` |
| Expense saved | 45.67 at Corner Shop, in the account you chose |

Use the wording from your own purchase alert and confirm the amount in the preview. If it differs from the purchase amount, use Quick Add for that expense.

## Create the Message automation

### iOS 27 and later

1. In **Shortcuts**, tap **+**, then tap **Edit** when asked what you want the shortcut to do.
2. Find **Message** under **Automation**. Change the **Sender** condition to **Message**, then set **contains** to wording specific to your bank’s purchase alerts. In Simply Finance 3.1, tap a phrase under **Message Contains — from your rules** to copy it.
3. Add Simply Finance’s **Parse Transaction Text** action and set **Text** to **Shortcut Input**.

<img src="media/message-automation-ios27.jpg" width="520" alt="The iOS 27 Shortcuts editor shows a Message contains trigger above Parse Transaction Text with Text set to Shortcut Input.">

### iOS 26 and earlier

1. On your iPhone, open the iCloud link above and add **Add transaction**.
2. In Apple Shortcuts, open **Automation**, tap **+**, and choose **Message**.
3. Under **Message Contains**, enter words that repeat in your bank’s purchase alerts. Choose the bank as **Sender** if it can be selected.
4. Choose **Run Immediately**, then select **Add transaction**.

Use a purchase alert you receive in **Messages**. For an alert that only appears inside a bank app, [use Quick Add](quick-add-iphone.md). Supported alert formats vary by bank.

## Check the Message Log

After the next purchase alert, open **Settings → Manage Money → Auto Transactions → Messages** and look under **Recent Messages**. Simply Finance 3.0 calls this section **Message Log**.

| What you see | What to check |
| --- | --- |
| No entry for that message | Check the wording in your Shortcuts message filter. If your automation also has a sender filter, the alert needs to match both. |
| **Could not parse** | Compare the purchase wording and amount with the rule. Try the alert in **Paste a bank alert** to preview the amount before saving the rule. |
| **Opened form** | Check whether the amount or account is missing, fill it in, and save it once. |
| **Saved** | Find the expense in **Recent activity** and check its amount, category, and account. |
| **Transaction updated** | Simply Finance updated an existing entry. Check that entry before adding it again by hand. |

I’m Jerico, the developer of Simply Finance. If a setup step is unclear, I’d like to hear where you got stuck. Use a fictional alert in any example you share. [Send feedback](https://simplyfinance.app/feedback) · [Simply Finance website](https://simplyfinance.app/)
