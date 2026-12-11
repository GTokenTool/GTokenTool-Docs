---
description: "Ein-Klick-Verkauf im Überblick: FOUR.MEME, PancakeSwap V2 oder V3 – Auswahl, Gebühren und Sicherheit des privaten Schlüssels."
---

# Ein-Klick-Verkauf (FOUR / V2 / V3)

Der Ein-Klick-Verkauf ist ein Einstieg mit drei DEX-Optionen: **FOUR.MEME-Innenpool**, **SWAP(V2)** und **SWAP(V3)**. Du importierst mehrere Wallets, trägst pro Wallet die Verkaufsmenge ein und reichst Freigaben, Verkäufe und Servicegebühr gemeinsam ein – möglichst im selben Block, damit ein einzelner großer Verkauf den Kurs nicht abstürzen lässt.

Welche Stufe du nimmst, hängt davon ab, wo die Liquidität des Tokens gerade liegt. Die Schritte stehen je DEX in diesen drei Artikeln:

* [FOUR: Ein-Klick-Verkauf](../kun-bang-zhuan-qu/four-sell.md): der Token liegt noch im FOUR.MEME-Innenpool.
* [PancakeSwap V2: Ein-Klick-Verkauf](../kun-bang-zhuan-qu/pancakeswap-v2-sell.md): der Token liegt in einem V2-Standardpool.
* [PancakeSwap V3: Ein-Klick-Verkauf](../kun-bang-zhuan-qu/pancakeswap-v3-sell.md): der Token liegt in einem V3-Pool mit konzentrierter Liquidität, Fee Tier nötig.

## Vorbereitung

1. Ein Rechner oder ein Handy.
2. Eine BSC-Wallet ([MetaMask-Wallet installieren](../fu-zhu-xin-xi/metamask-installation.md)).
3. Die Adresse des Tokens und der DEX, auf dem er liegt: FOUR, V2 oder V3.
4. Bei V2/V3 die Pool-Währung; bei V3 zusätzlich die Gebührenstufe (0,01 % / 0,05 % / 0,25 % / 1 %).
5. Die privaten Schlüssel der Wallets mit den Token und je etwa 0,001 BNB Gas.
6. Servicegebühr: bis 10 Adressen 0,008 BNB/Adresse, ab der elften alle zu 0,005 BNB/Adresse, zentral vom 1. Wallet bezahlt.

## Schritte

### 1. Zuerst klären, in welchem Pool der Token liegt

* Noch im FOUR.MEME-Innenpool: FOUR-Ein-Klick-Verkauf.
* Bereits zu PancakeSwap V2 migriert: SWAP(V2).
* In einem V3-Pool mit konzentrierter Liquidität: SWAP(V3), Fee Tier prüfen.

Bei falschem DEX lässt sich kein Kurs lesen.

### 2. Seite öffnen und DEX wählen

Öffne [https://www.gtokentool.com/FourSell?chainId=56](https://www.gtokentool.com/FourSell?chainId=56) und prüfe, dass oben rechts **BNB Chain** steht. Die Seite braucht keine Wallet-Verbindung.

<figure><img src="../.gitbook/assets/en-kunbang-sell-00-empty.png" alt=""><figcaption><p>Seite für den Ein-Klick-Verkauf: oben rechts BNB Chain prüfen</p></figcaption></figure>

Klicke unter „DEX-Auswahl“ die passende Stufe an: FOUR.MEME, SWAP(V2) oder SWAP(V3).

### 3. Token, Pool-Währung und Slippage eintragen

* Contract-Adresse des Tokens eintragen und Name, Kürzel und Dezimalstellen prüfen.
* Bei V2/V3 die Pool-Währung wählen; bei V3 zusätzlich das Fee Tier.
* Slippage setzen: Der Kurs wird pro Wallet um diesen Prozentsatz reduziert und als Mindestumsatz verwendet. Zu klein scheitert leicht, zu groß akzeptiert schlechte Preise.

### 4. Wallets importieren oder erzeugen

Klicke auf „Wallet erzeugen“ oder „Wallet importieren“:

* **Wallet erzeugen**: Anzahl eingeben, die Wallets werden verschlüsselt im lokalen Browser gespeichert; exportiere direkt danach die privaten Schlüssel als Backup.
* **Wallet importieren**: jeden privaten Schlüssel in eine eigene Zeile einfügen.

Jedes Wallet behält mindestens 0,001 BNB für Gas.

### 5. Verkaufsmenge Zeile für Zeile eintragen

In der Spalte „Verkaufsmenge“ trägst du die Menge je Wallet ein:

* Gleiche Menge: einen Wert unter „Einheitliche Verkaufsmenge“ eintragen und „Auf alle anwenden“ klicken.
* Alles verkaufen: in der Zeile auf „Max“ klicken.
* Jede Zeile muss gefüllt sein; leere Zeilen werden mit dem jeweiligen Wallet gemeldet.

### 6. „Ein-Klick-Verkauf“ klicken

Die Seite holt Kurse → holt Nonces → simuliert das gesamte Paket → signiert lokal → sendet das Bundle → wartet auf die Aufnahme in einen Block. Scheitert eine Simulation, stoppt der Ablauf vor dem Signieren und es kostet nichts.

Bei Erfolg steht **Auf der Chain**, darunter Freigabe, Verkauf und Servicegebühr je Wallet – der Hash lässt sich über „Block-Explorer“ öffnen.

## Ergebnis und Hinweise

* Verkäufe über viele Adressen im selben Block dämpfen den Kursimpact eines großen Einzelverkaufs – garantieren aber keinen Höchstpreis.
* Die Servicegebühr ist gestaffelt und wird zentral vom 1. Wallet bezahlt; jedes Wallet behält eigenes Gas.
* Der private Schlüssel signiert nur lokal und geht nicht an einen Server; nimm eigene, frische Wallets und tausche sie nach dem Verkauf aus.
* Scheitert die Simulation, wird nichts gesendet und keine Servicegebühr fällig; behebe zuerst Guthaben, Freigabe oder Kursproblem wie auf der Seite genannt.
* Maximal 46 Wallets; die Seite läuft im Mainnet und im Testnetz, für echte Aktionen zählt das Mainnet.

## FAQ

### F: FOUR, V2 oder V3?

**A:** Nach der Liquidität: noch im FOUR-Innenpool → FOUR; zu PancakeSwap V2 migriert → SWAP(V2); V3-Pool mit konzentrierter Liquidität → SWAP(V3).

### F: Wie finde ich das Fee Tier bei V3?

**A:** Öffne den Pool des Tokens auf PancakeSwap und sieh die Gebührenrate (0,01 % / 0,05 % / 0,25 % / 1 %); wähle dieselbe Stufe auf der Seite. Ein falsches Tier äußert sich meist als „Kurs nicht lesbar“.

### F: Wie wird die Servicegebühr berechnet?

**A:** Bis 10 Adressen 0,008 BNB/Adresse, ab der elften alle zu 0,005 BNB/Adresse, zentral vom 1. Wallet bezahlt; jedes Wallet behält zusätzlich etwa 0,001 BNB Gas.

### F: Ist der private Schlüssel sicher?

**A:** Er signiert nur lokal und wird nicht an einen Server geschickt. Nutze eigene, frische Wallets und tausche sie nach dem Verkauf aus.

### F: Warum taucht eine Freigabe-Transaktion auf?

**A:** Hat ein Wallet den Token noch nicht für die passende Route freigegeben, gibt das System zuerst die Freigabe und verkauft danach; beides erscheint in der Ergebnisliste.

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
