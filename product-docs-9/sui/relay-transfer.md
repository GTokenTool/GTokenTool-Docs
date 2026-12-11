---
description: "Ketten-Transfer auf Sui: mehrere neue Wallets als Zwischenstationen verschleiern den Geldfluss on-chain."
---

# Ketten-Transfer auf Sui

Der Modus „Ketten-Transfer“ im Sui-Verteil-Tool schickt SUI über **mehrere neue Zwischen-Wallets** stufenweise vom Quell-Wallet zur endgültigen Empfängeradresse, damit Ziel- und Quelladresse nicht direkt miteinander verbunden sind. Zwischenstationen sind nur für SUI möglich; die Zahl der Sprünge liegt zwischen 1 und 500.

Die Gebühr richtet sich nach Zwischenadressen und Sprüngen (Beispiel auf der Seite: rund 10 SUI pro 100 Zwischenadressen), dazu kommt pro Sprung Netzwerk-Gas. Der ankommende Betrag ist niedriger als der eingegebene – maßgeblich ist die Schätzung auf der Seite.

## Videotutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Vorbereitung

1. Sui Wallet installieren (heute Slush): [Sui Wallet installieren und nutzen](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Quell-Wallet (verbunden) oder deren privater Schlüssel.
3. Genug SUI: Betrag + Gebühr + Gas pro Sprung.
4. Die endgültige Empfängeradresse.

## Schritte

### 1. Seite für den Ketten-Transfer öffnen

Ketten-Transfer: [https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/relay](https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/relay)

Prüfe oben rechts „Mainnet“; du kannst auch rechts unter „Dieses Modul“ hierher wechseln. Die Seite führt in drei Schritten: „Erzeugen → Prüfen → Durchleiten“.

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="Oben rechts Wallet verbinden"><figcaption><p>Oben rechts Mainnet prüfen und auf „Wallet verbinden“ klicken</p></figcaption></figure>

### 2. Quelle und Token wählen

* **Quelle**: „Wallet“ (verbundene Wallet) oder „Privater Schlüssel“ wählen;
* **Token**: Zwischenstationen sind nur für SUI möglich.

### 3. Betrag und Sprünge festlegen

* **Betrag**: Menge, die ins erste Zwischen-Wallet geht;
* **Sprünge**: 10 / 50 / 100 / 200 / 500 oder frei (1–500). Mehr Sprünge bedeuten mehr Zeit und mehr Gas.

### 4. Endgültige Empfängeradresse eintragen und Schätzung ansehen

Gib die endgültige Empfängeradresse ein (dort landet das restliche SUI); die Seite zeigt die Schätzung:

<figure><img src="../.gitbook/assets/en-sui3-relay-settings.png" alt="Einstellungen und Schätzung"><figcaption><p>Einstellungen: Quelle, Betrag, Sprünge, Empfängeradresse und Schätzung</p></figcaption></figure>

* **Gebühr**: nach Zwischenadressen und Sprüngen;
* **Gas-Abzug**: nach tatsächlichem Gas on-chain;
* **Maximal ankommender Betrag**: der Betrag nach Abzug des tatsächlichen Gases pro Sprung.

### 5. Zwischenadressen erzeugen und stufenweise durchleiten

Klicke auf „Zwischenadressen erzeugen“ – der Browser erzeugt lokal die mehrstufigen Zwischen-Wallets. Exportiere und sichere vor dem Start die privaten Schlüssel der Zwischen-Wallets; danach signierst du die Sprünge Schritt für Schritt wie auf der Seite angegeben.

## Ergebnis und Hinweise

* Jeder Sprung zieht tatsächliches Gas ab, deshalb ist der ankommende Betrag kleiner als der eingegebene; mehr Sprünge bedeuten mehr Gas.
* Die Zwischen-Wallets entstehen lokal – exportiere und sichere die Schlüssel unbedingt vor dem Start, sonst sind sie verloren.
* Die Gebühr richtet sich nach Zwischenadressen und Sprüngen (Beispiel: rund 10 SUI pro 100 Zwischenadressen); maßgeblich ist die Schätzung auf der Seite.
* Nur SUI wird unterstützt; reicht das Guthaben des Quell-Wallets nicht, kann der Transfer mittendrin scheitern.

## FAQ

### F: Wie wird der Ketten-Transfer abgerechnet?

**A:** Nach Zwischenadressen und Sprüngen (rund 10 SUI pro 100 Zwischenadressen), dazu pro Sprung Netzwerk-Gas; der ankommende Betrag ist niedriger als der eingegebene.

### F: Muss ich die Schlüssel der Zwischen-Wallets sichern?

**A:** Ja. Die Zwischen-Wallets entstehen lokal im Browser – exportiere und sichere die Schlüssel vor dem Start.

### F: Kann ich die Zahl der Sprünge ändern?

**A:** Ja, 1–500 Sprünge sind möglich; mehr Sprünge kosten mehr Zeit und Gas.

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
