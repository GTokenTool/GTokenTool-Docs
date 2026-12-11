---
description: "Market-Cap-Bot (alte Version): alte Oberfläche und alter Ablauf."
---

# Market-Cap-Bot (alte Version)

> Dies ist die Anleitung für die alte Version des Market-Cap-Bots. Die neue Version ist live; Oberfläche und Funktionen findest du unter [Market-Cap-Bot](market-cap-robot.md).

## Videotutorial

{% embed url="https://www.youtube.com/watch?v=vPbpNPzt8qs" %}

## Unterstützte Chains und Swap-DEXs

* ETH: Uniswap V2, Uniswap V3
* BSC: PancakeSwap V2, PancakeSwap V3, PancakeSwap V4 (CLAMM), FOUR, Flap
* ARB: Uniswap V2, Uniswap V3
* BASE: Uniswap V2, Uniswap V3
* Polygon: QuickSwap V2, Uniswap V2, Uniswap V3
* X Layer: PotatoSwap V2
* Robinhood: Uniswap V2, Uniswap V3, Flap

## So läuft der Market-Cap-Bot ab

### 1. Wallet verbinden

Market-Cap-Bot: [https://robotv2.gtokentool.com/#/marketbot](https://robotv2.gtokentool.com/#/marketbot)

Oben rechts auf der Seite auf „Wallet verbinden“ klicken (MetaMask auswählen) und danach die Chain wählen; ich zeige es im BSC-Testnet. Achte darauf, dass das Netzwerk in der Wallet zur gewählten Chain passt – sonst entstehen unnötige Verluste.

<mark style="color:purple;">Gebühr ohne Mitgliedschaft: 0,0001 BNB pro Transaktion – je Chain unterschiedlich, maßgeblich ist die Angabe auf der Seite.</mark> Ein Klick auf „`Mitgliedschaft freischalten`“ führt zur Seite für den Abschluss.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_15-55-01.png" alt=""><figcaption><p>Wallet verbinden</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-Snipaste_2025-11-19_15-56-14.png" alt=""><figcaption><p>Chain auswählen</p></figcaption></figure>

### 2. Grundeinstellungen

Börse wählen, Token-Adresse eingeben und den passenden Pool-Typ auswählen oder eintragen. Bei PancakeSwap V3 kommt zusätzlich das Fee-Tier des Pools dazu.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_16-01-29.png" alt=""><figcaption><p>Token-Infos konfigurieren</p></figcaption></figure>

Danach auf „`Pool suchen`“ klicken und prüfen, ob die Pool-Infos stimmen. Schlägt die Suche fehl, die Pool-Angaben kontrollieren.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_16-04-32.png" alt=""><figcaption><p>Pool suchen</p></figcaption></figure>

### 3. Modus wählen und Parameter setzen

Zur Wahl stehen vier Modi: Pump (hochtreiben), Dump (abverkaufen), Volumen erzeugen und Swing-Trading (hoch verkaufen, tief kaufen).

#### Pump-Modus:

* **Kaufberechnung:** Betrag, Menge (gleiche Werte in beiden Feldern bedeuten einen festen Wert)
* **Zeitintervall:** Standard 8–15 Sekunden, frei änderbar
* **Slippage:** Pflichtfeld, nach eigenem Bedarf setzen
* **Erweiterte Einstellungen:** optional
* **Wallet-Nutzung:** der Reihe nach, zufällig
* **Zielpreis:** Beim Zielpreis stoppt das Programm (<mark style="color:purple;">im Pump-Modus muss der Zielpreis über dem aktuellen Preis liegen</mark>)
* **gasLimit / gasPrice / Wallets handeln gleichzeitig:** Mehrere Wallets kaufen und verkaufen zugleich (<mark style="color:purple;">der Pump-Modus unterstützt nur den Ein-Klick-Kauf, als Kaufberechnung muss Betrag gewählt sein</mark>), Ausführungszahl einstellbar (Standard: einmal)

Für gleichzeitiges Handeln zuerst auf „`Freigeben`“ klicken, dann auf „`Ein-Klick-Kauf`“.

<figure><img src="../.gitbook/assets/en-Snipaste_2025-11-19_16-28-52.png" alt=""><figcaption><p>Parameter im Pump-Modus</p></figcaption></figure>

#### Dump-Modus:

* **Verkaufsberechnung:** Prozent, Betrag, Menge (gleiche Werte in beiden Feldern bedeuten einen festen Wert)
* **Zeitintervall:** Standard 8–15 Sekunden, frei änderbar
* **Slippage:** Pflichtfeld, nach eigenem Bedarf setzen
* **Erweiterte Einstellungen:** optional
* **Wallet-Nutzung:** der Reihe nach, zufällig
* **Zielpreis:** Beim Zielpreis stoppt das Programm (<mark style="color:purple;">im Dump-Modus muss der Zielpreis unter dem aktuellen Preis liegen</mark>)
* **gasLimit / gasPrice / Wallets handeln gleichzeitig:** Mehrere Wallets kaufen und verkaufen zugleich (<mark style="color:purple;">der Dump-Modus unterstützt nur den Ein-Klick-Verkauf, als Verkaufsberechnung Menge oder Prozent wählen</mark>), Ausführungszahl einstellbar (Standard: einmal)

Für gleichzeitiges Handeln zuerst auf „`Freigeben`“ klicken, dann auf „`Ein-Klick-Verkauf`“.

<figure><img src="../.gitbook/assets/en-Snipaste_2025-11-19_16-36-20.png" alt=""><figcaption><p>Parameter im Dump-Modus</p></figcaption></figure>

#### Volumen-Modus:

* **Kaufwahrscheinlichkeit:** Daraus wird die Verkaufswahrscheinlichkeit berechnet (40 % Kauf bedeutet 60 % Verkauf)
* **Kaufberechnung:** Betrag, Menge (gleiche Werte in beiden Feldern bedeuten einen festen Wert)
* **Verkaufsberechnung:** Prozent, Betrag, Menge (gleiche Werte in beiden Feldern bedeuten einen festen Wert)
* **Zeitintervall:** Standard 8–15 Sekunden, frei änderbar
* **Mindestpreis:** Fällt der Preis während des Laufs darunter, stoppt die Ausführung; Standard 0 (optional)
* **Höchstpreis:** Steigt der Preis während des Laufs darüber, stoppt die Ausführung; Standard unendlich (optional)
* **Slippage:** Pflichtfeld, nach eigenem Bedarf setzen
* **Erweiterte Einstellungen:** optional
* **Wallet-Nutzung:** der Reihe nach, zufällig
* **gasLimit / gasPrice / Wallets handeln gleichzeitig:** Mehrere Wallets kaufen und verkaufen zugleich (<mark style="color:purple;">wird im Volumen-Modus nicht unterstützt</mark>), Ausführungszahl einstellbar (Standard: einmal)

<figure><img src="../.gitbook/assets/en-Snipaste_2025-11-19_16-45-58.png" alt=""><figcaption><p>Parameter im Volumen-Modus</p></figcaption></figure>

#### Swing-Modus:

* **Kaufberechnung:** Betrag, Menge (gleiche Werte in beiden Feldern bedeuten einen festen Wert)
* **Verkaufsberechnung:** Prozent, Betrag, Menge (gleiche Werte in beiden Feldern bedeuten einen festen Wert)
* **Zeitintervall:** Standard 8–15 Sekunden, frei änderbar
* **Mindestpreis:** Unter diesem Preis wird gekauft – der Preisboden im Market-Cap-Management
* **Höchstpreis:** Über diesem Preis wird verkauft – die Obergrenze im Market-Cap-Management
* **Slippage:** Pflichtfeld, nach eigenem Bedarf setzen
* **Erweiterte Einstellungen:** optional
* **Wallet-Nutzung:** der Reihe nach, zufällig
* **gasLimit / gasPrice / Wallets handeln gleichzeitig:** Mehrere Wallets kaufen und verkaufen zugleich (<mark style="color:purple;">wird im Swing-Modus nicht unterstützt</mark>), Ausführungszahl einstellbar (Standard: einmal)

<figure><img src="../.gitbook/assets/en-Snipaste_2025-11-19_18-07-57.png" alt=""><figcaption><p>Parameter im Swing-Modus</p></figcaption></figure>

### 4. Wallets importieren

Auf „`Wallet importieren`“ klicken, den privaten Schlüssel eingeben und „`Importieren`“ bestätigen.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-12-47.png" alt=""><figcaption><p>Wallets importieren</p></figcaption></figure>

Nach dem Import erscheinen Wallet-Guthaben, das Guthaben der Basiswährung im Pool und das Token-Guthaben. Wird nichts angezeigt, auf „Aktualisieren“ klicken, um die aktuellen Guthaben zu holen. <mark style="color:purple;">Vor jeder Handelsrunde einmal aktualisieren – sonst scheitert eine Transaktion an zu wenig Guthaben.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-16-03.png" alt=""><figcaption><p>Import erfolgreich</p></figcaption></figure>

### 5. Handeln starten

Auf „`Start`“ klicken, dann laufen die Transaktionen. Ohne Zielpreis oder mit aktiviertem gleichzeitigem Handeln musst du selbst auf „`Stopp`“ klicken. Nach einer erfolgreichen Transaktion erscheint der Hash; ein Klick öffnet den passenden Block-Explorer mit den Details.

#### Pump-Modus:

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-23-16.png" alt=""><figcaption><p>Transaktions-Log im Pump-Modus</p></figcaption></figure>

Über „`Aktualisieren`“ prüfst du, ob der Kauf durchging.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-29-57.png" alt=""><figcaption><p>Ergebnis im Pump-Modus</p></figcaption></figure>

#### Dump-Modus:

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-31-34.png" alt=""><figcaption><p>Transaktions-Log im Dump-Modus</p></figcaption></figure>

Über „`Aktualisieren`“ prüfst du, ob der Verkauf durchging.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-32-22.png" alt=""><figcaption><p>Ergebnis im Dump-Modus</p></figcaption></figure>

#### Volumen-Modus:

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-52-06.png" alt=""><figcaption><p>Transaktions-Log im Volumen-Modus</p></figcaption></figure>

Über „`Aktualisieren`“ prüfst du, ob die Transaktion durchging.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-41-33.png" alt=""><figcaption><p>Ergebnis im Volumen-Modus</p></figcaption></figure>

#### Swing-Modus:

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-56-42.png" alt=""><figcaption><p>Transaktions-Log im Swing-Modus</p></figcaption></figure>

Über „`Aktualisieren`“ prüfst du, ob die Transaktion durchging.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-56-57.png" alt=""><figcaption><p>Ergebnis im Swing-Modus</p></figcaption></figure>

### 6. Weitere Funktionen

#### Wallets erzeugen:

Auf „`Wallets erzeugen`“ klicken, die Anzahl eingeben und „`OK`“ bestätigen. <mark style="color:purple;">Achtung: Erzeugen überschreibt vorhandene Wallets, und sie lassen sich nicht wiederherstellen. Sichere vorher unbedingt die Schlüssel der bestehenden Wallets.</mark> <mark style="color:purple;background-color:purple;">Kostenlos.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-00-32.png" alt=""><figcaption><p>Wallets erzeugen</p></figcaption></figure>

Nach dem Erzeugen auf „`Schlüssel exportieren`“ klicken. <mark style="color:purple;">Prüfe, dass die Wallet-Daten vollständig heruntergeladen wurden – sonst entstehen unnötige Verluste.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-08-04.png" alt=""><figcaption><p>Schlüssel exportieren</p></figcaption></figure>

#### Überweisen:

Der Button `Überweisen` neben dem jeweiligen Token schickt Token aus der verbundenen Wallet an jedes Wallet. <mark style="color:purple;">Pro Überweisung 0,02 BNB, gezahlt von der verbundenen Wallet; mit Mitgliedschaft die Hälfte.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-10-37.png" alt=""><figcaption><p>Batch-Überweisung</p></figcaption></figure>

Nach Erfolg erscheint ein Hinweis; über „`Aktualisieren`“ siehst du den Stand der Überweisungen.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-15-05.png" alt=""><figcaption><p>Batch-Überweisung erfolgreich</p></figcaption></figure>

#### Einzelnes Wallet verkaufen:

Der Button `Verkaufen` hinter dem jeweiligen Wallet verkauft alle Token dieses Wallets. <mark style="color:purple;">Gebühr wie im Dump-Modus,</mark> <mark style="color:purple;background-color:purple;">mit Mitgliedschaft kostenlos.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-17-41.png" alt=""><figcaption><p>Einzelnes Wallet verkaufen</p></figcaption></figure>

#### Alles verkaufen:

„`Alles verkaufen`“ verkauft die Token aller Wallets. <mark style="color:purple;">Gebühr wie im Dump-Modus,</mark> <mark style="color:purple;background-color:purple;">mit Mitgliedschaft kostenlos.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-20-45.png" alt=""><figcaption><p>Alles verkaufen</p></figcaption></figure>

#### Einsammeln:

Der Einsammeln-Button neben dem jeweiligen Token zieht die Token aller Wallets in eine angegebene Wallet. <mark style="color:purple;background-color:purple;">Kostenlos.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-23-01.png" alt=""><figcaption><p>Guthaben einsammeln</p></figcaption></figure>

## FAQ

### F: Werden die Wallets beim Batch-Kauf/-Verkauf als Sandwicher oder Bot erkannt?

**A:** Nein. Sandwicher und Bots arbeiten mit Frontrunning und sind leicht zu erkennen; alle Trades des Market-Cap-Systems sind normale Transaktionen und werden nicht als Bot eingestuft.

### F: Bekommt die Plattform meine privaten Schlüssel?

**A:** Auf keinen Fall. Deine Schlüssel werden nicht auf der Plattform gespeichert; alles läuft im Frontend ab.

### F: Wie viele Wallets kann ich importieren?

**A:** Damit es stabil und flüssig bleibt, besser unter 100 Wallets auf einmal importieren.

### F: Überweisungsgebühren je Chain (mit Mitgliedschaft halbiert)?

**A:** Die Gebühren unterscheiden sich je Chain; maßgeblich ist die Angabe auf der Seite.

* Ethereum: 0,002 ETH
* BSC: 0,02 BNB
* Arbitrum: 0,002 ETH
* Base: 0,002 BSAE
* Polygon: 0 POL
* X Layer: 0,05 OKB
* Robinhood: 0,002 ETH

### F: Gebühren ohne Mitgliedschaft je Chain?

**A:** Auch hier unterscheiden sich die Chains; maßgeblich ist die Angabe auf der Seite.

* Ethereum: 0,00003 ETH
* BSC: 0,0001 BNB
* Arbitrum: 0,00003 ETH
* Base: 0,00003 BSAE
* Polygon: 0,2 POL
* X Layer: 0,001 OKB
* Robinhood: 0,00003 ETH

### F: Welche Fehler sind typisch?

* Gas vorhanden, aber zu wenig Basiswährung im Pool

<figure><img src="../.gitbook/assets/Snipaste_2025-11-24_10-08-38.png" alt=""><figcaption></figcaption></figure>

* Genug Basiswährung im Pool, aber zu wenig Gas

<figure><img src="../.gitbook/assets/Snipaste_2025-11-24_10-13-20.png" alt=""><figcaption></figcaption></figure>

* Weder Gas noch Basiswährung reichen

<figure><img src="../.gitbook/assets/Snipaste_2025-11-24_10-10-19.png" alt=""><figcaption></figcaption></figure>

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
