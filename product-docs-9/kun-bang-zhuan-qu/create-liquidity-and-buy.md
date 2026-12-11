---
description: "Beim Anlegen eines PancakeSwap-V2-Pools direkt mit mehreren Wallets erstkaufen: Pool und Käufe landen im selben Block."
---

# Pool erstellen und gleichzeitig kaufen (nur BNB)

Ein frisch ausgegebener Token hat keinen Preis, weil es noch kein Handelspaar gibt – der Preis existiert nur im Liquiditätspool. **Pool erstellen und gleichzeitig kaufen** bündelt „V2-Pool anlegen“ und „Erstkauf über mehrere Wallets“ zu einem Paket: Die Pool-Transaktion und die Käufe der Wallets landen möglichst im selben Block, sodass Bots kaum Zeit zum Vordrängeln bleibt.

Der gesamte Ablauf braucht **keine verbundene Browser-Wallet**: Pool-Erstellung und Plattformgebühr laufen über den privaten Schlüssel des eingetragenen Erstell-Wallets, die Kauf-Wallets kommen per Schlüssel-Import oder Generierung dazu. Signiert wird ausschließlich lokal.

## Vorbereitung

1. Ein Rechner oder ein Handy.
2. Eine BSC-Wallet ([MetaMask-Wallet installieren](../fu-zhu-xin-xi/metamask-installation.md)).
3. Privater Schlüssel des Erstell-Wallets: legt den Pool an und zahlt Plattformgebühr und Gas.
4. Adressen und Mengen von TokenA (Rechenwährung) und TokenB (Projekt-Token).
5. Private Schlüssel der Kauf-Wallets und jeweils der Kaufbetrag.
6. Servicegebühr 0,005 BNB/Adresse, zentral vom Erstell-Wallet bezahlt; jedes Kauf-Wallet behält zusätzlich etwa 0,001 BNB für Gas.

## Schritte

### 1. Seite öffnen und Netzwerk prüfen

Öffne [https://www.gtokentool.com/createLiquidityAndBuy?chainId=56](https://www.gtokentool.com/createLiquidityAndBuy?chainId=56) und prüfe, dass oben rechts **BNB Chain** steht.

Die Seite braucht keine Wallet-Verbindung; das Pool-Wallet kommt in Schritt 2 per privatem Schlüssel.

<figure><img src="../.gitbook/assets/en-bz-liqbuy-page.png" alt=""><figcaption><p>Pool erstellen und gleichzeitig kaufen: Pool und Ersteinkäufe mehrerer Wallets im selben Block</p></figcaption></figure>

### 2. Privaten Schlüssel des Erstell-Wallets eingeben

Trage unter „Privater Schlüssel des Liquiditäts-Wallets“ den Schlüssel ein (64 Hex-Zeichen, mit 0x möglich).

Darunter erscheinen die zugehörige **Wallet-Adresse** und das **BNB-Guthaben**. Pool-Erstellung, Plattformgebühr und der eigene Kauf des Erstell-Wallets laufen aus diesem Guthaben – es muss reichen.

{% hint style="danger" %}
Nutze ein frisches Wallet nur für diesen Pool, kein Wallet mit langfristigen Assets; der Schlüssel wird ausschließlich lokal zum Signieren genutzt, nicht hochgeladen und nicht gespeichert.
{% endhint %}

<figure><img src="../.gitbook/assets/en-bz-liqbuy-creator-key.png" alt=""><figcaption><p>Privaten Schlüssel eingeben, die Seite zeigt Adresse und BNB-Guthaben</p></figcaption></figure>

### 3. Liquiditätsparameter eintragen

* **TokenA**: Rechenwährung, standardmäßig WBNB; gängige Währungen aus dem Dropdown oder direkt eine ERC-20-Contract-Adresse.
* **TokenA-Menge**: wie viel Rechenwährung in den Pool geht.
* **TokenB-Adresse**: die Contract-Adresse deines Tokens.
* **TokenB-Menge**: wie viele Projekt-Token in den Pool gehen.

Beide Mengen bestimmen den Startpreis: `TokenA-Menge ÷ TokenB-Menge` ist der Eröffnungskurs. Danach zeigt die Seite Kürzel, Dezimalstellen und Wallet-Guthaben.

<figure><img src="../.gitbook/assets/en-bz-liqbuy-liquidity-params.png" alt=""><figcaption><p>Adressen und Mengen von TokenA / TokenB eintragen</p></figcaption></figure>

### 4. Handelsschalter setzen (optional)

Hat der TokenB-Vertrag eine parameterlose Methode wie `openTrading`, kannst du „Handelsschalter“ aktivieren und den Methodennamen eintragen. Nach dem Anlegen des Pools wird sie aufgerufen – du musst den Handel also nicht manuell freischalten.

Bist du unsicher, ob TokenB diese Methode hat, lass den Haken weg.

<figure><img src="../.gitbook/assets/en-bz-liqbuy-trading-switch.png" alt=""><figcaption><p>Handelsschalter: ruft nach der Pool-Erstellung die parameterlose Methode von TokenB auf</p></figcaption></figure>

### 5. Kauf-Wallets importieren oder erzeugen

Klicke im Bereich „Kaufparameter · Toolbox“ auf „Wallet erzeugen“ oder „Wallet importieren“:

* Der Kaufbetrag jedes Wallets wird direkt in der Spalte „Kaufbetrag“ eingetragen – jede Zeile muss gefüllt sein;
* bei gleichen Beträgen hilft „Einheitlicher Kaufbetrag“ + „Auf alle anwenden“;
* jedes Wallet behält etwa 0,001 BNB für Gas;
* Servicegebühr und Pool-Kosten zahlt das Erstell-Wallet oben; die Wallets in der Tabelle zahlen nur ihren eigenen Kauf und ihr Gas.

<figure><img src="../.gitbook/assets/en-bz-liqbuy-buy-wallets.png" alt=""><figcaption><p>3 Kauf-Wallets erzeugen und die Kaufbeträge Zeile für Zeile eintragen</p></figcaption></figure>

### 6. „Bestätigen“ klicken

Prüfe „Servicegebühr gesamt“ (0,005 BNB/Adresse) und die Summe der Käufe und klicke dann auf „Bestätigen“.

Die Seite simuliert zuerst das komplette Paket; scheitert eine Transaktion, stoppt sie und es kostet nichts. Läuft die Simulation durch, wird lokal signiert und gesendet:

1. Plattform-Servicegebühr;
2. Freigabe von TokenB (falls nötig);
3. V2-Liquiditätspool anlegen;
4. Erstkauf je Wallet.

Bei Erfolg steht im „Status“ **Auf der Chain**, darunter jede Transaktion des Pakets (bei 3 Wallets insgesamt 6) – der Hash lässt sich über „Block-Explorer“ öffnen.

<figure><img src="../.gitbook/assets/en-bz-liqbuy-on-chain.png" alt=""><figcaption><p>Pool und Käufe erfolgreich: Plattformgebühr, Pool und Käufe im selben Block</p></figcaption></figure>

## Ergebnis und Hinweise

* Pool-Erstellung und Ersteinkäufe landen möglichst im selben Block und sichern dir einen frühen Einstieg – das verkleinert den Zeitvorsprung anderer, garantiert aber keinen Tiefstpreis.
* Servicegebühr 0,005 BNB/Adresse, zentral vom Erstell-Wallet bezahlt; jedes Kauf-Wallet behält eigenes Gas.
* Vor dem Anlegen wird das ganze Paket simuliert; scheitert eine Transaktion, stoppt der Ablauf ohne Kosten. Erst danach wird gesendet.
* Der private Schlüssel signiert nur lokal, nichts geht an einen Server. Nimm frische Wallets und tausche sie danach aus.
* Die Seite unterstützt BNB Chain Mainnet und Testnetz; im Testnetz gibt es aber kein echtes Same-Block-Bundling – für den Ernstfall zählt das Mainnet.

## FAQ

### F: Warum scheitert „Pool erstellen und gleichzeitig kaufen“?

**A:** Meist reicht das BNB im Erstell-Wallet nicht für Gebühr, Pool und Gas, oder einem Kauf-Wallet fehlt BNB. Die Seite nennt die Transaktion, die nicht durchging; in der Simulation kostet das nichts.

### F: Wie wird die Servicegebühr berechnet?

**A:** 0,005 BNB pro Adresse, zentral vom Erstell-Wallet bezahlt; Gas für den Pool und die Kauf-Wallets kommt separat. Maximal 46 Wallets.

### F: Gibt es ein festes Verhältnis für die Pool-Mengen?

**A:** Keine Vorgabe. `TokenA-Menge ÷ TokenB-Menge` ergibt den Startpreis – richte dich nach deinem Token-Modell und dem geplanten Eröffnungskurs.

### F: Muss ich den Handelsschalter ausfüllen?

**A:** Nur wenn der TokenB-Vertrag eine parameterlose Methode zum Freischalten des Handels hat; sonst leer lassen – Pool und Käufe laufen trotzdem.

### F: Unterstützt die Seite das Testnetz?

**A:** Ja, Mainnet und Testnetz von BNB Chain; für den Ernstfall zählt das Mainnet, weil es im Testnetz kein echtes Same-Block-Bundling gibt und das Verhalten abweichen kann.

### F: Ist der private Schlüssel sicher?

**A:** Er signiert nur lokal und wird nicht an einen Server geschickt. Nutze ein eigenes, frisches Wallet und tausche es nach der Pool-Erstellung aus.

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
