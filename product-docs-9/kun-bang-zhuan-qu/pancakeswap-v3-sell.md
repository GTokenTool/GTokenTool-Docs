---
description: Token aus einem PancakeSwap-V3-Pool mit konzentrierter Liquidität über mehrere Adressen gleichzeitig verkaufen – Menge pro Adresse, alles in einem Block gebündelt
---

# PancakeSwap V3: Ein-Klick-Verkauf

Der **Ein-Klick-Verkauf von GTokenTool** unterstützt PancakeSwap-V3-Pools mit konzentrierter Liquidität: Du importierst mehrere Wallets, trägst je Wallet die Verkaufsmenge ein und reichst Freigaben, Verkäufe und Servicegebühr gemeinsam ein – möglichst im selben Block.

Der Unterschied zu V2: **Ein Token-Paar kann mehrere Gebührenstufen haben** (0,01 %, 0,05 %, 0,25 %, 1 %). Beim Verkauf musst du das Fee Tier des tatsächlichen Pools wählen, sonst lässt sich kein Kurs lesen. Token im FOUR.MEME-Innenpool laufen über [FOUR: Ein-Klick-Verkauf](four-sell.md), V2-Standardpools über [PancakeSwap V2: Ein-Klick-Verkauf](pancakeswap-v2-sell.md).

## Vorbereitung

1. Ein Rechner oder ein Handy.
2. Eine BSC-Wallet ([MetaMask-Wallet installieren](../fu-zhu-xin-xi/metamask-installation.md)).
3. Die Adresse des Tokens, die passende Pool-Währung und die Gebührenstufe des V3-Pools, in dem der Token liegt.
4. Die privaten Schlüssel der Wallets mit den Token und je etwas BNB für Gas.

## Schritte

### 1. Seite öffnen und Netzwerk prüfen

Öffne `https://www.gtokentool.com/FourSell?chainId=56` und prüfe, dass oben rechts **BNB Chain** steht. Diese Seite braucht keine Wallet-Verbindung.

<figure><img src="../.gitbook/assets/kunbang-sell-00-empty.png" alt=""><figcaption><p>Seite für den Ein-Klick-Verkauf: oben rechts BNB Chain prüfen</p></figcaption></figure>

### 2. Token-Adresse eintragen und SWAP(V3) wählen

Trage die Contract-Adresse des Tokens ein, prüfe Name, Kürzel und Dezimalstellen und klicke unter „DEX-Auswahl“ auf **SWAP(V3)**.

<figure><img src="../.gitbook/assets/kunbang-v3-sell-01.png" alt=""><figcaption><p>SWAP(V3) wählen sowie Pool-Währung und Fee Tier festlegen</p></figcaption></figure>

### 3. Pool-Währung wählen

„Pool-Währung wählen“ steht standardmäßig auf WBNB; im Dropdown findest du gängige Währungen, oder du fügst die Contract-Adresse direkt ein.

Die Pool-Währung muss zum tatsächlichen V3-Pool des Tokens passen; bei falscher Wahl meldet die Seite, dass kein Kurs lesbar ist.

### 4. Fee Tier wählen

Wähle unter „Fee Tier“ die Gebührenstufe des Pools: **0,01 % / 0,05 % / 0,25 % / 1 %**.

Dasselbe Paar kann in mehreren Stufen Pools haben, die Liquidität liegt aber meist in einer. Eine falsche Stufe bedeutet keinen Kurs; erst bei „Pool für diesen Token auf SWAP(V3) gefunden“ ist die Route nutzbar. Bist du unsicher, sieh die Gebührenrate des Pools auf der PancakeSwap-Seite des Tokens nach.

### 5. Slippage setzen

„Slippage“ steht standardmäßig auf 10 %; der Kurs wird pro Wallet um diesen Prozentsatz reduziert und als Mindestumsatz verwendet. Pools mit konzentrierter Liquidität bewegen den Preis schneller – bei dünnen Pools darfst du die Slippage großzügiger setzen, aber nicht extrem hoch, nur um den Trade durchzubekommen.

### 6. Wallets importieren oder erzeugen

Klicke auf „Wallet erzeugen“ oder „Wallet importieren“:

* **Wallet erzeugen**: Anzahl eingeben und „Erzeugen“ klicken, die Wallets werden verschlüsselt lokal gespeichert; exportiere sofort die privaten Schlüssel als Backup;
* **Wallet importieren**: jeden Schlüssel in eine Zeile einfügen.

Jedes Wallet behält mindestens 0,001 BNB für Gas.

<figure><img src="../.gitbook/assets/kunbang-v3-sell-02.png" alt=""><figcaption><p>Wallet-Verwaltung: Schlüssel importieren oder neue Wallets erzeugen</p></figcaption></figure>

### 7. Verkaufsmenge Zeile für Zeile eintragen

In der Spalte „Verkaufsmenge (Kürzel)“ trägst du die Menge je Wallet ein; bei gleichen Mengen hilft „Auf alle anwenden“, für den vollen Bestand klickst du „Max“ in der Zeile. Jede Zeile muss gefüllt sein.

<figure><img src="../.gitbook/assets/kunbang-v3-sell-03.png" alt=""><figcaption><p>Drei Wallets mit eigener Verkaufsmenge, Servicegebühr gestaffelt summiert</p></figcaption></figure>

### 8. „Ein-Klick-Verkauf“ klicken

Danach läuft **Kurse holen → Nonces holen → Paket simulieren → lokal signieren → Bundle senden → auf Block warten**. Scheitert die Simulation, stoppt der Ablauf vor dem Signieren und es kostet nichts.

Bei Erfolg steht **Auf der Chain**, darunter Freigabe, Verkauf und die Servicegebühr von Wallet 1.

<figure><img src="../.gitbook/assets/kunbang-v3-sell-04.png" alt=""><figcaption><p>Verkauft: Freigaben, Verkäufe und Servicegebühr sind im Block</p></figcaption></figure>

## Ergebnis und Hinweise

* Verkäufe über viele Adressen im selben Block dämpfen den Kursimpact; einen Höchstpreis garantieren sie nicht.
* Servicegebühr 0,008 BNB/Adresse (≤10), ab der elften alle 0,005 BNB/Adresse, zentral von Wallet 1 bezahlt; jedes Wallet behält etwa 0,001 BNB Gas.
* Bei V3 muss das Fee Tier stimmen (0,01 % / 0,05 % / 0,25 % / 1 %), sonst lässt sich kein Kurs lesen.
* Scheitert die Simulation, wird nichts gesendet und keine Servicegebühr fällig; bei dünnen Pools die Slippage etwas großzügiger setzen, aber nicht extrem hoch.
* Der Schlüssel signiert nur lokal; frische Wallets nutzen und nach dem Verkauf austauschen.

## FAQ

### F: Wie finde ich das Fee Tier?

**A:** Öffne den Pool des Tokens auf PancakeSwap und sieh die Gebührenrate (0,01 %, 0,05 %, 0,25 % oder 1 %); wähle dieselbe Stufe auf der Seite. Eine falsche Stufe äußert sich meist als „Kurs nicht lesbar“.

### F: V3 oder V2?

**A:** Das hängt davon ab, wo die Liquidität liegt. V3 ist ein Pool mit konzentrierter Liquidität nach Gebührenstufen, V2 ein Standardpool mit fester Gebühr. Bei falschem DEX lässt sich kein Kurs lesen.

### F: Warum taucht eine Freigabe-Transaktion auf?

**A:** Hat das Wallet den Token noch nicht für die V3-Route freigegeben, gibt das System zuerst frei und verkauft danach; beides erscheint in der Ergebnisliste.

### F: Wie wird die Servicegebühr berechnet?

**A:** Bis 10 Adressen 0,008 BNB/Adresse, ab der elften alle zu 0,005 BNB/Adresse, zentral von Wallet 1 bezahlt; jedes Wallet behält etwa 0,001 BNB Gas.

### F: Ist der private Schlüssel sicher?

**A:** Er signiert nur lokal und wird nicht an einen Server geschickt. Nutze eigene, frische Wallets und tausche sie nach dem Verkauf aus.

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
