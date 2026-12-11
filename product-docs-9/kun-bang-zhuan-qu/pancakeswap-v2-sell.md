---
description: Token aus einem PancakeSwap-V2-Pool über mehrere Adressen gleichzeitig verkaufen – Menge pro Adresse, alles in einem Block gebündelt
---

# PancakeSwap V2: Ein-Klick-Verkauf

Der **Ein-Klick-Verkauf von GTokenTool** unterstützt PancakeSwap-V2-Pools: Du importierst mehrere Wallets, trägst je Wallet die Verkaufsmenge ein und reichst Freigaben, Verkäufe und Servicegebühr gemeinsam ein – möglichst im selben Block.

Passt zu Token, die zu PancakeSwap V2 migriert sind oder ohnehin in einem V2-Pool handeln. Token im FOUR.MEME-Innenpool laufen über [FOUR: Ein-Klick-Verkauf](four-sell.md), V3-Pools mit konzentrierter Liquidität über [PancakeSwap V3: Ein-Klick-Verkauf](pancakeswap-v3-sell.md).

## Vorbereitung

1. Ein Rechner oder ein Handy.
2. Eine BSC-Wallet ([MetaMask-Wallet installieren](../fu-zhu-xin-xi/metamask-installation.md)).
3. Die Adresse des Tokens und die passende Pool-Währung im PancakeSwap-V2-Pool (meist WBNB oder USDT).
4. Die privaten Schlüssel der Wallets mit den Token und je etwas BNB für Gas.

## Schritte

### 1. Seite öffnen und Netzwerk prüfen

Öffne `https://www.gtokentool.com/FourSell?chainId=56` und prüfe, dass oben rechts **BNB Chain** steht.

Diese Seite braucht keine Wallet-Verbindung: Die Wallets kommen per Import oder Erzeugung dazu.

<figure><img src="../.gitbook/assets/kunbang-sell-00-empty.png" alt=""><figcaption><p>Seite für den Ein-Klick-Verkauf: oben rechts BNB Chain prüfen</p></figcaption></figure>

### 2. Token-Adresse eintragen und SWAP(V2) wählen

Trage die Contract-Adresse des Tokens ein, prüfe Name, Kürzel und Dezimalstellen darunter und klicke dann unter „DEX-Auswahl“ auf **SWAP(V2)**.

<figure><img src="../.gitbook/assets/kunbang-v2-sell-01.png" alt=""><figcaption><p>SWAP(V2) wählen, Token-Adresse und Pool-Währung eintragen</p></figcaption></figure>

### 3. Pool-Währung wählen

„Pool-Währung wählen“ steht standardmäßig auf WBNB; im Dropdown findest du gängige Währungen, oder du fügst die Contract-Adresse direkt ein.

Eine falsche Pool-Währung führt dazu, dass kein Pool gefunden wird – die Seite meldet „Kurs nicht lesbar“. Prüfe dann, mit welcher Währung der Token auf PancakeSwap V2 tatsächlich gepaart ist (WBNB, USDT, BUSD …). Erst bei „Pool für diesen Token auf SWAP(V2) gefunden“ ist die Route nutzbar.

### 4. Slippage setzen

„Slippage“ steht standardmäßig auf 10 %; der Kurs wird pro Wallet um diesen Prozentsatz reduziert und als Mindestumsatz verwendet. Zu klein scheitert leicht, zu groß akzeptiert schlechtere Kurse.

### 5. Wallets importieren oder erzeugen

Klicke auf „Wallet erzeugen“ oder „Wallet importieren“:

* **Wallet erzeugen**: Anzahl eingeben und „Erzeugen“ klicken, die Wallets werden verschlüsselt im lokalen Browser gespeichert; exportiere sofort die privaten Schlüssel als Backup.
* **Wallet importieren**: jeden Schlüssel in eine Zeile einfügen.

Jedes Wallet behält mindestens 0,001 BNB für Gas.

<figure><img src="../.gitbook/assets/kunbang-v2-sell-02.png" alt=""><figcaption><p>Wallet-Verwaltung: Schlüssel importieren oder neue Wallets erzeugen</p></figcaption></figure>

### 6. Verkaufsmenge Zeile für Zeile eintragen

In der Spalte „Verkaufsmenge (Kürzel)“ trägst du die Menge je Wallet ein:

* Bei gleicher Menge: einen Wert unter „Einheitliche Verkaufsmenge“ eintragen und „Auf alle anwenden“ klicken;
* alles verkaufen: „Max“ in der Zeile klicken;
* jede Zeile muss gefüllt sein, leere Zeilen werden gemeldet.

<figure><img src="../.gitbook/assets/kunbang-v2-sell-03.png" alt=""><figcaption><p>Drei Wallets mit eigener Verkaufsmenge, Servicegebühr gestaffelt summiert</p></figcaption></figure>

### 7. „Ein-Klick-Verkauf“ klicken

Danach läuft **Kurse holen → Nonces holen → Paket simulieren → lokal signieren → Bundle senden → auf Block warten**. Scheitert eine Simulation, stoppt der Ablauf vor dem Signieren und es kostet nichts.

Bei Erfolg steht **Auf der Chain**, darunter Freigabe, Verkauf und die Servicegebühr von Wallet 1 – der Hash lässt sich über „Block-Explorer“ öffnen.

<figure><img src="../.gitbook/assets/kunbang-v2-sell-04.png" alt=""><figcaption><p>Verkauft: Freigaben, Verkäufe und Servicegebühr sind im Block</p></figcaption></figure>

## Ergebnis und Hinweise

* Verkäufe über viele Adressen im selben Block dämpfen den Kursimpact; einen Höchstpreis garantieren sie nicht.
* Servicegebühr 0,008 BNB/Adresse (≤10), ab der elften alle 0,005 BNB/Adresse, zentral von Wallet 1 bezahlt; jedes Wallet behält etwa 0,001 BNB Gas.
* Die Pool-Währung muss zum V2-Pool des Tokens passen, sonst gibt es keinen Kurs; V2 ist ein Standardpool mit fester Gebühr.
* Scheitert die Simulation, wird nichts gesendet und keine Servicegebühr fällig; behebe zuerst Guthaben, Freigabe oder Kursproblem.
* Der Schlüssel signiert nur lokal; frische Wallets nutzen und nach dem Verkauf austauschen.

## FAQ

### F: V2 oder V3?

**A:** Das hängt davon ab, wo die Liquidität liegt. PancakeSwap V2 ist ein Standardpool mit fester Gebühr, V3 ein Pool mit konzentrierter Liquidität nach Gebührenstufen; bei falschem DEX lässt sich kein Kurs lesen.

### F: Welche Pool-Währung trage ich ein?

**A:** Die Gegenwährung des Tokens im V2-Pool. Meist WBNB, teils USDT oder BUSD; bist du unsicher, sieh das Paar auf der PancakeSwap-Seite des Tokens nach.

### F: Warum taucht eine Freigabe-Transaktion auf?

**A:** Hat das Wallet den Token noch nicht für die V2-Route freigegeben, gibt das System zuerst frei und verkauft danach; beides erscheint in der Ergebnisliste.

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
