---
description: Bei Four.meme einen Token erstellen und gleichzeitig mit mehreren Wallets im selben Block erstkaufen – mit Logo-Upload, eigener Steuer und Kaufbetrag pro Wallet.
---

# FOUR: Token erstellen und im Bundle kaufen

Der **Four-Bereich von GTokenTool** bündelt „Four.meme-Token anlegen“ und „Erstkauf über mehrere Wallets“ in ein Paket: Die Erstellung und die Käufe der Wallets landen möglichst im selben Block, sodass das Zeitfenster für Front-Running zwischen Ausgabe und Erstkauf klein bleibt.

Der Ablauf braucht **keine verbundene Browser-Wallet**: Zahlung und Erstellung laufen über die Wallets, die du auf der Seite importierst oder erzeugst; signiert wird nur lokal.

## Videotutorial

{% embed url="https://youtu.be/Z6dwlMSAwb0?si=6PkKVAq0GoyS4xI9" %}

## Vorbereitung

1. Ein Rechner oder ein Handy.
2. Eine BSC-Wallet ([MetaMask-Wallet installieren](../fu-zhu-xin-xi/metamask-installation.md)).
3. Mehrere **frische** Wallet-Adressen: mindestens 1 (für Erstellung und Zahlung); für Erstkäufe über mehrere Wallets entsprechend mehr.
4. Wallet 1 braucht genug BNB: Servicegebühr + Erstellungsgebühr + Gas; die übrigen behalten je etwa 0,001 BNB Gas.
5. Der Kaufbetrag je Wallet (BNB oder die gewählte Pool-Währung).

{% hint style="info" %}
Token-Namen, Adressen und Guthaben in den Screenshots dienen nur als Beispiel – ersetze sie durch deine eigenen Token und Wallets.
{% endhint %}

## Schritte

### 1. Four-Bereich öffnen und Netzwerk prüfen

Öffne `https://www.gtokentool.com/bundle` und prüfe, dass oben rechts **BNB Chain** steht.

Der Four-Bereich läuft nur im BNB Chain Mainnet; erscheint oben der Hinweis „nur BNB Chain“, wechsle zuerst das Netzwerk.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-01.png" alt=""><figcaption><p>Four-Bereich: Four.meme-Token anlegen und mit mehreren Wallets im selben Block erstkaufen</p></figcaption></figure>

### 2. Token-Daten eintragen und Logo hochladen

Trage unter „Token-Informationen“ ein:

* **Logo-URL**: den `static.four.meme`-Bildlink, den du nach dem Upload bei Four.meme erhältst – siehe [FOURMEME: Logo hochladen](fourmeme-upload-logo.md). Unterstützt JPG / PNG / GIF / SVG, idealerweise unter 1 MB.
* **Token-Name**: zum Beispiel `Four Demo`.
* **Token-Kürzel**: zum Beispiel `FOURDEMO`.
* **Beschreibung**: ein Satz zum Token.
* **Website / X / Telegram**: optional; wenn angegeben, fließen sie in die Erstellungsparameter ein.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-02.png" alt=""><figcaption><p>Token-Daten, Logo-Upload und optional die Social-Links</p></figcaption></figure>

### 3. Pool-Währung wählen

„Pool-Währung“ ist standardmäßig **BNB** – damit kaufst du direkt mit BNB. Alternativ wählst du im Dropdown USDT, USD1, BUSD, U, DOGE, FIST oder fügst eine Contract-Adresse ein.

Rechts siehst du Gesamtvolumen der Runde, erste Stufe und Preisstaffel des Pools; die Werte unterscheiden sich je Pool – maßgeblich ist die Anzeige.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-03.png" alt=""><figcaption><p>Pool-Währung wählen, rechts Gesamtvolumen und Preisstaffel</p></figcaption></figure>

### 4. Steuer einstellen (optional)

Ohne Steuer ist es ein Standard-Token, Käufe und Verkäufe bleiben steuerfrei. Brauchst du einen Token mit Steuer, aktiviere „Steuer aktivieren“ und trage ein:

* **Kaufsteuer / Verkaufssteuer**: 1 %–10 %.
* **Verwendung der Steuer**: Wallet (Marketing/Spende), Burn, Dividende, Rückfluss (Liquidität) – **die Summe muss genau 100 % ergeben**.
* **Empfängeradresse für den Wallet-Anteil**: Pflicht, sobald der Wallet-Anteil nicht 0 ist.
* **Mindestbestand für Dividenden**: nur wer mehr als diese Menge hält, bekommt Dividenden; mindestens 10000 Stück.

Die Seite zeigt laufend „Summe aktuell x %“; absenden lässt sich nur bei genau 100 %.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-04.png" alt=""><figcaption><p>Nach Aktivierung der Steuer müssen die vier Anteile zusammen 100 % ergeben</p></figcaption></figure>

### 5. Wallets importieren oder erzeugen

Klicke unter „Batch-Wallets“ auf „Wallet erzeugen“ oder „Wallet importieren“:

* **Wallet erzeugen**: Anzahl eingeben und „Erzeugen“ klicken; die Wallets werden verschlüsselt im lokalen Browser gespeichert. Exportiere die privaten Schlüssel sofort als Backup.
* **Wallet importieren**: jeden Schlüssel in eine eigene Zeile einfügen.

Hinweise:

* Verwende für alle Wallets **frische Adressen**;
* Wallet 1 erstellt den Token und zahlt alle Servicegebühren – das Guthaben muss reichen;
* jedes Wallet behält etwa 0,001 BNB für Gas;
* der Schlüssel signiert nur lokal, wird nicht hochgeladen und nicht gespeichert; tausche die Wallets nach der Nutzung aus.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-05a.png" alt=""><figcaption><p>Wallet-Verwaltung: Schlüssel importieren oder direkt neue Wallets erzeugen</p></figcaption></figure>

### 6. Kaufbetrag je Wallet festlegen

Trage in der Spalte „Kaufbetrag (BNB)“ Zeile für Zeile ein. Bei gleichen Beträgen hilft „Einheitlicher Kaufbetrag“ + „Auf alle anwenden“; für den vollen Betrag klickst du in der Zeile auf „Max“.

Die Seite summiert „Kaufsumme“ und Servicegebühr. Bei 3 Wallets sind es **5 Transaktionen**: Erstellung + Servicegebühr + 3 Käufe.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-05.png" alt=""><figcaption><p>3 Wallets erzeugen und die Kaufbeträge Zeile für Zeile eintragen</p></figcaption></figure>

### 7. „Erstellen und erstkaufen“ klicken

Prüfe Servicegebühr und Kaufsumme und klicke dann auf „Erstellen und erstkaufen“. Die Seite führt der Reihe nach aus:

1. Anmeldung an der Four-Schnittstelle signieren;
2. Logo hochladen (bei lokalem Bild);
3. Erstellungsparameter vorbereiten;
4. die Token-Adresse berechnen, die bei dieser Erstellung entsteht;
5. das gesamte Paket simulieren: scheitert eine Transaktion, stoppt der Ablauf ohne Kosten;
6. lokal signieren und die Transaktionen senden.

Danach zeigt die Seite die **Contract-Adresse des Tokens**; du kannst sie kopieren oder über „Zum Marktkapitalisierungs-Bot“ mit dieser Adresse weiterarbeiten.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-06.png" alt=""><figcaption><p>Servicegebühr und Kaufsumme prüfen, dann erstellen und erstkaufen</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bz-four-create-created.png" alt=""><figcaption><p>Erstellt: Token-Adresse und abgeschlossene Schritte</p></figcaption></figure>

## Ergebnis und Hinweise

* Erstellung, Servicegebühr und Erstkäufe der Wallets landen möglichst im selben Block; die Bestätigung dauert meist 1–2 Minuten, einen Tiefstpreis garantiert das nicht.
* Servicegebühr gestaffelt: ≤10 Wallets 0,03 BNB/Adresse, >10 Wallets 0,005 BNB/Adresse, zentral von Wallet 1 bezahlt; Erstellungsgebühr, Kaufbeträge und Gas der Wallets kommen separat.
* Scheitert eine Transaktion in der Simulation, stoppt der Ablauf ohne Kosten; speichere nach Erfolg die angezeigte Token-Contract-Adresse.
* Bei Token mit Steuer müssen die vier Anteile zusammen 100 % ergeben; nach der Erstellung ist das kaum noch änderbar – prüfe vor dem Absenden.
* Der Schlüssel signiert nur lokal; nutze frische Wallets und tausche sie nach der Erstellung aus.

## FAQ

### F: Was kostet die Funktion?

**A:** Gestaffelt: bis 10 Adressen **0,03 BNB/Adresse**, ab der elften alle zu **0,005 BNB/Adresse**, zentral von Wallet 1 bezahlt. Erstellungsgebühr, Kaufbeträge und Gas der Wallets kommen separat dazu.

### F: Wie viel BNB muss ich vorbereiten?

**A:** Wallet 1 deckt „alle Servicegebühren + Erstellungsgebühr + eigenen Kaufbetrag + Gas“; die übrigen brauchen je „Kaufbetrag + etwa 0,001 BNB Gas“. „Servicegebühr gesamt“ und „Kaufsumme“ auf der Seite kannst du direkt gegenrechnen.

### F: Warum erscheint „Simulation fehlgeschlagen“?

**A:** Meist fehlt BNB in einem Wallet, die Reserve der Pool-Währung reicht nicht oder die Steueranteile ergeben nicht 100 %. Die Seite nennt die Transaktion, die nicht durchging; korrigiere das und starte neu – die Simulation kostet nichts.

### F: Wo sehe ich den Token nach der Erstellung?

**A:** Die Seite zeigt die Contract-Adresse; kopiere sie nach Four.meme oder in den Block-Explorer. Erreicht die Bonding Curve von Four.meme 100 %, migriert der Token zu PancakeSwap – die genauen Regeln legt Four.meme fest.

### F: Standard-Token oder Token mit Steuer?

**A:** Ohne Handelssteuer lässt du „Steuer aktivieren“ aus; aktiviere sie nur, wenn du Marketing, Dividende, Burn oder Rückfluss brauchst. Die vier Steueranteile müssen zusammen 100 % ergeben.

### F: Ist der private Schlüssel sicher?

**A:** Er signiert nur lokal im Browser und wird nicht an einen Server geschickt. Nutze eigene, frische Wallets, tausche sie nach der Erstellung aus und arbeite nie mit einem Wallet, in dem du langfristig Assets hältst.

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
