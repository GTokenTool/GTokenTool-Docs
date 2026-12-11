---
description: "Token auf Sui prägen: bereits ausgegebene Token auf der Verwaltungsseite nachprägen."
---

# Token auf Sui nachprägen

Die Sui-Verwaltungsseite von GTokenTool hat eine integrierte Prägefunktion: „Token verwalten“ öffnen, Token suchen oder auswählen und direkt auf den Tab „Token prägen“ wechseln – schon kannst du nachprägen, ohne auf eine andere Seite zu gehen. Du kannst in einem Durchgang an mehrere Adressen prägen; praktisch für Belohnungen und zum Auffüllen von Liquidität.

Die Plattformgebühr beträgt **1 SUI pro Vorgang** (maßgeblich ist die Anzeige auf der Seite), Netzwerk-Gas kommt extra.

## Videotutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Vorbereitung

1. Sui Wallet installieren (heute Slush): [Sui Wallet installieren und nutzen](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Mindestens **2 SUI** in der Wallet: 1 SUI Gebühr plus Netzwerk-Gas.
3. Die aktuelle Wallet braucht die Prägeberechtigung (TreasuryCap) für diesen Token.

## Schritte

### 1. „Token verwalten“ öffnen und Wallet verbinden

Token verwalten: [https://sui.gtokentool.com/zh-CN/Token/management](https://sui.gtokentool.com/zh-CN/Token/management)

Prüfe oben rechts „Mainnet“ und klicke auf „Wallet verbinden“; am besten mit Sui Wallet (Slush).

<figure><img src="../.gitbook/assets/en-sui2-connect-mainnet.png" alt="Oben rechts Wallet verbinden"><figcaption><p>Oben rechts Mainnet prüfen und auf „Wallet verbinden“ klicken</p></figcaption></figure>

### 2. Token suchen oder auswählen

Gib unter „Token suchen“ die Token-Adresse ein und klicke auf „Suchen“; alternativ klickst du unter „Meine Token“ direkt den gewünschten Token an.

<figure><img src="../.gitbook/assets/sui-manage-mint-pick.png" alt="Token suchen oder auswählen"><figcaption><p>Token suchen oder aus „Meine Token“ auswählen</p></figcaption></figure>

### 3. Auf „Token prägen“ wechseln und Adressen mit Mengen eintragen

Klicke nach der Auswahl oben auf den Tab „Token prägen“. Trage im Editor zeilenweise „Adresse,Menge“ ein oder importiere über „Datei hochladen“; Mengen kannst du mit „Menge automatisch ergänzen“ einheitlich auffüllen.

<figure><img src="../.gitbook/assets/en-sui2-manage-mint.png" alt="Token-Verwaltung"><figcaption><p>Token-Verwaltung: Aktionsbereich des jeweiligen Tabs</p></figcaption></figure>

### 4. Auf „Prägen“ klicken und in der Wallet bestätigen

Prüfe Adressen und Mengen (achten auf die Dezimalstellen des Tokens), klicke auf die Präge-Schaltfläche und bestätige Transaktion und Gebühr im Wallet-Fenster.

### 5. Ergebnis ansehen

Nach der Transaktion zeigt die Seite den Hash; ein Klick darauf führt zu Suiscan mit Transaktion und Prägeergebnis.

## Ergebnis und Hinweise

* Die Seite zeigt den Transaktions-Hash und Suiscan findet die Transaktion – das Nachprägen war erfolgreich.
* Nur Wallets mit Prägeberechtigung (TreasuryCap) können prägen; ist das Recht abgegeben oder übertragen, geht es nicht.
* Die Präge-Menge wird über die Dezimalstellen des Tokens umgerechnet – prüfe die Dezimalstellen vor der Eingabe, damit du nicht zu viel oder zu wenig prägst.
* Die Gebühr steht auf der Seite (aktuell 1 SUI pro Vorgang), Netzwerk-Gas kommt extra.

## FAQ

### F: Wo finde ich die Prägefunktion?

**A:** „Token verwalten“ öffnen, Token suchen oder auswählen und oben auf den Tab „Token prägen“ klicken – eine eigene Seite braucht es nicht.

### F: Kann ich in einem Durchgang an mehrere Adressen prägen?

**A:** Ja. Trage zeilenweise „Adresse,Menge“ ein, eine Adresse pro Zeile, und signiere einmal.

### F: Warum ist die Präge-Schaltfläche nicht aktiv?

**A:** Meist ist kein Token ausgewählt, keine Wallet verbunden oder die aktuelle Wallet hat keine Prägeberechtigung für diesen Token.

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
