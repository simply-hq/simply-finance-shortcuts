# Log UPI purchase alerts as expenses on iPhone

Use this setup when your bank sends you an SMS after a UPI purchase. Apple Shortcuts passes the matching message to Simply Finance, where your rule records the expense in the INR account you choose. The app is free and needs no bank login.

[Get Simply Finance in India](https://apps.apple.com/in/app/simply-finance-budget-tracker/id6757169112?pt=128408632&ct=github_shortcuts_sms_in&mt=8) · [Add the official iCloud shortcut](https://www.icloud.com/shortcuts/befc8b3c25a1426da11161b12a4898c0) · [General SMS setup guide](README.md)

## Set up a rule for one purchase message

1. Open **Settings → Manage Money → Auto Transactions → Messages** in Simply Finance 3.1. Paste a purchase alert and tap **Make Rule From Message**, or tap **Add Rule** to enter the template yourself.
2. Keep the bank’s repeated wording. Put `{amount}` where the digits change and `{merchant}` where the store name changes. Keep the currency symbol in the template before the amount.
3. Under **Default Account**, choose the INR account that was charged and save the rule.

For the fictional alert `Paid ₹240.00 to Corner Store via UPI`, use `Paid ₹{amount} to {merchant} via UPI`. The template reads **₹240.00** and **Corner Store**. Choose wording from your bank’s own purchase alerts when you set up your rule.

Check the amount in the preview. If it differs from the purchase amount, use Quick Add for that expense.

## Run it when the next matching message arrives

On iOS 27 or later, [create a Message trigger with the Simply Finance action](README.md#ios-27-and-later). Use a phrase specific to successful payments from your own alerts.

### iOS 26 and earlier

1. On iPhone, open the iCloud link above and add **Add transaction**.
2. In **Shortcuts → Automation**, tap **+**, choose **Message**, and enter a phrase from successful purchases in **Message Contains**. Select your bank as **Sender** if it is available. Use wording that does not also match credit alerts, reversals, or OTPs.
3. Choose **Run Immediately** and select **Add transaction**.

Check the first saved amount and account in Simply Finance. If it does not appear, look under **Auto Transactions → Messages → Recent Messages** in 3.1 (**Message Log** in 3.0). An empty log points to the automation trigger. A message in the log lets you check whether its wording matched the rule.

Bank SMS formats vary. A notification that appears only inside a payment app does not trigger the **Message** automation. For those purchases or cash, use Quick Add in Simply Finance.

If a step is unclear, tell me which one. Use fictional details in any example you share. [Send feedback](https://simplyfinance.app/feedback) · [Check the Message Log](README.md#check-the-message-log)
