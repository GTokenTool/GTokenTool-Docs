---
description: "Adressen auf Sui sperren und entsperren: Konten auf der Verwaltungsseite einfrieren."
---

# Adressen auf Sui sperren & entsperren

Die Sui-Verwaltungsseite von GTokenTool kann Konten einfrieren und wieder freigeben: „Token verwalten“ öffnen, Token suchen oder auswählen und auf den Tab „Konto einfrieren / Konto freigeben“ wechseln – damit setzt du Adressen auf die Blacklist oder nimmst sie wieder herunter, auch global. Du musst dafür keine andere Seite aufrufen.

Voraussetzung: Der Token wurde bei der Ausgabe mit Blacklist-Funktion erstellt und die verwaltende Wallet hält das passende Freeze-Recht. Die Plattformgebühr beträgt **1 SUI pro Vorgang**, Netzwerk-Gas kommt extra.

## Videotutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Vorbereitung

1. Sui Wallet installieren (heute Slush): [Sui Wallet installieren und nutzen](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Mindestens **2 SUI** in der Wallet: 1 SUI Gebühr plus Netzwerk-Gas.
3. Der Token muss bei der Ausgabe mit „Blacklist“ erstellt worden sein und die aktuelle Wallet braucht das Freeze-Recht.

## Schritte

### 1. „Token verwalten“ öffnen und Wallet verbinden

Token verwalten: [https://sui.gtokentool.com/zh-CN/Token/management](https://sui.gtokentool.com/zh-CN/Token/management)

Prüfe oben rechts „Mainnet“ und klicke auf „Wallet verbinden“; am besten mit Sui Wallet (Slush).

<figure><img src="../.gitbook/assets/en-sui2-connect-mainnet.png" alt="Oben rechts Wallet verbinden"><figcaption><p>Oben rechts Mainnet prüfen und auf „Wallet verbinden“ klicken</p></figcaption></figure>

### 2. Token suchen oder auswählen

Gib unter „Token suchen“ die Token-Adresse ein und klicke auf „Suchen“, oder klicke unter „Meine Token“ direkt den Token an.

<figure><img src="../.gitbook/assets/sui-manage-freeze-pick.png" alt="Token suchen oder auswählen"><figcaption><p>Token suchen oder aus „Meine Token“ auswählen</p></figcaption></figure>

### 3. Konto einfrieren (Adresse sperren)

Klicke auf den Tab „Konto einfrieren“ und trage unter „Adresse“ die zu sperrende Adresse ein:

* **Sperren**: die Adresse auf die Blacklist setzen
* **Global sperren**: alle Transfers dieses Tokens auf einmal unterbinden – für den Notfall
* **Globale Sperre aufheben**: Transfers wieder freigeben

<figure><img src="../.gitbook/assets/en-sui2-manage-freeze.png" alt="Token-Verwaltung"><figcaption><p>Token-Verwaltung: Aktionsbereich des jeweiligen Tabs</p></figcaption></figure>

Prüfe die Adresse und klicke auf die passende Schaltfläche; bestätige die Transaktion im Wallet-Fenster (Gebühr 1 SUI).

### 4. Konto freigeben (Sperre aufheben)

Klicke auf den Tab „Konto freigeben“, trage die freizugebende Adresse ein, klicke auf „Sperre aufheben“ und bestätige in der Wallet.

<figure><img src="../.gitbook/assets/en-sui2-manage-unfreeze.png" alt="Token-Verwaltung"><figcaption><p>Token-Verwaltung: Aktionsbereich des jeweiligen Tabs</p></figcaption></figure>

### 5. Ergebnis ansehen

Nach der Aktion zeigt die Seite den Transaktions-Hash; ein Klick darauf führt zu Suiscan mit dem Ergebnis.

## Ergebnis und Hinweise

* Bei Erfolg erscheint der Transaktions-Hash und Suiscan findet die Transaktion.
* Gesperrte Adressen können den Token weder senden noch empfangen; nach dem Entsperren geht es wieder normal.
* Das funktioniert nur bei Token, die mit Blacklist erstellt wurden und deren Wallet das Freeze-Recht hält.
* Die Gebühr beträgt **1 SUI pro Vorgang** (maßgeblich ist die Anzeige auf der Seite), Netzwerk-Gas extra; globale und normale Sperre werden getrennt berechnet.

## FAQ

### F: Wo finde ich die Sperrfunktion?

**A:** „Token verwalten“ öffnen, Token auswählen und auf den Tab „Konto einfrieren“ oder „Konto freigeben“ klicken – eine eigene Seite braucht es nicht.

### F: Warum kann ich nicht sperren?

**A:** Der Token muss bei der Ausgabe mit „Blacklist“ erstellt worden sein, und die aktuelle Wallet braucht das Freeze-Recht. Beides muss passen.

### F: Kann ich eine Sperre rückgängig machen?

**A:** Ja. Wechsle zu „Konto freigeben“, trage die Adresse ein und sende einmal – fertig.

## Verbinde dich mit GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram**: [offizielle Gruppe beitreten](https://t.me/gtokentool)
* **Twitter (X)**: [Neuigkeiten folgen](https://x.com/gtokentool)
* **Offizielle Doku**: [GitBook-Dokumentation](https://docs.gtokentool.com/)
* **Open Source**: [GitHub-Repository](https://github.com/GTokenTool/GTokenTool-Docs)
* **Videotutorials**: [YouTube-Kanal abonnieren](https://www.youtube.com/@GTokenTool)

> **Risikohinweis und Haftungsausschluss**
>
> GTokenTool behält sich das Recht vor, diese Ankündigung jederzeit und aus beliebigem Grund zu ändern, zu ersetzen oder zu widerrufen, ohne vorherige Ankündigung.
>
> Die Angaben dienen nur zur Information; GTokenTool empfiehlt keine virtuellen Assets, Produkte oder Aktionen dieser Plattform und übernimmt dafür keine Garantie. Virtuelle Assets schwanken stark; Investieren und Handeln birgt hohe Risiken. **Investiere vorsichtig.**
