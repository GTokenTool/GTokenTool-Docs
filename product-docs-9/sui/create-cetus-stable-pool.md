---
description: "Cetus-Liquiditätspool auf Sui anlegen: Token-Paar, Startpreis und Pool-Menge."
---

# Cetus-Stable-Pool auf Sui anlegen

Mit dem Liquiditäts-Tool von GTokenTool legst du bei Cetus einen Pool für deinen Token an: Wallet verbinden, Basis- und Quote-Token wählen, Startpreis und Pool-Menge eintragen, bestätigen und in der Wallet signieren – der Pool steht und die Liquidität ist drin.

Die Plattformgebühr beträgt **1 SUI pro Vorgang**; die offizielle Cetus-Gebühr für das Anlegen und das Netzwerk-Gas kommen extra.

## Videotutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Vorbereitung

1. Sui Wallet installieren (heute Slush): [Sui Wallet installieren und nutzen](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. **Beide Token** (Basis- und Quote-Token) und genug SUI in der Wallet.
3. Prüfe, dass beide Guthaben reichen – sonst scheitert das Hinzufügen.

## Schritte

### 1. Liquiditätsseite öffnen und Wallet verbinden

Liquidität anlegen: [https://sui.gtokentool.com/zh-CN/LiquidityManagement/createPool](https://sui.gtokentool.com/zh-CN/LiquidityManagement/createPool)

Prüfe oben rechts „Mainnet“ und klicke auf „Wallet verbinden“; am besten mit Sui Wallet (Slush).

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="Oben rechts Wallet verbinden"><figcaption><p>Oben rechts Mainnet prüfen und auf „Wallet verbinden“ klicken</p></figcaption></figure>

### 2. Basis- und Quote-Token wählen

* **Basis-Token**: deinen ausgegebenen Token bzw. den Token für den Pool wählen (nach dem Verbinden aus den Wallet-Token);
* **Quote-Token**: im Dropdown SUI, USDC oder USDT wählen.

<figure><img src="../.gitbook/assets/en-sui3-cetus-stable-pair.png" alt="Token-Paar wählen"><figcaption><p>Token-Paar: Basis-Token und Quote-Token</p></figcaption></figure>

### 3. Startpreis festlegen

„Startpreis“ bedeutet: 1 Basis-Token entspricht wie vielen Quote-Token. `0.001` heißt zum Beispiel, 1 Basis-Token kostet 0,001 Quote-Token.

<figure><img src="../.gitbook/assets/en-sui3-cetus-stable-price.png" alt="Startpreis festlegen"><figcaption><p>Startpreis: Quote-Menge pro Basis-Token</p></figcaption></figure>

### 4. Pool-Menge eintragen

Trage die Menge des Quote-Tokens ein; die Menge des Basis-Tokens wird aus dem Startpreis berechnet. Die Schnellwahl 20 % / 50 % / 80 % / 100 % hilft dabei.

<figure><img src="../.gitbook/assets/en-sui3-cetus-stable-amounts.png" alt="Pool-Menge eintragen"><figcaption><p>Pool-Menge: Quote-Menge eintragen, Basis-Token wird berechnet</p></figcaption></figure>

### 5. Auf „Erstellen“ klicken und signieren

Prüfe Token-Paar, Startpreis und Mengen sowie die angezeigten „Gebühr 1 SUI“, klicke auf die Erstellen-Schaltfläche und bestätige Transaktion und Pool-Gebühr in der Wallet.

<figure><img src="../.gitbook/assets/en-sui3-cetus-stable-create.png" alt="Erstellen und Gebühr"><figcaption><p>Gebühr 1 SUI prüfen, Button klicken und in der Wallet signieren</p></figcaption></figure>

## Ergebnis und Hinweise

* Die Seite zeigt den Transaktions-Hash und Suiscan / Cetus finden den Pool – der Pool ist angelegt.
* Der Startpreis bestimmt den Eröffnungskurs des Pools, prüfe ihn vor dem Absenden; danach bestimmen Trades den Kurs.
* Beide Token brauchen genug Guthaben – fehlt eines, scheitert der Vorgang.
* Die Plattformgebühr beträgt **1 SUI pro Vorgang**; Cetus-Gebühr und Netzwerk-Gas kommen extra, maßgeblich sind die Hinweise auf der Seite.

## FAQ

### F: Welcher Pool-Typ wird angelegt?

**A:** Das Tool legt bei Cetus einen Liquiditätspool an; die Seite zeigt die aktuellen Kosten und unterstützten Token-Paare.

### F: Wie trage ich den Startpreis ein?

**A:** Als Anzahl Quote-Token pro 1 Basis-Token. Kostet 1 Basis-Token 0,01 USDT, trägst du 0.01 ein.

### F: Was tun, wenn das Anlegen scheitert?

**A:** Meist fehlt Guthaben bei einem der Token, der Startpreis ist ungewöhnlich oder das Netzwerk ist überlastet. Guthaben auffüllen, Parameter prüfen und erneut versuchen.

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
