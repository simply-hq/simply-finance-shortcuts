# Log Apple Pay purchases in Simply Finance on iPhone

Nag-Apple Pay ka? After a one-time setup in Shortcuts, eligible payments can show up as expenses in Simply Finance. Here’s a ₱181.56 foodpanda payment and the matching entry in the Food category.

![Apple Pay showing a ₱181.56 foodpanda payment and Simply Finance showing the matching ₱181.56 expense](media/apple-pay-ph.png)

You’ll need Simply Finance 3.1 or later on iPhone and a supported card already added to Wallet. Check [Apple’s list of participating Philippine card issuers](https://support.apple.com/en-us/102897) for your card type.

[Download Simply Finance free on the Philippine App Store](https://apps.apple.com/ph/app/simply-finance-budget-tracker/id6757169112?pt=128408632&ct=github_applepay_setup_ph&mt=8).

## Set up the automation

### iOS 27 and later

1. In **Shortcuts**, tap **+**, then **Edit** when asked what your shortcut should do.
2. Search for **Notification** under **Automation**. Choose **Wallet** and leave **Add Filter** empty.
3. Remove **Run Shortcut** if it appears. Search for **Simply Finance** and add **Log Apple Pay Payment**.
4. Under **Shortcut Input**, set **Amount** to **Body**, **Merchant** to **Subtitle**, and **Card** to **Title**.

This setup uses Wallet notifications and can capture eligible payments in stores, in apps, or online.

### iOS 26 and earlier

1. In **Shortcuts → Automation**, tap **+**. Choose **Wallet** (**Transaction** before iOS 26), select the cards you want to track, and choose **Run Immediately**.
2. Add Simply Finance’s **Log Apple Pay Payment** action. Set **Amount**, **Merchant**, and **Card** from **Shortcut Input**.

This setup covers tap-to-pay. [Apple explains how the Transaction trigger works](https://support.apple.com/en-ie/guide/shortcuts/apd65c67538a/ios).

## Choose where it gets logged

In Simply Finance, go to **Settings → Manage Money → Auto Transactions → Apple Pay**. Set a **Default Account**, or use **Smart Routing** to map the Wallet card name to a specific account. If Simply Finance can’t match the card and there’s no default account, it opens a prefilled form for you to choose one.

When you next pay with Apple Pay, check **Recent Payments** on the **Apple Pay** tab for the entry and confirm the amount and account. If your bank also sends an alert for the same payment, check for duplicate entries before relying on both automations.

[See the full Apple Pay setup guide](https://simplyfinance.app/learn-apple-wallet) · [Set up supported bank texts](bank-sms-philippines.md) · [Log cash or GCash spending with Quick Add](quick-add-iphone.md)
