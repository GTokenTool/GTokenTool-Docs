---
description: Der komplette Ablauf mit dem Pump.fun-Market-Cap-Bot
hidden: true
---

# Pump.fun Market-Cap-Bot

Der Pump.fun-Market-Cap-Bot ist ein Botsystem für automatisierten und gebündelten Handel im Pump.fun-Innenpool: Du gibst einen Zielpreis vor, und der Bot kauft und verkauft entsprechend. Er verwaltet viele Konten gleichzeitig, führt Batch-Transaktionen effizient aus und senkt Kosten und Zeitaufwand, damit dein Kapital besser arbeitet.

## Videotutorial

{% embed url="https://youtu.be/wwexq1wDYP0" %}
Videotutorial
{% endembed %}

Mit dem Batch-Handel des Pump.fun-Market-Cap-Bots steuerst du mehrere Konten bequem, führst Batch-Transaktionen zügig aus und senkst Kosten und Zeitaufwand – für eine effizientere Nutzung deines Kapitals.

## Vorbereitung

1. Ein Rechner oder ein Handy
2. Ein Solana-Wallet ([Phantom-Wallet installieren](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation))
3. Die privaten Schlüssel der Wallets, die im Batch handeln sollen
4. Die Token, die im Batch gehandelt werden sollen
5. Etwas SOL für die Transaktionsgebühren (GAS)

## Hinweise

1. Der Bot arbeitet im Modus `single route`: Ein SOL-Pool lässt sich nur mit SOL handeln.
2. Der Bot unterstützt derzeit Pump-Pools.
3. Bei frisch gestarteten Projekten ist der Preis instabil – oft klappt der Handel erst mit `höherer Slippage`.
4. Fehlgeschlagene Transaktionen haben meist diese Ursachen: zu wenig Guthaben (Parameter falsch eingetragen?), abgelaufene Transaktion (langsamer Knoten), Ablauf nicht eingehalten (etwa ohne Pool-Abfrage losgelegt) oder zu niedrige Miner-Gebühr (lässt sich erhöhen).
5. Dein privater Schlüssel wird nicht auf der Plattform gespeichert, alles läuft im Frontend – du kannst es also bedenkenlos nutzen. Wenn dir das zu heikel ist, nimm ein neues Wallet.

## So funktioniert der Pump.fun Market-Cap-Bot

### 1. Wallet verbinden

Öffne die Seite des Pump.fun-Market-Cap-Bots: [https://sol.gtokentool.com/zh-CN/market/pumpMarket](https://sol.gtokentool.com/zh-CN/market/pumpMarket), klicke oben rechts auf Wallet verbinden und wähle das Netzwerk Main.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-33-41.png" alt=""><figcaption></figcaption></figure>

### 2. Token für den Batch-Handel eingeben

Suche den Token über seine Contract-Adresse und wähle den Ziel-Token aus.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-36-33.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-37-03.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-37-13.png" alt=""><figcaption></figcaption></figure>

### 3. Aktuellen Preis im Pool prüfen

Scrolle nach der Token-Auswahl ganz nach unten ins Log und sieh dir den aktuellen Preis des Tokens im Pool an. Mit `Log leeren` räumst du das Log auf; willst du den Preis danach erneut prüfen, klicke auf `Pool abfragen`.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-38-28.png" alt=""><figcaption></figcaption></figure>

### 4. Batch-Wallets importieren

Importiere die Batch-Wallets und frage die Bestände ab. `Wallets aktualisieren` frischt die Bestände auf. Mit `Alle löschen` entfernst du alle Wallets. Hakst du Wallets an und klickst auf `Alles verkaufen`, verkaufst du den Ziel-Token aus allen gewählten Wallets auf einmal. Über `Löschen` entfernst du ein einzelnes Wallet, über `Verkaufen` verkaufst du den Ziel-Token aus genau diesem Wallet. Das Aktualisieren-Symbol neben dem Ziel-Token frischt dessen Bestand in den Wallets auf.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-39-42.png" alt=""><figcaption></figcaption></figure>

### 5. Parameter setzen

**Handelsmodus:** Pump → Token kaufen; Dump → Token verkaufen; Volumen-Generierung → zufällig kaufen und verkaufen.

**Zielpreis:** Im Pump-Modus <mark style="color:purple;">muss der Zielpreis über dem aktuellen Token-Preis liegen</mark>. Im Dump-Modus <mark style="color:purple;">muss er darunter liegen</mark>.

**Betrag:** Im Pump-Modus ist das die SOL-Menge, die du einsetzt. Im Dump-Modus ist es die Menge Token, die du verkaufst.

* **Alles:** alle Token auf einmal verkaufen, unabhängig von Preis und Slippage.
* **Zufällig:** Token im eingestellten Betragsbereich zufällig kaufen bzw. verkaufen.
* **Fest:** eine feste SOL-Menge kaufen oder eine feste Token-Menge verkaufen.

**Kaufwahrscheinlichkeit (%):** im Modus Volumen-Generierung die Chance, einen Kauf auszuführen.

**Verkaufswahrscheinlichkeit (%):** im Modus Volumen-Generierung die Chance, einen Verkauf auszuführen.

**Kaufbetrag:** der Betragsbereich für Käufe.

**Verkaufsanteil (%):** der Anteil der Token, der verkauft wird.

**Mindestmenge zu verkaufender Token:** Bleibt nur noch so viel vom Ziel-Token übrig, wird nicht mehr verkauft, sondern nur gekauft.

**Ausführungsintervall:** der Abstand in Sekunden zwischen Käufen bzw. Verkäufen.

**Slippage:** die maximale Reibung, die eine Transaktion kosten darf. Bei frisch gelisteten Token eher höher ansetzen.

**Gas:** bestimmt bis zu einem gewissen Grad das Tempo – mehr Miner-Gebühr bedeutet im Prinzip schnellere Transaktionen.

* Standard: zusätzlich 500000 Gas, etwa 0,000175 SOL.
* Schnell: zusätzlich 1000000 Gas, etwa 0,00035 SOL.
* Andere: eigene Gas-Gebühr eintragen.

**Runden:** die Zahl der Handelsdurchläufe. <mark style="color:purple;">Ist sie gesetzt, stoppt der Handel nach der eingestellten Zahl automatisch, ohne manuelles Stoppen.</mark> Ein Durchlauf bedeutet, dass alle Wallets einmal dran waren.

**Multithreading:** Mit aktivem Multithreading konkurrieren die Wallets miteinander; dass neue Wallets anfangs scheitern, ist normal und legt sich nach einer Runde.

{% hint style="warning" %}
Reicht unser Knoten nicht für die gewünschte Thread-Zahl, kaufe einen privaten Knoten.

Stoppen die Threads nach dem Klick auf „Stop“ nicht, klicke mehrfach auf „Stop“. Bei „Alles verkaufen“ stoppt es automatisch.
{% endhint %}

**Parameter im Pump-Modus:**

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-41-57.png" alt=""><figcaption></figcaption></figure>

**Parameter im Dump-Modus:**

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-49-31.png" alt=""><figcaption></figcaption></figure>

**Parameter im Modus Volumen-Generierung:**

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-51-18.png" alt=""><figcaption></figcaption></figure>

### 6. Batch-Handel starten

Hake die Wallets an und klicke auf `Start`, um den Handel zu beginnen. Das Handelslog läuft live mit. Nach dem Ende kannst du im Log auf `Hash anzeigen` klicken, den Hash kopieren und im [Block-Explorer](https://solscan.io/) die Transaktion prüfen; alternativ siehst du am Aktualisieren-Symbol neben dem Ziel-Token, ob der Handel geklappt hat.

**Beispiel im Pump-Modus:**

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-47-29.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-17-53.png" alt=""><figcaption></figcaption></figure>

{% hint style="warning" %}
**Achtung**: Dieser Bot handelt vor allem Token im PUMP-Innenpool. Wurde der Token bereits auf Raydium gestartet, nutze den anderen Bot und wähle Raydium AMM.
{% endhint %}

## FAQ

### F: Warum finde ich meinen Pool nicht?

**A:** Der Bot unterstützt derzeit keine Token-2022; bei diesem Typ wird der Pool unter Umständen nicht gefunden.

### F: Wenn ich mehrere Adressen für Anti-Sandwich-Volumen importiere – gilt die Zahl pro Adresse oder insgesamt?

**A:** Die Zahl gilt für alle Adressen zusammen. Ein Kauf plus ein Verkauf pro Adresse zählt als ein Durchgang. Alle Wallets arbeiten reihum, bis die Gesamtzahl erreicht ist.

### F: Taugt der Bot für schnelle Trades in neue Meme-Coins?

**A:** Der Market-Cap-Bot ist für Teams gedacht, die den Markt ihres Projekts steuern – nicht für den Einstieg in frisch gestartete Coins. Handeln geht damit zwar auch, aber nicht mit der Geschwindigkeit von PEPE-Bots; diese Funktion gibt es derzeit nicht.

### F: Wie viele Wallets kann ich höchstens importieren?

**A:** Für stabile und flüssige Abläufe solltest du nicht mehr als 100 Wallets auf einmal importieren.

### F: Bekommt die Plattform meinen privaten Schlüssel?

**A:** Auf keinen Fall. Dein privater Schlüssel wird nicht auf der Plattform gespeichert, alles läuft im Frontend – du kannst es also bedenkenlos nutzen. Wenn dir das zu heikel ist, nimm ein neues Wallet.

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
