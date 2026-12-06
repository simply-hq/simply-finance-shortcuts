# 在 iPhone 上用银行短信自动记账

[English](README.md) · [繁體中文](README.zh-Hant.md)

银行发来消费短信时，可以让 iPhone 上的「快捷指令」把符合条件的短信交给 Simply Finance。应用按你设定的规则读取金额和商户，并把支出记到指定账户。应用免费，无需登录银行。目前可使用英文界面，下面保留了应用内的英文选项名。

[中国大陆 App Store](https://apps.apple.com/cn/app/simply-finance-budget-tracker/id6757169112?pt=128408632&ct=github_shortcuts_sms_cn&mt=8) · [添加官方 iCloud 快捷指令](https://www.icloud.com/shortcuts/befc8b3c25a1426da11161b12a4898c0)

没有收到消费短信时，也可以[从 iPhone 锁定屏幕手动记账](quick-add-iphone.zh-CN.md)。

## 在 Simply Finance 里建立规则

1. 打开 **Settings → Manage Money → Auto Transactions**。
2. 把一条消费短信粘贴到 **Paste a bank alert**，点 **Make Rule From Message**。
3. 检查识别出的格式，选中扣款账户，再点 **Save**。银行有多种短信格式时，可以分别建规则。

比如虚构短信 `Paid 45.67 to Corner Shop`，可以用规则 `Paid {amount} to {merchant}` 提取金额和商户。配置时请使用银行短信里实际出现的固定文字。

Simply Finance iPhone 版 3.0 可能会误读以逗号作为小数点的金额。如果银行短信采用这种格式，请手动记账。

## 在「快捷指令」里设置触发条件

1. 用 iPhone 打开上方的 iCloud 链接，添加 **Add transaction**。
2. 在「快捷指令」的「自动化」里，点 **+**，选择「信息」。
3. 在「信息包含」里填入消费短信中会重复出现的短语。如果可以选到银行的发件人，也把它设为触发条件。
4. 选择「立即运行」，再选 **Add transaction**。

收到下一条符合条件的短信后，在 Simply Finance 检查金额、分类和账户。如果没有记录，打开 **Auto Transactions → Message Log**。如果日志为空，先检查「快捷指令」的触发条件。如果有短信但没有生成记录，检查结果并对照已保存的规则。不同银行的短信格式可能不同。

如果设置步骤不够清楚，欢迎向我反馈卡在哪一步。需要举例时，请使用虚构短信。 [反馈建议](https://simplyfinance.app/feedback)
