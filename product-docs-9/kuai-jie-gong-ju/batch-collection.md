---
description: BNB oder BEP20-Token aus vielen Wallets gebündelt auf eine Hauptadresse ziehen – Asset-Verwaltung ohne Einzelklicks.
---

# Guthaben im Batch einsammeln

Das **Batch-Sweep-Tool** von **GTokenTool** sammelt Guthaben aus vielen Wallets in einem Rutsch ein: **gezielt ein Asset einsammeln, private Schlüssel vieler Adressen importieren, vollautomatisch ausführen** – verstreute Bestände landen sofort an einer Stelle. Das vereinfacht die Verwaltung, spart Zeit und ist auch ohne Vorkenntnisse bedienbar. Für **Web3-Investoren, Airdrop-Profis und Asset-Management-Teams**, die ihre Wallet-Matrix aufräumen und Gelder effizient zurückholen wollen.

## Video-Tutorial

{% embed url="https://youtu.be/56z-yi6AK6I" %}

## Vorbereitung

* Die privaten Schlüssel der Quell-Wallets, einen pro Zeile.
* Empfängeradresse und das einzusammelnde Asset.
* In jeder Quell-Wallet etwas native Währung für das Gas lassen.

## Schritte

### 1. Einstellungen eintragen

Öffne [Guthaben einsammeln](https://gtokentool.com/collection?chainId=56): Bleibt die Token-Adresse leer, wird die native Währung eingesammelt. Trage unter „Einsammeln nach“ die Zieladresse ein; bleibt „Betrag pro Wallet“ leer, wird nach Abzug des Gas-Reservats alles übertragen.

<figure><img src="../.gitbook/assets/en-ft-sweep-settings.png" alt=""><figcaption><p>Token-Adresse, Zieladresse und Betrag pro Wallet</p></figcaption></figure>

### 2. Quell-Wallets importieren

Pro Wallet eine Zeile mit privatem Schlüssel, alternativ durch Komma oder Leerzeichen getrennt. Die Schlüssel bleiben im Speicher der Seite für die lokale Signatur – kein Upload, nichts wird auf die Platte geschrieben. Nach dem Import siehst du die erkannten Wallets samt Guthaben.

<figure><img src="../.gitbook/assets/en-ft-sweep-wallets.png" alt=""><figcaption><p>Nach dem Import: erkannte Wallets und Guthaben</p></figcaption></figure>

### 3. Einsammeln starten und in der Wallet bestätigen

Zieladresse und Zahl der Wallets prüfen, dann „Einsammeln starten“. Jede Wallet zahlt ihr Gas selbst; reicht das Guthaben nicht, wird sie übersprungen und der Grund genannt.

<figure><img src="../.gitbook/assets/en-ft-sweep-submit.png" alt=""><figcaption><p>Prüfen und das Einsammeln starten</p></figcaption></figure>

## Ergebnis und Hinweise

* Das Tool zieht die Bestände vieler Quell-Wallets auf eine Empfängeradresse.
* Signiert wird nur lokal; nutze dafür eigene Wegwerf-Wallets und keine Wallet mit langfristigen Beständen.
* Vorher klein testen und prüfen, ob Asset und Adressen stimmen.

## FAQ

### F: Welche Assets lassen sich einsammeln?

**A:** BNB auf der BSC sowie beliebige BEP20-Token; pro Durchgang immer nur ein Asset.

### F: Bekomme ich Assets zurück, wenn die Adresse falsch war?

**A:** On-Chain-Transaktionen sind unwiderruflich. Sobald die Adresse on-chain steht, lässt sich nichts zurückholen oder ändern – Empfängeradresse vorher genau prüfen.

### F: Was kostet es?

**A:** Auf der EVM-Seite (BNB Chain, Ethereum, Base usw.) kostet das Einsammeln derzeit keine Plattformgebühr, nur das On-Chain-Gas jeder Wallet. Deshalb in jeder Wallet etwas native Währung lassen, sonst scheitert die Transaktion. Solana, TON, Sui und Tron rechnen nach eigenen Standards ab, siehe [Gebühren](../fu-wu-fei-yong.md).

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

