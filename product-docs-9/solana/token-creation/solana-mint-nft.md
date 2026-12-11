---
description: "Schritt für Schritt ein NFT auf Solana anlegen: Wallet verbinden, Bild hochladen, Angaben machen, Rechte setzen, bestätigen."
hidden: true
---

# NFT auf Solana erstellen (Schritt für Schritt)

Diese Anleitung folgt der Reihenfolge der Erstellungsseite und zeigt, wie du mit GTokenTool ein NFT auf Solana anlegst: Wallet verbinden, NFT-Modus wählen, Bild hochladen, Angaben machen, Rechte setzen und zum Schluss bestätigen. Zu jedem Schritt gibt es einen Screenshot – ideal, wenn du zum ersten Mal dabei bist.

Es ist dieselbe Funktion wie in [NFT auf Solana erstellen](mint-nft.md), dort gibt es zusätzlich ein Video.

## Vorbereitung

1. Ein Solana-Wallet ([Phantom-Wallet installieren](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. Die Servicegebühr der Plattform beträgt 0,05 SOL. Mit Kontenmiete, Netzwerkgebühr und Kleinigkeiten obendrauf brauchst du im Wallet mehr als 0,05 SOL. Maßgeblich ist, was die Seite vor dem Absenden anzeigt.
3. VPN oder Beschleuniger bereithalten, damit die Verbindung stabil bleibt.
4. Das NFT-Bild (wird als Logo hochgeladen) und die zugehörigen Angaben.
5. Auf dem Handy mit Phantom oder OKX Web3 Wallet arbeiten, nicht mit TP Wallet: Damit lässt sich kein Logo hochladen.

## Schritte

### 1. Phantom-Wallet verbinden

Öffne die Token-Erstellungsseite: [https://sol.gtokentool.com/zh-CN/Token/createToken](https://sol.gtokentool.com/zh-CN/Token/createToken), klicke auf „Wallet verbinden“ und wähle als Netzwerk **Main** (Mainnet). Der Screenshot zeigt das Testnet – für echte NFT bitte **Main** wählen.

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-36-13.png" alt=""><figcaption><p>Wallet verbinden und Netzwerk wählen</p></figcaption></figure>

Nach dem Klick auf „Wallet verbinden“ öffnet sich die Wallet-Auswahl. Wähle Phantom und bestätige die Verbindung im Wallet. Im Wallet muss genug SOL liegen, um die Servicegebühr von 0,05 SOL sowie Kontenmiete und Netzwerkgebühr zu bezahlen; der genaue Betrag steht vor dem Absenden auf der Seite.

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-37-11.png" alt=""><figcaption><p>Phantom auswählen</p></figcaption></figure>

Nach dem Verbinden steht deine Wallet-Adresse oben rechts.

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-37-23.png" alt=""><figcaption><p>Wallet-Adresse oben rechts</p></figcaption></figure>

### 2. NFT-Modus wählen

Klappe „Token-Modus“ auf und wähle „NFT“. Die Seite zeigt dann die NFT-Felder.

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-39-09.png" alt=""><figcaption><p>NFT-Modus wählen</p></figcaption></figure>

### 3. NFT-Bild hochladen

Klicke auf den Logo-Bereich und wähle das Bild für dein NFT. Empfohlen sind 1000×1000 Pixel; unterstützt werden png, jpg und gif. Klappt der Upload nicht, wechsle das Netzwerk und versuch es erneut. Nach erfolgreichem Upload erscheinen Bild und Dateiname im Upload-Bereich.

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-40-06.png" alt=""><figcaption><p>NFT-Bild hochladen</p></figcaption></figure>

### 4. NFT-Angaben machen

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-41-36.png" alt=""><figcaption><p>NFT-Angaben machen</p></figcaption></figure>

**NFT-Name**: der Name des NFTs, maximal 32 Zeichen.

**NFT-Symbol**: das Kürzel, maximal 10 Zeichen.

**NFT-Beschreibung**: eine kurze Vorstellung des NFTs.

### 5. Optionale Angaben machen

Alles hier ist optional, Ungenutztes bleibt leer:

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-44-41.png" alt=""><figcaption><p>Optionale Angaben machen</p></figcaption></figure>

**Website**: Link zur Projektseite.

**Telegram**: Telegram-Link.

**Twitter**: Twitter-(X-)Link.

**Discord**: Discord-Link.

**Tags**: höchstens 5. Text eingeben und auf „Hinzufügen“ klicken; unpassende Tags lassen sich wieder löschen.

### 6. Erweiterte Optionen setzen (optional)

Nach dem Einschalten der „Erweiterten Optionen“ entscheidest du, ob du beim Erstellen auf folgende Rechte verzichtest:

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-47-21.png" alt=""><figcaption><p>Erweiterte Optionen</p></figcaption></figure>

**Update-Recht aufgeben**: Danach lassen sich die Metadaten des NFTs (Name, Symbol, Bild) nicht mehr ändern.

**Freeze-Recht aufgeben**: Danach kannst du Token in Holder-Wallets nicht mehr einfrieren.

### 7. Auf „Bestätigen“ klicken und fertigstellen

Prüfe alle Angaben, klicke auf „Bestätigen“ und bestätige die Zahlung im Wallet-Fenster. Danach erscheint „Token erfolgreich erstellt“ mit der Contract-Adresse, die du kopieren kannst.

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-54-10.png" alt=""><figcaption><p>Erstellt – die Contract-Adresse wird angezeigt</p></figcaption></figure>

## Ergebnis und Hinweise

* Erscheint „Token erfolgreich erstellt“ samt Contract-Adresse, ist das NFT angelegt. Die Adresse kannst du im Solana-Explorer [https://solscan.io](https://solscan.io) suchen.
* Ein aufgegebenes Recht lässt sich nicht zurückholen – überlege dir das vor dem Erstellen.
* Dass das Wallet Bild oder Namen zunächst nicht zeigt, ist normal und meist eine verzögerte Aktualisierung; schau solange im Block-Explorer nach.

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
