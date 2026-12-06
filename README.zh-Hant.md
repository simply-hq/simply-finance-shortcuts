# 用 iPhone 將銀行消費簡訊自動記帳

[English](README.md) · [简体中文](README.zh-CN.md)

收到銀行的消費簡訊或短訊時，可以用 iPhone「捷徑」把符合條件的訊息交給 Simply Finance。App 會依你設定的規則讀取金額和店家，並記到你指定的帳戶。App 免費，無須登入銀行。3.1 已加入簡體中文介面。本指南採用繁體中文撰寫，步驟中的按鈕名稱以英文介面為準。

[台灣 App Store](https://apps.apple.com/tw/app/simply-finance-budget-tracker/id6757169112?pt=128408632&ct=github_shortcuts_sms_tw&mt=8) · [香港 App Store](https://apps.apple.com/hk/app/simply-finance-budget-tracker/id6757169112?pt=128408632&ct=github_shortcuts_sms_hk&mt=8) · [加入官方 iCloud 捷徑](https://www.icloud.com/shortcuts/befc8b3c25a1426da11161b12a4898c0)

沒有收到消費簡訊或短訊時，也能[從 iPhone 鎖定畫面手動記帳](quick-add-iphone.zh-Hant.md)。

## 在 Simply Finance 建立規則

1. 開啟 **Settings → Manage Money → Auto Transactions**。
2. 把一則消費簡訊貼到 **Paste a bank alert**，再點 **Make Rule From Message**。
3. 確認 App 辨識的格式，選擇扣款帳戶，再點 **Save**。如果銀行有多種訊息格式，可以各建一條規則。

例如虛構訊息 `Paid 45.67 to Corner Shop`，可用規則 `Paid {amount} to {merchant}` 讀取金額和店家。設定時，請以銀行實際發送的訊息為準。

儲存規則前請確認預覽金額。如果小數點、逗號或幣別造成辨識錯誤，可先手動記帳。

## 在「捷徑」設定自動化

iOS 27 及以上版本可直接在新捷徑中設定接收訊息的觸發條件。加入 Simply Finance 的 **Parse Transaction Text** 動作，並把 **Text** 設為 **Shortcut Input**。[查看英文步驟與截圖](README.md#ios-27-and-later)。

### iOS 26 及較早版本

1. 用 iPhone 開啟上方的 iCloud 連結，加入 **Add transaction**。
2. 開啟「捷徑」的「自動化」，點 **+** 後選擇「訊息」。
3. 在「訊息包含」填入每則消費簡訊都會出現的字詞。如果選得到銀行的傳送者，也把它設為觸發條件。
4. 選擇「立即執行」，再選 **Add transaction**。

收到下一則符合條件的訊息後，回到 Simply Finance 檢查金額、分類和帳戶。找不到交易時，打開 **Auto Transactions → Messages → Recent Messages**。如果記錄是空的，先檢查「捷徑」的觸發條件。如果找得到訊息，請查看處理結果並核對已儲存的規則。銀行的消費通知格式可能不同。

如果你試用後有建議，歡迎告訴我哪一步還能更好懂。提供範例時，請使用虛構簡訊。 [提供回饋](https://simplyfinance.app/feedback)
