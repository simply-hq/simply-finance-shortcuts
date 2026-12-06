# Bank-SMS auf dem iPhone automatisch als Ausgabe erfassen

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-Hant.md)

Wenn deine Bank eine SMS zu einem Einkauf schickt, kann eine iPhone-Automation die passende Nachricht an Simply Finance weitergeben. Eine Regel liest Betrag und Händler aus und bucht die Ausgabe auf das gewählte Konto. Die App ist auf Deutsch verfügbar und kostenlos. Ein Bank-Login ist dafür nicht nötig.

[App Store Deutschland](https://apps.apple.com/de/app/simply-finance-budget-tracker/id6757169112?pt=128408632&ct=github_shortcuts_sms_de&mt=8) · [Österreich](https://apps.apple.com/at/app/simply-finance-budget-tracker/id6757169112?pt=128408632&ct=github_shortcuts_sms_at&mt=8) · [Schweiz](https://apps.apple.com/ch/app/simply-finance-budget-tracker/id6757169112?pt=128408632&ct=github_shortcuts_sms_ch&mt=8) · [Offiziellen iCloud-Kurzbefehl laden](https://www.icloud.com/shortcuts/befc8b3c25a1426da11161b12a4898c0)

## Die Regel in Simply Finance anlegen

1. Öffne **Einstellungen → Geld verwalten → Automatische Transaktionen**.
2. Füge unter **Fügen Sie eine Bankbenachrichtigung ein** eine Kauf-SMS ein und tippe auf **Machen Sie eine Regel aus einer Nachricht**.
3. Prüfe das erkannte Muster, wähle das belastete Konto und tippe auf **Speichern**. Für weitere SMS-Formate kannst du eigene Regeln anlegen.

Bei der fiktiven SMS `Paid 45.67 to Corner Shop` liest das Muster `Paid {amount} to {merchant}` den Betrag und den Händlernamen aus. Verwende beim Einrichten den Wortlaut deiner Bank.

Simply Finance 3.0 für das iPhone kann Beträge mit Dezimalkomma falsch erfassen. Das [Widget für die manuelle Eingabe](quick-add-iphone.de.md) hilft bei solchen Ausgaben und bei Benachrichtigungen, die nur in deiner Bank-App erscheinen.

## Die Automation in „Kurzbefehle“ einrichten

Ab iOS 27 erstellst du den Auslöser direkt in einem neuen Kurzbefehl. Füge die Simply-Finance-Aktion **Transaktionstext analysieren** hinzu und übergib ihr die Kurzbefehlseingabe. [Schritte und Bildschirmfoto auf Englisch](README.md#ios-27-and-later).

### iOS 26 und älter

1. Öffne den iCloud-Link oben auf dem iPhone und füge **Add transaction** hinzu.
2. Öffne in **Kurzbefehle** den Bereich **Automation**, tippe auf **+** und wähle **Nachricht**.
3. Gib unter **Nachricht enthält** einen kurzen Text ein, der in den Kauf-SMS deiner Bank wiederkehrt. Wähle den Absender, falls er verfügbar ist.
4. Wähle **Sofort ausführen** und dann **Add transaction**.

Prüfe nach der nächsten passenden SMS den Betrag, die Kategorie und das Konto. Fehlt die Ausgabe, sieh unter **Automatische Transaktionen → Nachrichten → Letzte Nachrichten** nach. Ist das Protokoll leer, prüfe zuerst den Auslöser in „Kurzbefehle“. Ist die Nachricht im Protokoll, vergleiche sie mit der gespeicherten Regel.

Welche Stelle könnte ich verständlicher machen? Schreib mir gern, wo du hängen geblieben bist. Wenn du ein Beispiel nennst, verwende bitte eine fiktive SMS. [Feedback geben](https://simplyfinance.app/feedback)
