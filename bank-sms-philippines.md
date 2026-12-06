# I-log ang bank SMS sa Simply Finance sa iPhone

Nakatanggap ng text pagkatapos magbayad? Puwedeng ipasa ng iPhone Shortcuts ang matching purchase alert sa Simply Finance para ma-record bilang expense. Free ang app, walang ads, at walang kailangang bank login.

[Download sa Philippine App Store](https://apps.apple.com/ph/app/simply-finance-budget-tracker/id6757169112?pt=128408632&ct=github_shortcuts_sms_ph&mt=8) · [Add the official shortcut](https://www.icloud.com/shortcuts/befc8b3c25a1426da11161b12a4898c0) · [English setup guide](README.md)

## Puwede ba sa alerts ko?

Tingnan ang huling purchase alert sa **Messages**. Kailangan may halaga ng binili at may paulit-ulit na wording, gaya ng `Purchase:` sa sample. Kung sa bank app lang dumarating ang alert, [i-log ang gastos gamit ang Quick Add widget](quick-add-iphone.md).

## Halimbawa ng SMS na na-log

Sample alert lang ito. Makikita ang ₱1,250.50 na gastos sa Kanto Kitchen sa Demo Wallet, pati ang rule na tumutugma sa text.

![Sample na bank SMS at ₱1,250.50 na na-log sa Simply Finance](media/bank-sms-ph.gif)

## Gumawa ng rule gamit ang purchase alert

1. Sa Simply Finance, buksan ang **Settings → Manage Money → Auto Transactions**. I-paste ang isang purchase SMS sa **Paste a bank alert**. I-check muna kung tama ang amount sa preview, tapos piliin ang **Make Rule From Message**.
2. Tingnan kung nasa tamang puwesto ang `{amount}` at `{merchant}`. Panatilihin ang wording ng SMS mo. Sa halimbawa sa ibaba, kasama ang `PHP` sa mismong rule at ang numerong kasunod nito ang kinukuha ng `{amount}`.
3. Piliin ang **PHP account** na nabawasan at i-save ang rule. Gumamit ng hiwalay na rule kung magkaiba ang format ng mga SMS. Ang pag-paste ng sample ay preview lang, kaya wala pang expense na mase-save.

| | Halimbawa |
| --- | --- |
| Gawa-gawang SMS | `[DemoBank] Purchase: PHP 1,250.50 at Kanto Kitchen` |
| Matching rule | `[DemoBank] Purchase: PHP {amount} at {merchant}` |
| Dapat lumabas sa Simply Finance | **₱1,250.50** na expense sa napiling account, para sa **Kanto Kitchen** |

Ang rule sa halimbawa ay para sa `Purchase:` na text. Gumamit ng wording na para talaga sa bayad. Iwasang gumamit ng salitang kasama rin sa refund, reversal, transfer, o OTP.

## Dalawang card, pareho ang format ng SMS

Halimbawa, parehong ganito ang purchase alert ng dalawang card: `[DemoBank] Purchase: PHP 95.00 at Kanto Kitchen. Card ending in 4321`.

1. I-edit ang rule at gamitin ang pattern na `[DemoBank] Purchase: PHP {amount} at {merchant}. Card ending in {account_suffix}`.
2. Sa **Default Account**, piliin ang account ng unang demo card. Sa **Account overrides**, ilagay ang `Card ending in 4321` bilang **Keyword**, i-tap ang **Choose**, at piliin ang account ng pangalawang card. I-save ang rule.
3. Subukan ang isang sample mula sa bawat card at i-check ang **account** pati ang **amount** sa preview. Kung tumutugma ang nahuling digits sa dulo ng pangalan ng isang account, iyon ang uunahin ng app bago nito tingnan ang keyword.

Kapag tumugma ang alert sa rule pero walang natukoy na card o keyword, gagamitin ang **Default Account**. Kung dalawang partikular na card lang ang gusto mong isama, gumamit ng hiwalay na rule para sa bawat isa at ilagay sa pattern ang mismong huling apat na digit. Gawa-gawa ang lahat ng numero sa halimbawa.

## I-set up ang Message automation sa Shortcuts

1. Sa iPhone, buksan ang iCloud link sa itaas at idagdag ang **Add transaction**.
2. Sa **Shortcuts → Automation**, gumawa ng automation gamit ang **Message**. Kung available, piliin ang bank sender. Sa **Message Contains**, ilagay ang paulit-ulit na purchase wording mula sa SMS ng bangko mo.
3. Piliin ang **Run Immediately**, tapos piliin ang **Add transaction** na shortcut.

## I-check ang Message Log

Pagdating ng susunod na purchase SMS, buksan ang **Settings → Manage Money → Auto Transactions → Message Log**.

| Nakikita mo | Susunod na gagawin |
| --- | --- |
| Walang entry para sa SMS | I-check ang **Sender** at **Message Contains** sa Shortcuts. Kung pareho ang naka-set, dapat tugma ang SMS sa dalawa. |
| **Could not parse** | Ikumpara ang text sa rule. I-paste ulit ang alert sa **Paste a bank alert** at i-check ang amount sa preview. |
| **Opened form** | Kumpletuhin ang kulang na amount o account sa form, saka i-save nang isang beses. |
| **Saved** | Hanapin ang gastos sa **Recent activity** at i-check ang amount, category, at account. |
| **Transaction updated** | Na-update ang dati nang entry. I-check muna iyon bago i-log ulit ang gastos. |

Nagbabayad gamit ang Apple Pay? [I-set up ang pag-log mula sa Wallet](apple-pay-iphone-philippines.md).

May step bang dapat mas malinaw? [Send feedback](https://simplyfinance.app/feedback). Gumamit ng gawa-gawang text kung magse-share ng halimbawa.
