---
description: FOUR.MEME-Token aus dem Innenpool über mehrere Adressen gleichzeitig verkaufen – Menge pro Adresse, alles in einem Block gebündelt
---

# FOUR: Ein-Klick-Verkauf

Der **Ein-Klick-Verkauf von GTokenTool** verkauft Token aus mehreren Wallets im selben Paket: Menge pro Wallet, Freigaben, Verkäufe und Servicegebühr werden gemeinsam eingereicht und landen möglichst im selben Block. Dieses Beispiel behandelt Token im FOUR.MEME-Innenpool; für Token, die bereits zu PancakeSwap migriert sind, nimm [PancakeSwap V2: Ein-Klick-Verkauf](pancakeswap-v2-sell.md) oder [PancakeSwap V3: Ein-Klick-Verkauf](pancakeswap-v3-sell.md).

## Vorbereitung

1. Ein Rechner oder ein Handy.
2. Eine BSC-Wallet ([MetaMask-Wallet installieren](../fu-zhu-xin-xi/metamask-installation.md)).
3. Die Adresse des FOUR.MEME-Tokens, das noch im Innenpool gehandelt wird.
4. Die privaten Schlüssel der Wallets mit den Token und je etwas BNB für Gas.

## Schritte

### 1. Seite öffnen und Netzwerk prüfen

Öffne `https://www.gtokentool.com/FourSell?chainId=56` und prüfe, dass oben rechts **BNB Chain** steht.

Diese Seite **braucht keine Wallet-Verbindung**: Die Wallets kommen per Schlüssel-Import oder direktes Erzeugen dazu, der Schlüssel bleibt auf deinem Rechner.

<figure><img src="../.gitbook/assets/kunbang-sell-00-empty.png" alt=""><figcaption><p>Seite für den Ein-Klick-Verkauf: oben rechts BNB Chain prüfen</p></figcaption></figure>

### 2. Token-Adresse eintragen und FOUR.MEME wählen

Trage unter „Token-Adresse“ die Contract-Adresse des Tokens ein. Nach dem Auslesen zeigt die Seite **Name, Kürzel und Dezimalstellen** – so siehst du, ob es wirklich dein Token ist.

Klicke dann unter „DEX-Auswahl“ auf **FOUR.MEME**. Die Seite prüft, ob es auf FOUR.MEME noch einen aktiven Innenpool gibt; erst bei „Pool für diesen Token auf FOUR.MEME gefunden“ ist die Route nutzbar.

Kommt „Dieser Token ist bereits von FOUR.MEME graduiert“, ist der Innenpool geschlossen – wähle dann **SWAP(V2)** oder **SWAP(V3)**.

<figure><img src="../.gitbook/assets/kunbang-four-sell-01.png" alt=""><figcaption><p>Token-Adresse eintragen, FOUR.MEME wählen und Pool-Verfügbarkeit prüfen</p></figcaption></figure>

### 3. Slippage setzen

„Slippage“ steht standardmäßig auf 10 % und bestimmt den Mindestumsatz pro Wallet: Der Kurs wird um diesen Prozentsatz reduziert und als Untergrenze genommen; darunter kommt kein Trade zustande.

Meme-Token schwanken stark, zu wenig Slippage scheitert leicht. Ziehe sie aber nicht bis fast 100 %, nur um den Trade durchzubekommen – sonst füllst du zu schlechten Kursen.

### 4. Wallets importieren oder erzeugen

Klicke auf „Wallet erzeugen“ oder „Wallet importieren“, um die Wallet-Verwaltung zu öffnen.

* **Wallet erzeugen**: Anzahl eingeben und „Erzeugen“ klicken; die neuen Wallets werden verschlüsselt im lokalen Browser gespeichert. Exportiere sofort die privaten Schlüssel – nach Cache-Löschung, Gerätewechsel oder Neuinstallation sind sie weg.
* **Wallet importieren**: jeden Schlüssel in eine Zeile im Feld „Privaten Schlüssel importieren“ einfügen.

Schließe danach den Dialog – die Wallets erscheinen in der Tabelle. Jedes Wallet braucht etwas BNB für Gas, mindestens 0,001 BNB.

<figure><img src="../.gitbook/assets/kunbang-four-sell-02.png" alt=""><figcaption><p>Wallet-Verwaltung: Schlüssel importieren oder direkt neue Wallets erzeugen</p></figcaption></figure>

### 5. Verkaufsmenge Zeile für Zeile eintragen

In der Spalte „Verkaufsmenge (Kürzel)“ trägst du pro Wallet die Menge ein.

* Bei gleicher Menge: einen Wert unter „Einheitliche Verkaufsmenge“ eintragen und „Auf alle anwenden“ klicken.
* Alles verkaufen: „Max“ in der Zeile nutzt das aktuelle Token-Guthaben.
* Jede Zeile muss gefüllt sein; leere Zeilen werden mit dem Wallet-Namen gemeldet.

Die „Verkaufssumme“ über der Tabelle summiert alle Wallets – prüfe, ob die Gesamtmenge stimmt.

<figure><img src="../.gitbook/assets/kunbang-four-sell-03.png" alt=""><figcaption><p>Drei Wallets mit eigener Verkaufsmenge, Servicegebühr gestaffelt summiert</p></figcaption></figure>

### 6. „Ein-Klick-Verkauf“ klicken

Nach dem Klick führt die Seite der Reihe nach aus:

1. **Kurse holen**: den aktuellen Kurs je Wallet-Menge als Mindestumsatz lesen;
2. **Nonces holen**: die nächste Nonce je Wallet;
3. **Paket simulieren**: vorab durchrechnen – scheitert eine Transaktion, stoppt der Ablauf ohne Kosten;
4. **Lokal signieren**: jede Transaktion auf deinem Rechner signieren;
5. **Bundle senden / auf Block warten**: das Paket an den Bundle-Node geben und auf die Aufnahme warten.

Bei Erfolg wechselt der „Status“ auf **Auf der Chain**; darunter steht jede Transaktion des Pakets (Freigabe und Verkauf je Wallet plus die Servicegebühr von Wallet 1), jeder Hash lässt sich über „Block-Explorer“ öffnen.

<figure><img src="../.gitbook/assets/kunbang-four-sell-04.png" alt=""><figcaption><p>Verkauft: Freigaben, Verkäufe und Servicegebühr sind im Block</p></figcaption></figure>

## Ergebnis und Hinweise

* Verkäufe über viele Adressen im selben Block dämpfen den Kursimpact – garantieren aber keinen Höchstpreis.
* Servicegebühr 0,008 BNB/Adresse (≤10), ab der elften alle 0,005 BNB/Adresse, zentral von Wallet 1 bezahlt; jedes Wallet behält etwa 0,001 BNB Gas.
* Scheitert die Simulation, wird nichts gesendet und keine Servicegebühr fällig; behebe zuerst Guthaben, Freigabe oder Kursproblem wie auf der Seite genannt.
* FOUR-Innenpool-Token laufen über die FOUR-Seite; nach der Migration zu PancakeSwap V2/V3 über die passende V2/V3-Seite.
* Der Schlüssel signiert nur lokal; nutze eigene, frische Wallets und tausche sie nach dem Verkauf aus.

## FAQ

### F: Muss ich zuerst die Wallet verbinden?

**A:** Nein. Der Ein-Klick-Verkauf nutzt importierte private Schlüssel (oder lokal erzeugte Wallets) und braucht keine Browser-Wallet-Verbindung.

### F: Warum steht in der Ergebnisliste eine Freigabe-Transaktion?

**A:** Hat ein Wallet den Token noch nicht für den Verkaufsvertrag freigegeben, sendet das System zuerst eine Freigabe und dann den Verkauf. Beides erscheint im Ergebnis – das ist normal.

### F: Wie wird die Servicegebühr berechnet?

**A:** Bis 10 Adressen 0,008 BNB/Adresse, ab der elften alle zu 0,005 BNB/Adresse, zentral von Wallet 1 bezahlt. Jedes Wallet braucht zusätzlich rund 0,001 BNB Gas.

### F: Ist der private Schlüssel sicher?

**A:** Er signiert nur lokal im Browser und wird nicht an einen Server geschickt. Trotzdem: eigene, frische Wallets nutzen, nach dem Verkauf austauschen und nie ein Wallet mit langfristigen Assets verwenden.

### F: Was tun bei „Kurs nicht lesbar“?

**A:** Prüfe zuerst den DEX: FOUR-Token im Innenpool brauchen **FOUR.MEME**, graduierte Token **SWAP(V2)/(V3)**. Stimmt der DEX, ist meist der Pool zu dünn oder der Node liefert gerade nichts – später erneut versuchen.

### F: Wie viele Wallets gehen maximal?

**A:** Maximal 46 Wallets. Je mehr, desto mehr Transaktionen im Paket – teste zuerst mit einer kleinen Runde.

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
