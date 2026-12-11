---
description: "Token auf Sui in einem Durchgang: Wallet verbinden, Daten eintragen, signieren."
---

# Token auf Sui erstellen

Das Sui-Token-Tool von GTokenTool braucht keinen Code: Wallet verbinden, Name und Symbol eintragen, Logo hochladen und mit einer Signatur ist der Token auf Sui. Name, Symbol und Dezimalstellen landen in den On-Chain-Metadaten und lassen sich nach der Ausgabe nicht mehr ändern; das Gesamtangebot bestimmt die Menge der ersten Prägung.

Die Plattformgebühr beträgt **10 SUI pro Vorgang**, Netzwerk-Gas kommt extra.

## Videotutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Vorbereitung

1. Sui Wallet installieren (heute Slush): [Sui Wallet installieren und nutzen](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Ohne diese Wallets geht es auch mit der OKX-Web3-Wallet.
3. Mindestens **11 SUI** in der Wallet: 10 SUI Gebühr plus Netzwerk-Gas; reicht das Guthaben nicht, scheitert die Ausgabe.
4. Auf dem Handy besser die OKX-Web3-Wallet nutzen, nicht TP Wallet – TP kann kein Logo übertragen.

## Schritte

### 1. Token-Seite öffnen und Wallet verbinden

Token erstellen: [https://sui.gtokentool.com/zh-CN/Token/createToken](https://sui.gtokentool.com/zh-CN/Token/createToken)

Prüfe oben rechts, dass das Netzwerk **Mainnet** ist, klicke auf „Wallet verbinden“ und bestätige im Wallet-Fenster. Nach dem Verbinden erscheint deine Adresse oben rechts.

<figure><img src="../.gitbook/assets/en-sui3-create-token-connect.png" alt="Oben rechts Wallet verbinden"><figcaption><p>Oben rechts Mainnet prüfen und auf „Wallet verbinden“ klicken</p></figcaption></figure>

### 2. Basisdaten eintragen

Im Bereich „Basisdaten“ füllst du vier Felder aus:

* **Token-Name:** maximal 32 Zeichen, nur englische Buchstaben, Ziffern und englische Satzzeichen.
* **Symbol:** höchstens 8 Zeichen, das erste Zeichen darf keine Ziffer sein.
* **Dezimalstellen:** empfohlen 9; bei 9 Dezimalstellen liegt die Obergrenze des Angebots bei 10.000.000.000.
* **Gesamtangebot:** nur ganze Zahlen; alles wird an die aktuell verbundene Wallet geprägt.

<figure><img src="../.gitbook/assets/en-sui3-create-token-base-info.png" alt="Basisdaten eintragen"><figcaption><p>Basisdaten: Name, Symbol, Dezimalstellen, Gesamtangebot</p></figcaption></figure>

### 3. Logo und Beschreibung hochladen (optional)

* **Token-Logo (Pflicht):** PNG / JPG / GIF / WebP; du kannst ein Bild hochladen oder einen Bildlink einfügen. Empfohlen ist ein quadratisches Bild (1000×1000).
* **Beschreibung (optional):** ein kurzer Text zum Projekt, maximal 320 Zeichen; er wird zusammen mit dem Logo in die Metadaten geschrieben.

### 4. Funktionsoptionen wählen

Die „Funktionsoptionen“ bestimmen, was der Vertrag on-chain kann. Nach der Ausgabe lässt sich nichts ergänzen – wähle bewusst:

* **Blacklist aktivieren:** Nach der Ausgabe kannst du Adressen unter „Token-Verwaltung → Sperren“ auf die Blacklist setzen.
* **Eigene Endung:** Die Endung wird Teil des Modulnamens im Vertrag und darf nur Kleinbuchstaben enthalten.

<figure><img src="../.gitbook/assets/en-sui3-create-token-features.png" alt="Funktionsoptionen"><figcaption><p>Funktionsoptionen: Blacklist, eigene Endung</p></figcaption></figure>

### 5. Ausgabe prüfen und signieren

Prüfe „Deployment-Gebühr: **10 SUI**“ (Netzwerk-Gas extra) und klicke auf „Ausgeben“; bestätige die Freigabe und die Zahlung in der Wallet:

<figure><img src="../.gitbook/assets/en-sui3-create-token-launch.png" alt="Ausgeben-Button und Gebühr"><figcaption><p>Ausgabebereich: Deployment-Gebühr 10 SUI</p></figcaption></figure>

Nach erfolgreichem Deployment findest du Transaktion und Token-Infos im [Sui-Explorer](https://suiscan.xyz/):

<figure><img src="../.gitbook/assets/en-sui4-suiscan-coin-page.png" alt=""><figcaption><p>Token-Seite in Suiscan</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-sui4-suiscan-token-info.png" alt="" width="497"><figcaption><p>Token-Infos in Suiscan</p></figcaption></figure>

## Ergebnis und Hinweise

* Die Seite zeigt den Transaktions-Hash und Suiscan findet die Transaktion – die Ausgabe war erfolgreich.
* Die Gebühr beträgt **10 SUI pro Vorgang**, Netzwerk-Gas extra; bei zu geringem Guthaben scheitert der Vorgang direkt.
* Name, Symbol, Dezimalstellen und Funktionsoptionen landen im Vertrag on-chain und lassen sich **nach der Ausgabe weder ändern noch ergänzen** – prüfe alles vor dem Absenden.
* Das Anfangsangebot wird komplett an die verbundene Wallet geprägt; danach kannst du unter „Token-Verwaltung“ nachprägen oder Metadaten ändern.
* Bei der ersten Ausgabe lohnt ein Test mit kleinen Werten, bevor du es ernst meinst.

## FAQ

### F: Kann ich Name, Symbol oder Gesamtangebot nach der Ausgabe ändern?

**A:** Name, Symbol und Dezimalstellen nicht; das Anfangsangebot steht bei der Ausgabe fest. Später kannst du über „Token-Verwaltung → Token prägen“ nachprägen, dafür brauchst du aber die Prägeberechtigung.

### F: Warum ist ein Logo Pflicht?

**A:** Das Logo wird mit den Metadaten on-chain geschrieben; Wallets und Block-Explorer lesen es für das Token-Symbol. Bleibt es leer, scheitert die Ausgabe.

### F: Wozu Blacklist und eigene Endung?

**A:** Die Blacklist gibt dem Token die Möglichkeit, Adressen zu sperren – nach der Ausgabe über „Token-Verwaltung → Sperren“. Die eigene Endung landet im Modulnamen und erleichtert die Erkennung im Explorer. Beides lässt sich nach der Ausgabe nicht ergänzen.

### F: Was kostet das Erstellen eines Tokens?

**A:** Aktuell **10 SUI pro Vorgang**, dazu Netzwerk-Gas; maßgeblich ist die „Deployment-Gebühr“ auf der Seite.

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
