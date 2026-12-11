---
description: Ablauf der Token-Erstellung auf TON im Überblick
---

# Token auf TON erstellen

Das **One-Click-Token-Tool für TON** ist ein schneller Weg für Projektteams und Entwickler, individuelle Token auf TON auszugeben. Es punktet mit **keinem Code-Aufwand, sofortiger Bestätigung on-chain sowie hoher Sicherheit und Konformität** und erlaubt eigene Token-Parameter mit Deployment per Klick.

Auf der GTokenTool-TON-Seite trägst du Name, Kürzel, Dezimalstellen, Anfangsprägung, Beschreibung und Logo ein, verbindest deine Wallet und signierst das Deployment – schon ist dein Jetton-Token auf TON ausgegeben, ganz ohne Programmieren.

## Videotutorial

{% embed url="https://youtu.be/O-lJQJFjF0A" %}

## Vorbereitung

1. Tonkeeper-Wallet ([Tonkeeper installieren](https://docs.gtokentool.com/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)).
2. Die Plattformgebühr beträgt **5 TON**; das Gas on-chain kommt extra, maßgeblich ist der Betrag auf der Bestätigungsseite der Wallet. Halte also 5 TON für die Gebühr und etwas Gas bereit.
3. Token-Logo: Bild bis 1 MB, empfohlen ein PNG mit 256×256 und transparentem Hintergrund; alternativ kannst du einen Bildlink verwenden.
4. Token-Daten: vollständiger Name, Kürzel, Dezimalstellen (Standard 9), Anfangsprägung und Beschreibung (optional).
5. Standard ist das TON-Mainnet; fürs Testnet hängst du `?testnet` an die URL.

## Schritte

### 1. Wallet verbinden

Öffne die Token-Seite [https://ton.gtokentool.com/create](https://ton.gtokentool.com/create) und klicke oben rechts auf „Wallet verbinden“.

Wähle im Fenster **Wallets** und dann **Tonkeeper**; bestätige die Verbindung anschließend in der Wallet.

<figure><img src="../.gitbook/assets/en-ton2-connect-wallet.png" alt=""><figcaption><p>Oben rechts auf „Wallet verbinden“ klicken</p></figcaption></figure>

### 2. Token-Daten eintragen

**Logo:** Klicke auf „Bild hochladen“ und wähle eine lokale Datei (maximal 1 MB), oder füge einen Bildlink direkt ins Feld ein. Empfohlen ist ein PNG mit 256×256 und transparentem Hintergrund.

**Token-Name:** der Name des Tokens, zum Beispiel `GToken Beispiel`, Leerzeichen erlaubt, meist 1–3 Wörter.

**Kürzel:** das Symbol, das im Wallet-Guthaben erscheint, zum Beispiel `GTD`, meist 3–5 Großbuchstaben.

**Dezimalstellen:** Anzahl der Nachkommastellen, Standard 9 – das ist auch der TON-Standard.

**Anfangsprägung:** die Menge, die beim Deployment einmalig geprägt und an die erstellende Wallet gesendet wird; Nachkommastellen sind erlaubt.

**Beschreibung:** optional, ein Satz zum Projekt.

<figure><img src="../.gitbook/assets/en-ton2-create-form.png" alt=""><figcaption><p>Token-Daten eintragen</p></figcaption></figure>

### 3. Kosten prüfen und deployen

Unten auf der Seite listet „Kostenaufstellung“ die Plattformgebühr von **5 TON**; das Gas on-chain richtet sich nach dem Betrag auf der Bestätigungsseite der Wallet.

Stimmen die Angaben, klicke auf „Deployen“, bestätige die Transaktion in Tonkeeper und bezahle die Gebühr; danach heißt es warten, bis die Transaktion on-chain ist. (Der Titel des Wallet-Fensters kann „Keeper“ lauten – das ist dieselbe Wallet. Ohne verbundene Wallet heißt der Button „Wallet verbinden“ und wird erst nach dem Verbinden zu „Deployen“.)

<figure><img src="../.gitbook/assets/en-ton3-create-deploy.png" alt=""><figcaption><p>Transaktion in der Wallet bestätigen</p></figcaption></figure>

### 4. Nach dem Deployment

Nach erfolgreichem Deployment öffnet sich automatisch die Token-Detailseite; dort siehst du Vertragsadresse, Holder und Token-Daten.

* Nachprägen, Name/Kürzel/Beschreibung ändern oder die Admin-Rechte abgeben: unter „Token verwalten“.
* Neue Token erscheinen nicht automatisch in der Asset-Liste von Tonkeeper; du kannst sie in den „Token-Einstellungen“ der Wallet manuell einblenden.

## Ergebnis und Hinweise

* Die Seite springt auf die Token-Detailseite und die Vertragsadresse ist im TON-Block-Explorer auffindbar – das Deployment ist abgeschlossen.
* Plattformgebühr 5 TON, Gas on-chain extra; der genaue Betrag steht auf der Bestätigungsseite der Wallet.
* Die erstellende Wallet ist Token-Admin und kann Name, Kürzel, Beschreibung und Logo ändern sowie nachprägen. Wenn du nichts mehr ändern willst, kannst du die Admin-Rechte abgeben (Plattformgebühr 2 TON, Gas extra, nicht rückgängig zu machen).

## FAQ

### F: Was bedeutet der Fehler 503?

**A:** Die Netzwerkverbindung ist instabil – Seite neu laden und erneut versuchen.

### F: Warum sehe ich den Token nicht in Tonkeeper?

**A:** Prüfe zuerst die Wallet-Adresse: TON-Adressen gibt es in mehreren Varianten, wechsle zu der Adresse, mit der du tatsächlich erstellt hast. Schau dann in den „Token-Einstellungen“ der Wallet nach, ob der Token eingeblendet ist.

### F: Wie viel TON brauche ich zum Erstellen?

**A:** 5 TON Plattformgebühr, Gas on-chain extra. Halte 5 TON für die Gebühr und etwas Gas bereit.

### F: Gibt es Zeichenlimits für Name und Kürzel?

**A:** Halte dich an die Hinweise auf der Seite: Name meist 1–3 Wörter, Kürzel meist 3–5 Großbuchstaben.

### F: Kann ich Token-Daten nach dem Deployment ändern?

**A:** Ja. Die erstellende Wallet ist Token-Admin und kann unter „Token verwalten“ Name, Kürzel, Beschreibung und Logo ändern sowie nachprägen. Wenn du nichts mehr ändern willst, kannst du die Admin-Rechte abgeben (Plattformgebühr 2 TON, Gas extra, nicht rückgängig zu machen).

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
