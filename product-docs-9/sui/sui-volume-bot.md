---
description: "Marktkapitalisierungs-Bot für Sui: Wallet-Batches handeln automatisch, erzeugen Volumen und treiben den Kurs."
---

# Marktkapitalisierungs-Bot für Sui

Der Sui-Markt-Bot von GTokenTool nutzt Wallet-Batches, um in festen Intervallen automatisch zu kaufen, zu verkaufen oder Volumen zu erzeugen – mit drei Modi: Kurs treiben, Kurs drücken und Volumen. Wallets importieren, Basis- und Ziel-Token wählen, Parameter setzen und starten.

Die Plattformgebühr beträgt **0,02 SUI pro Transaktion on-chain**, Netzwerk-Gas kommt extra.

## Videotutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Vorbereitung

1. Ein Rechner oder Smartphone.
2. Sui Wallet installieren (heute Slush): [Sui Wallet installieren und nutzen](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
3. Die privaten Schlüssel der Wallets, mit denen der Bot handelt.
4. Die Token, die für die Batch-Trades nötig sind.
5. Genug SUI und Basis-Token in den Wallets – reicht es nicht, scheitern die Trades.

## Schritte

### 1. Markt-Bot öffnen und Wallet verbinden

Markt-Bot: [https://sui.gtokentool.com/zh-CN/market](https://sui.gtokentool.com/zh-CN/market)

Prüfe oben rechts „Mainnet“ und klicke auf „Wallet verbinden“; am besten mit Sui Wallet (Slush).

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="Oben rechts Wallet verbinden"><figcaption><p>Oben rechts Mainnet prüfen und auf „Wallet verbinden“ klicken</p></figcaption></figure>

### 2. Token-Paar wählen

<figure><img src="../.gitbook/assets/en-sui3-volume-pair.png" alt="Token-Paar"><figcaption><p>Token-Paar: Basis-Token und Ziel-Token</p></figcaption></figure>

**Basis-Token (Wert-Token):** Klicke auf den Bereich Basis-Token und wähle im Fenster SUI, USDC oder USDT:

<figure><img src="../.gitbook/assets/en-sui3-volume-base-token.png" alt="Basis-Token wählen"><figcaption><p>Basis-Token: SUI / USDC / USDT</p></figcaption></figure>

**Ziel-Token:** Klicke auf den Bereich Ziel-Token und gib im Fenster den vollständigen Sui-Token-Typ ein (Format `0x…::module::SYMBOL`, zum Beispiel `0x0eab…369c::echo::ECHO`), dann suchen und auswählen. Token on-chain lassen sich erst nach dem Verbinden der Wallet suchen.

<figure><img src="../.gitbook/assets/en-sui3-volume-target-token.png" alt="Ziel-Token wählen"><figcaption><p>Ziel-Token: vollständigen Token-Typ eingeben und suchen</p></figcaption></figure>

### 3. Modus wählen und Parameter setzen

* **Kaufen (Kurs treiben):** Der Zielpreis muss über dem aktuellen Kurs liegen; der Betrag ist die Menge SUI, die ausgegeben wird.
* **Verkaufen (Kurs drücken):** Der Zielpreis muss unter dem aktuellen Kurs liegen; der Betrag ist die Menge der Token, die verkauft wird.
* **Volumen erzeugen:** zufällige Käufe und Verkäufe; Kauf-/Verkaufswahrscheinlichkeit, Betrag und Mindestschwelle sind einstellbar.

<figure><img src="../.gitbook/assets/en-sui3-volume-sell-mode.png" alt="Parameter Verkaufsmodus"><figcaption><p>Parameter im Verkaufsmodus (Kurs drücken)</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-sui3-volume-wash-mode.png" alt="Parameter Volumenmodus"><figcaption><p>Parameter im Volumenmodus</p></figcaption></figure>

Die Ausführungsparameter:

* **Intervall:** Sekunden zwischen zwei Käufen oder Verkäufen.
* **Slippage:** maximaler Verlust pro Trade; bei frisch gelisteten Token eher höher ansetzen.
* **DEX-Auswahl:** passenden Pool-Typ wählen, sonst können Trades scheitern.
* **GAS:** standardmäßig rund 0,01 SUI, für schnelle Ausführung rund 0,02 SUI, auch frei einstellbar.
* **Erweiterte Einstellungen:** Multithreading (Wallets konkurrieren, einzelne Fehlschläge möglich), Kaufobergrenze, Anzahl der Runden usw. – bei Bedarf aufklappen.

### 4. Bot-Wallets importieren

Klicke rechts auf den Tab „Bot-Wallets“ (oder „Wallets verwalten“) und dann auf „Wallet importieren“:

* private Schlüssel bestehender Wallets importieren oder einen neuen Batch Wallets erzeugen;
* nach dem Import kannst du mit „Wallets aktualisieren“ die Guthaben neu laden und mit „Alle löschen“ leeren;
* nur angehakte Wallets nehmen am Handel teil.

<figure><img src="../.gitbook/assets/en-sui3-volume-bot-wallets.png" alt="Bot-Wallets"><figcaption><p>Bot-Wallets: Wallets importieren und für den Handel anhaken</p></figcaption></figure>

### 5. Starten

Wechsle zurück auf den Tab „Markt-Bot“, hake die Wallets an und klicke auf „Start“ – das Laufprotokoll erscheint live; zum Beenden auf „Stopp“ klicken. Jeder Lauf wird als Eintrag gespeichert.

<figure><img src="../.gitbook/assets/en-sui3-volume-run-log.png" alt="Laufprotokoll"><figcaption><p>Laufprotokoll: Start / Stopp, Log und aktueller Kurs</p></figcaption></figure>

## Ergebnis und Hinweise

* Erfolgsmeldungen im Log und die passende Transaktion in Suiscan bedeuten: Die Transaktion ist on-chain.
* Slippage, Zielpreis, Gas und Multithreading beeinflussen die Erfolgsquote; bei frisch gelisteten Token erst mit kleinen Beträgen testen.
* Private Schlüssel werden nur im Frontend zum Signieren verwendet und nicht gespeichert; nach dem Einsatz am besten die Wallets wechseln.
* Die Gebühr beträgt **0,02 SUI pro Vorgang**, Netzwerk-Gas extra – maßgeblich ist die Anzeige auf der Seite.
* Ein Wechsel in einen anderen Browser-Tab, minimiertes Fenster, Ruhezustand oder Sperren des Rechners können die Ausführung verzögern; beim Schließen der Seite stoppen weitere Trades.

## FAQ

### F: Warum finde ich den Ziel-Token nicht?

**A:** Du musst den vollständigen Sui-Token-Typ eingeben (`0x…::module::SYMBOL`), nicht nur die Adresse. Außerdem lassen sich Token erst nach dem Verbinden der Wallet suchen.

### F: Warum scheitern die Trades immer wieder?

**A:** Häufige Ursachen sind zu niedrige Slippage, zu wenig Gas, ein falscher DEX-Pool oder zu wenig Guthaben. Slippage und Gas etwas erhöhen und erneut versuchen.

### F: Sind die privaten Schlüssel sicher?

**A:** Sie nehmen nur lokal am Signieren teil und werden nicht hochgeladen. Trotzdem: dedizierte Wallets mit kleinen Beträgen nutzen und nach dem Einsatz wechseln.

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
