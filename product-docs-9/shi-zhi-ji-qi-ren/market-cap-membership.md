---
description: "Market-Cap-Mitgliedschaft: auf der BNB Chain abschließen; danach hat der Market-Cap-Bot auf allen Chains höhere Limits und niedrigere Gebühren."
---

# Market-Cap-Mitgliedschaft (nur BNB)

Der Status der Market-Cap-Mitgliedschaft steht on-chain auf der BNB Chain und hängt an der Wallet – Geräte- oder Browserwechsel ändern daran nichts. Danach hat der [Market-Cap-Bot](market-cap-robot.md) höhere Limits und eine niedrigere Servicegebühr pro Transaktion, und der gemeinsame Node kostet nicht mehr pro Transaktion.

Diese Seite kümmert sich nur um Abschluss und Abfrage, der Bot selbst steht auf der Seite „Market-Cap-Bot“. Die Mitgliedschaft gibt es nur auf der BNB Chain; die Gebühr zahlt die verbundene Wallet direkt an den Vertrag, ohne Backend dazwischen.

## Vorbereitung

1. Eine Browser-Wallet: MetaMask oder eine beliebige EVM-Wallet, gestellt auf die BNB Chain. Installation: [MetaMask installieren](../fu-zhu-xin-xi/metamask-installation.md).
2. Die Gebühr: Der Preis wird live aus dem Vertrag gelesen, aktuell 0,6 BNB für die Monatsmitgliedschaft (maßgeblich ist die Anzeige auf der Seite), gezahlt von der verbundenen Wallet.
3. Die Adresse, die die Mitgliedschaft bekommen soll: standardmäßig die aktuelle Wallet, du kannst aber auch eine andere Adresse eintragen und für jemanden abschließen.
4. Empfehleradresse (optional): Mit einer gültigen Empfehleradresse bekommen beide Seiten 20 % Zeitgutschrift; alternativ direkt einen Einladungslink nutzen.

## Schritte

### 1. Wallet verbinden und BNB Chain prüfen

Öffne [Market-Cap-Mitgliedschaft](https://www.gtokentool.com/bot?chainId=56) und verbinde die Wallet auf der BNB Chain. Die Seite zeigt „Ablaufdatum“ und „Transaktionsstatus“; als Adresse ist standardmäßig die aktuelle Wallet eingetragen.

<figure><img src="../.gitbook/assets/en-vip-form-2026-12.png" alt=""><figcaption><p>Nach dem Verbinden die Adresse eintragen, die die Mitgliedschaft bekommt</p></figcaption></figure>

### 2. Typ wählen

Unter „Typ“ die Monatsmitgliedschaft wählen; rechts liest „Preis“ die Gebühr live aus dem Vertrag.

<figure><img src="../.gitbook/assets/en-vip-type-2026-12.png" alt=""><figcaption><p>Typ wählen, der Preis kommt live aus dem Vertrag</p></figcaption></figure>

### 3. Optional: Empfehler oder Einladungslink

Mit einer gültigen Empfehleradresse bekommen du und der Empfehler je 20 % Zeitgutschrift. Der „Mein Einladungslink“ unten auf der Seite entsteht automatisch nach dem Verbinden – verschick ihn, und bei der Gegenseite wird deine Adresse automatisch als Empfehler eingetragen.

<figure><img src="../.gitbook/assets/en-vip-invite-2026-12.png" alt=""><figcaption><p>Nach dem Verbinden entsteht der eigene Einladungslink</p></figcaption></figure>

### 4. Preis prüfen und abschließen

Wallet-Adresse und Preis prüfen, dann „Mitgliedschaft abschließen“ klicken und in der Wallet signieren und zahlen. Danach zeigt „Ablaufdatum abfragen“ das Ablaufdatum; unten auf der Seite stehen die geworbenen Adressen mit ihren Ablaufdaten.

## Ergebnis und Hinweise

* Der Mitgliedsstatus liegt on-chain auf der BNB Chain – Geräte- und Browserwechsel spielen keine Rolle.
* Abgeschlossen wird nur auf der BNB Chain; danach nutzen die Market-Cap-Bots auch auf anderen EVM-Chains den gemeinsamen Node ohne Gebühr pro Transaktion.
* Die Gebühr zahlt die verbundene Wallet; trägst du eine fremde Adresse ein, schließt du für diese Person ab.
* Die Empfehlungsprämie sind je 20 % Zeitgutschrift für beide Seiten; die Empfehleradresse muss gültig sein.
* Diese Seite ist nur für Abschluss und Abfrage da; laufen lassen tust du den Bot unter [Market-Cap-Bot](market-cap-robot.md).

## FAQ

### F: Läuft der Bot auch ohne Mitgliedschaft?

**A:** Ja, aber mit niedrigeren Limits und höherer Servicegebühr pro Transaktion. Die Mitgliedschaft kauft vor allem Limits und niedrigere Stückkosten.

### F: Wo ist der Mitgliedsstatus gespeichert?

**A:** On-chain auf der BNB Chain; auch der Bot liest die Mitgliedschaft nur dort.

### F: Muss ich nach einem Browserwechsel neu abschließen?

**A:** Nein. Die Mitgliedschaft liegt on-chain und wird mit derselben Wallet gelesen – der Browser ist egal.

### F: Kann ich für jemand anderen abschließen?

**A:** Ja. Adresse der anderen Person eintragen, die Gebühr zahlt weiterhin die verbundene Wallet.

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
