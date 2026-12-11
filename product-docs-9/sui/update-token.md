---
description: "Token-Infos auf Sui aktualisieren: Name, Symbol und Logo auf der Verwaltungsseite ändern."
---

# Token-Infos auf Sui aktualisieren

Die Sui-Verwaltungsseite von GTokenTool enthält die Funktion „Infos ändern“: „Token verwalten“ öffnen, Token suchen oder auswählen und auf den Tab „Infos ändern“ wechseln – dort änderst du Name, Symbol, Logo und Beschreibung, ohne auf eine andere Seite zu gehen. Ob das geht, hängt davon ab, ob der Token das Recht zur Änderung der Metadaten behalten hat.

## Videotutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Vorbereitung

1. Sui Wallet installieren (heute Slush): [Sui Wallet installieren und nutzen](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Etwas SUI in der Wallet für das Netzwerk-Gas.
3. Die aktuelle Wallet braucht das Recht zur Änderung der Metadaten dieses Tokens.

## Schritte

### 1. „Token verwalten“ öffnen und Wallet verbinden

Token verwalten: [https://sui.gtokentool.com/zh-CN/Token/management](https://sui.gtokentool.com/zh-CN/Token/management)

Prüfe oben rechts „Mainnet“ und klicke auf „Wallet verbinden“; am besten mit Sui Wallet (Slush).

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="Oben rechts Wallet verbinden"><figcaption><p>Oben rechts Mainnet prüfen und auf „Wallet verbinden“ klicken</p></figcaption></figure>

### 2. Token suchen oder auswählen

Gib unter „Token suchen“ die Token-Adresse ein und klicke auf „Suchen“, oder klicke unter „Meine Token“ direkt den Token an, den du ändern willst. Danach zeigt der Basisbereich Name, Erstelladresse, Gesamtangebot und die einzelnen Berechtigungen.

<figure><img src="../.gitbook/assets/sui-manage-mint-pick.png" alt="Token suchen oder auswählen"><figcaption><p>Token suchen oder aus „Meine Token“ auswählen</p></figcaption></figure>

### 3. Auf „Infos ändern“ wechseln

Klicke oben auf den Tab „Infos ändern“. Steht beim Token „Metadaten-Änderungsrecht“ auf nicht vorhanden, fehlt der Tab und eine Änderung ist nicht möglich.

### 4. Infos ändern und bestätigen

Passe unter „Infos ändern“ an, was du aktualisieren willst (Name, Symbol, Logo, Beschreibung usw.), prüfe alles und bestätige; signiere anschließend im Wallet-Fenster und bezahle das Gas.

### 5. Ergebnis ansehen

Nach der Transaktion zeigt die Seite den Hash; ein Klick darauf führt zu Suiscan mit dem Update-Ergebnis.

## Ergebnis und Hinweise

* Die Seite zeigt den Transaktions-Hash und Suiscan findet ihn – das Update war erfolgreich.
* Ob du ändern kannst, hängt vom Metadaten-Recht des Tokens ab; ist es abgegeben oder übertragen, erscheint „Infos ändern“ nicht.
* Metadaten wie Name und Symbol werden in Wallets und Block-Explorern übernommen; nach einer Änderung kann ein Cache-Refresh nötig sein.
* Netzwerk-Gas fällt an, maßgeblich sind die Hinweise auf der Seite.

## FAQ

### F: Wo finde ich „Infos ändern“?

**A:** „Token verwalten“ öffnen, Token auswählen und auf den Tab „Infos ändern“ klicken. Fehlt der Tab, hat die aktuelle Wallet kein Metadaten-Änderungsrecht.

### F: Welche Infos kann ich ändern?

**A:** In der Regel Name, Symbol, Logo und Beschreibung; maßgeblich sind die bearbeitbaren Felder im Formular „Infos ändern“.

### F: In der Wallet ändert sich nichts?

**A:** Wallets und Explorer cachen oft das alte Icon oder den alten Namen. Warte etwas oder importiere den Token neu, dann aktualisiert sich die Anzeige.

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
