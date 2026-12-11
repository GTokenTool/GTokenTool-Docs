---
description: "Liquidität auf Sui sperren: LP-Token an die Blackhole-Adresse senden und dauerhaft sperren."
---

# Liquidität auf Sui sperren

Beim Sperren von Liquidität schickst du die LP-Token des Pools an die Blackhole-Adresse, sodass niemand sie später zurückholen kann – damit zeigst du der Community, dass die Liquidität nicht abgezogen wird. Diese Anleitung zeigt den Weg über die Wallet; prüfe vorher Netzwerk und Guthaben für das Gas.

## Videotutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Vorbereitung

1. Sui Wallet installieren (heute Slush) und sichern: [Sui Wallet installieren und nutzen](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Die zu sperrenden LP-Token in der Wallet (die neuen Token, die du beim Hinzufügen von Liquidität erhalten hast).
3. Genug SUI in der Wallet für das Gas.
4. Die Blackhole-Adresse: `0x0000000000000000000000000000000000000000000000000000000000000000`

## Schritte

### 1. Wallet öffnen und Senden wählen

Öffne die Wallet, klicke auf `send` und suche die LP-Token, die du beim Hinzufügen von Liquidität erhalten hast.

<figure><img src="../.gitbook/assets/image (342).png" alt=""><figcaption></figcaption></figure>

### 2. Zu sendende LP-Token wählen

Wähle die LP-Token zum Sperren und klicke auf `Next Step`.

<figure><img src="../.gitbook/assets/image (343).png" alt=""><figcaption></figcaption></figure>

### 3. Blackhole-Adresse eintragen

Trage als Empfänger die Blackhole-Adresse ein (siehe Vorbereitung) und klicke auf `Next Step`.

<figure><img src="../.gitbook/assets/image (344).png" alt=""><figcaption></figcaption></figure>

### 4. Menge wählen und bestätigen

Wähle die Menge (das entspricht dem gesperrten Liquiditätsanteil), klicke auf `confirm` und bestätige die Transaktion in der Wallet.

<figure><img src="../.gitbook/assets/image (346).png" alt=""><figcaption></figcaption></figure>

{% hint style="warning" %}
**Achtung: Dieser Vorgang lässt sich nicht rückgängig machen.** LP-Token auf der Blackhole-Adresse sind für immer verloren.
{% endhint %}

## Ergebnis und Hinweise

* Nach der Bestätigung liegen die LP-Token auf der Blackhole-Adresse; die Liquidität ist dauerhaft gesperrt.
* Das Sperren ist **unumkehrbar** – prüfe Token und Menge vor der Signatur.
* Die Blackhole-Adresse besteht nur aus Nullen und gehört zu keinem privaten Schlüssel; prüfe die Adresse sorgfältig.
* Die Sperre betrifft nur den Besitz der LP-Token, nicht die Handelsfunktion des Pools.

## FAQ

### F: Kann ich die Sperre später aufheben?

**A:** Nein. Zur Blackhole-Adresse gibt es keinen privaten Schlüssel; was dorthin geht, ist für immer weg.

### F: Wie steuere ich den gesperrten Anteil?

**A:** Über die gesendete Menge: Alle LP-Token zu senden bedeutet 100 % Sperre, ein Teil entspricht dem entsprechenden Anteil.

### F: Kann der Pool nach der Sperre noch gehandelt werden?

**A:** Ja. Die Sperre verhindert nur die Einlösung der LP-Token, nicht den normalen Tausch im Pool.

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
