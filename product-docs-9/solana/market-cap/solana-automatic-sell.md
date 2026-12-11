---
hidden: true
---

# Automatischer Verkauf auf Solana

## Vorbereitung

1. Ein Rechner oder ein Handy
2. Ein Solana-Wallet ([Phantom-Wallet installieren](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation))
3. Die privaten Schlüssel der Wallets, die im Batch handeln sollen
4. Die Token, die im Batch gehandelt werden sollen
5. Etwas SOL für die Transaktionsgebühren (GAS)

## Hinweise

1. Der Bot arbeitet im Modus `single route`: Ein SOL-Pool lässt sich nur mit SOL handeln.
2. Der Bot unterstützt alle Pool-Typen.
3. Bei frisch gestarteten Projekten ist der Preis instabil – oft klappt der Handel erst mit `höherer Slippage`.
4. Fehlgeschlagene Transaktionen haben meist diese Ursachen: zu wenig Guthaben (Parameter falsch eingetragen?), abgelaufene Transaktion (langsamer Knoten), Ablauf nicht eingehalten (etwa ohne Pool-Abfrage losgelegt) oder zu niedrige Miner-Gebühr (lässt sich erhöhen).
5. Dein privater Schlüssel wird nicht auf der Plattform gespeichert, alles läuft im Frontend – du kannst es also bedenkenlos nutzen. Wenn dir das zu heikel ist, nimm ein neues Wallet.

## Ablauf des automatischen Verkaufs auf Solana

### 1. Wallet verbinden

Öffne die Seite für den automatischen Verkauf: [https://sol.gtokentool.com/zh-CN/market/AutoSell](https://sol.gtokentool.com/zh-CN/market/AutoSell), klicke oben rechts auf Wallet verbinden und wähle das Netzwerk Main.

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-08-22.png" alt=""><figcaption></figcaption></figure>

### 2. Token für den Batch-Handel eingeben

Suche den Token über seine Contract-Adresse und wähle den Ziel-Token aus.

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-07-00.png" alt=""><figcaption></figcaption></figure>

Danach das passende Basis-Token wählen.

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-06-19.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_11-11-26.png" alt=""><figcaption></figcaption></figure>

### 3. Pool-ID prüfen

Scrolle nach der Token-Auswahl ganz nach unten ins Log und sieh dir die aktuelle Pool-ID und den aktuellen Preis an. Mit `Log leeren` räumst du das Log auf; willst du die Pool-ID danach erneut prüfen, klicke auf `Pool abfragen`.

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-04-44.png" alt=""><figcaption></figcaption></figure>

### 4. Parameter setzen

**Handelsmodus:** erst kaufen, dann verkaufen; nur verkaufen, nicht kaufen.

**Betrag:** vier Varianten.

* Alles: alle Token auf einmal kaufen, unabhängig von Preis und Slippage.
* Zufällig: Token im eingestellten Betragsbereich zufällig kaufen.
* Fest: eine feste SOL-Menge kaufen.
* Zufälliger Prozentsatz: Token im eingestellten Prozentbereich zufällig kaufen.

**Verkaufsmenge (%):** der Anteil der Position, der verkauft wird.

**Preisänderung (%):** der Preis, zu dem verkauft wird. <mark style="color:purple;">Erst kaufen, dann verkaufen</mark>: Bei 2 % und einem Kaufpreis von 100 wird bei 102 verkauft. <mark style="color:purple;">Nur verkaufen</mark>: Bei 2 % und einem aktuellen Preis von 100 liegt der Verkaufspreis bei 102, alle Wallets verkaufen bei 102. <mark style="color:purple;">Wird dieser Preis innerhalb der Verkaufszeit nicht erreicht, wird zum Preis am Ende der Verkaufszeit verkauft.</mark>

**Verkaufszeit:** der Abstand in Sekunden zwischen Kauf und Verkaufsausführung.

**Ausführungsintervall:** der Abstand in Sekunden zwischen den Wallets.

**Slippage:** die maximale Reibung, die eine Transaktion kosten darf. Bei frisch gelisteten Token eher höher ansetzen.

**RPC:** Der Standardknoten ist öffentlich und langsam. Brauchst du mehr Tempo, trage deinen eigenen RPC-Knoten ein.

**PUMP kann den Pool nicht abfragen**: Diese Option einschalten, wenn PUMP den Pool nicht findet.

**DEX automatisch wählen**: Kennst du den DEX, wähle ihn selbst; kennst du ihn nicht, schalte diese Option ein. <mark style="color:purple;">Scheitert der Handel mit manuell gewähltem DEX, auf automatische DEX-Wahl umstellen und erneut versuchen.</mark>

**Gas:** bestimmt bis zu einem gewissen Grad das Tempo – mehr Miner-Gebühr bedeutet im Prinzip schnellere Transaktionen.

* Standard: zusätzlich 500000 Gas, etwa 0,000175 SOL.
* Schnell: zusätzlich 1000000 Gas, etwa 0,00035 SOL.
* Andere: eigene Gas-Gebühr eintragen.

{% hint style="warning" %}
Reicht unser Knoten nicht für die gewünschte Thread-Zahl, kaufe einen dedizierten Knoten.

Wenn du auf „Stop“ klickst und die Threads nicht stoppen, klicke mehrfach auf „Stop“. Bei „Alles verkaufen“ stoppt es automatisch.
{% endhint %}

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_11-12-07.png" alt=""><figcaption></figcaption></figure>

### 5. Batch-Wallets importieren und Parameter setzen

Importiere die Batch-Wallets und frage die Bestände ab. `Wallets aktualisieren` frischt die Bestände auf, `Löschen` entfernt ein Wallet, mit `Verkaufen` verkaufst du aus einem einzelnen Wallet. Trage `Preisänderung` und `Verkaufszeit` ein. <mark style="color:purple;">Wurden die Werte schon oben gesetzt, kannst du hier darauf verzichten – dann gelten für alle Wallets die oberen Parameter. Du kannst sie aber auch pro Wallet einzeln setzen.</mark>

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_11-12-23.png" alt=""><figcaption></figcaption></figure>

### 6. Batch-Handel starten

Das Handelslog läuft live mit.

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_11-12-37.png" alt=""><figcaption></figcaption></figure>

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
