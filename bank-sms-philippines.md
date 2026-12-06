# I-log ang bank SMS sa Simply Finance sa iPhone

Nakatanggap ng text pagkatapos magbayad? Puwedeng ipasa ng iPhone Shortcuts ang matching purchase alert sa Simply Finance para ma-record bilang expense. Free ang app, walang ads, at walang kailangang bank login.

[Download sa Philippine App Store](https://apps.apple.com/ph/app/simply-finance-budget-tracker/id6757169112?pt=128408632&ct=github_shortcuts_sms_ph&mt=8) · [Add the official shortcut for iOS 26 and earlier](https://www.icloud.com/shortcuts/befc8b3c25a1426da11161b12a4898c0) · [English setup guide](README.md)

## Puwede ba sa alerts ko?

Tingnan ang huling purchase alert sa **Messages**. Kailangan may halaga ng binili at may paulit-ulit na wording, gaya ng `Purchase:` sa sample. Kung sa bank app lang dumarating ang alert, [i-log ang gastos gamit ang Quick Add widget](quick-add-iphone.md).

## Halimbawa ng SMS na na-log

Sample alert lang ito. Makikita ang ₱1,250.50 na gastos sa Kanto Kitchen sa Demo Wallet. Mas lumang interface ang nasa GIF. Para sa Simply Finance 3.1, sundan ang steps sa ibaba.

![Sample na bank SMS at ₱1,250.50 na na-log sa Simply Finance](media/bank-sms-ph.gif)

## Gumawa ng rule gamit ang purchase alert

1. Sa Simply Finance, buksan ang **Settings → Manage Money → Auto Transactions → Messages**. I-paste ang isang purchase SMS sa **Paste a bank alert**. I-check muna kung tama ang amount sa preview, tapos piliin ang **Make Rule From Message**.
2. Tingnan kung nasa tamang puwesto ang `{amount}` at `{merchant}`. Panatilihin ang wording ng SMS mo. Sa halimbawa sa ibaba, kasama ang `PHP` sa mismong rule at ang numerong kasunod nito ang kinukuha ng `{amount}`.
3. Sa **Default Account**, piliin ang PHP account na nabawasan, tapos i-save ang rule. Gumamit ng hiwalay na rule kung magkaiba ang format ng mga SMS. Preview lang ang pag-paste ng sample.

| | Halimbawa |
| --- | --- |
| Gawa-gawang SMS | `[DemoBank] Purchase: PHP 1,250.50 at Kanto Kitchen` |
| Matching rule | `[DemoBank] Purchase: PHP {amount} at {merchant}` |
| Dapat lumabas sa Simply Finance | **₱1,250.50** na expense sa napiling account, para sa **Kanto Kitchen** |

Ang rule sa halimbawa ay para sa `Purchase:` na text. Gumamit ng wording na para talaga sa bayad. Iwasang gumamit ng salitang kasama rin sa refund, reversal, transfer, o OTP.

## Dalawang card, pareho ang format ng SMS

Halimbawa, parehong ganito ang purchase alert ng dalawang card: `[DemoBank] Purchase: PHP 95.00 at Kanto Kitchen. Card ending in 4321`.

1. I-edit ang rule at gamitin ang pattern na `[DemoBank] Purchase: PHP {amount} at {merchant}. Card ending in {account_suffix}`.
2. Sa **Default Account**, piliin ang account ng unang demo card at i-save ang rule. Buksan ang **Auto Transactions → Smart Routing → Accounts**. Ilagay ang `Card ending in 4321`, i-tap ang **Add**, at piliin ang account ng pangalawang card.
3. I-check ang halaga sa preview. Sa susunod na matching alert ng bawat card, tingnan kung sa tamang account na-save ang gastos. Kung tugma ang huling apat na digit sa dulo ng pangalan ng isang account, iyon ang uunahin ng app.

Kapag tumugma ang alert sa rule pero walang natukoy na card o keyword, gagamitin ang **Default Account**. Kung dalawang partikular na card lang ang gusto mong isama, gumamit ng hiwalay na rule para sa bawat isa at ilagay sa pattern ang mismong huling apat na digit. Gawa-gawa ang lahat ng numero sa halimbawa.

## I-set up ang Message automation sa Shortcuts

### iOS 27 pataas

1. Sa **Shortcuts**, tap **+**, tapos **Edit** kapag tinanong kung ano ang gagawin ng shortcut.
2. Hanapin ang **Message** sa ilalim ng **Automation**. Palitan ang **Sender** ng **Message** at sa **contains**, ilagay ang wording na para talaga sa purchase alerts. Sa Simply Finance, puwedeng kopyahin ang phrase sa **Message Contains — from your rules**.
3. Idagdag ang **Parse Transaction Text** mula sa Simply Finance. Sa **Text**, piliin ang **Shortcut Input**. [Tingnan ang screenshot ng setup](README.md#ios-27-and-later).

### iOS 26 pababa

1. Sa iPhone, buksan ang iCloud link sa itaas at idagdag ang **Add transaction**.
2. Sa **Shortcuts → Automation**, gumawa ng automation gamit ang **Message**. Kung available, piliin ang bank sender. Sa **Message Contains**, ilagay ang paulit-ulit na purchase wording mula sa SMS ng bangko mo.
3. Piliin ang **Run Immediately**, tapos piliin ang **Add transaction** na shortcut.

## I-check ang Message Log

Pagdating ng susunod na purchase SMS, buksan ang **Settings → Manage Money → Auto Transactions → Messages** at tingnan ang **Recent Messages**. Sa Simply Finance 3.0, **Message Log** ang tawag dito.

| Nakikita mo | Susunod na gagawin |
| --- | --- |
| Walang entry para sa SMS | I-check ang wording sa message filter sa Shortcuts. Kung nag-set ka rin ng sender, dapat tugma ang SMS sa pareho. |
| **Could not parse** | Ikumpara ang text sa rule. I-paste ulit ang alert sa **Paste a bank alert** at i-check ang amount sa preview. |
| **Opened form** | Kumpletuhin ang kulang na amount o account sa form, saka i-save nang isang beses. |
| **Saved** | Hanapin ang gastos sa **Recent activity** at i-check ang amount, category, at account. |
| **Transaction updated** | Na-update ang dati nang entry. I-check muna iyon bago i-log ulit ang gastos. |

Nagbabayad gamit ang Apple Pay? [I-set up ang pag-log mula sa Wallet](apple-pay-iphone-philippines.md).

May step bang dapat mas malinaw? [Send feedback](https://simplyfinance.app/feedback). Gumamit ng gawa-gawang text kung magse-share ng halimbawa.
