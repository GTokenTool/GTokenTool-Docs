---
description: "NFT auf Solana anlegen: NFT-Modus wählen, Bild hochladen, Name und Beschreibung eintragen, Rechte setzen."
---

# NFT auf Solana erstellen

Mit der NFT-Funktion von GTokenTool prägst du NFTs (Non-Fungible Token) auf Solana: Bild hochladen, Name, Symbol und Beschreibung eintragen, bestätigen – fertig ist ein on-chain einzigartiges Sammlerstück. Das Tool folgt dem Metaplex-Standard; Protokolldetails oder Code musst du nicht kennen.

Geeignet für Künstler, die Arbeiten veröffentlichen, für Teams, die NFT-Tickets oder Mitgliedskarten ausgeben, und für alle, die sich ein Andenken on-chain prägen wollen. Die Variante mit Screenshot zu jedem Schritt findest du unter [NFT auf Solana erstellen (Schritt für Schritt)](solana-mint-nft.md).

## Videotutorial

{% embed url="https://youtu.be/6ZC8B5t1Qb8?si=qwP-sdUb3izH-Psy" %}

## Vorbereitung

1. Ein Solana-Wallet ([Phantom-Wallet installieren](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. Die Servicegebühr der Plattform beträgt 0,05 SOL. Mit Kontenmiete, Netzwerkgebühr und Kleinigkeiten obendrauf brauchst du im Wallet mehr als 0,05 SOL, meist rund 0,07 SOL. Maßgeblich ist, was die Seite vor dem Absenden anzeigt.
3. VPN oder Beschleuniger bereithalten, damit die Verbindung stabil bleibt.
4. Das NFT-Bild (wird als Logo hochgeladen) und die zugehörigen Angaben.
5. Auf dem Handy mit Phantom oder OKX Web3 Wallet arbeiten, nicht mit TP Wallet: Damit lässt sich kein Logo hochladen.

## Schritte

### 1. Phantom-Wallet verbinden

Öffne die Token-Erstellungsseite: [https://sol.gtokentool.com/zh-CN/Token/createToken](https://sol.gtokentool.com/zh-CN/Token/createToken)

Klicke auf „Wallet verbinden“, bestätige die Verbindung im Wallet und wähle als Netzwerk **Main** (Mainnet). Der Screenshot zeigt das Testnet – für echte NFT bitte **Main** wählen.

<figure><img src="../../.gitbook/assets/en-soltokb-create-connect.png" alt=""><figcaption><p>Wallet verbinden und Mainnet wählen</p></figcaption></figure>

### 2. NFT-Modus wählen und NFT-Angaben machen

Wähle unter „Token-Modus“ den Eintrag „NFT“; die Seite zeigt dann die NFT-Felder. Lade das NFT-Bild hoch und fülle aus:

<figure><img src="../../.gitbook/assets/en-soltokb-nft-mode.png" alt=""><figcaption><p>NFT-Modus wählen</p></figcaption></figure>

**NFT-Name**: der Name des NFTs, maximal 32 Zeichen.

**NFT-Symbol**: das Kürzel, maximal 10 Zeichen.

**NFT-Beschreibung**: eine kurze Vorstellung des NFTs.

### 3. Kontaktdaten hinzufügen (optional)

Wenn du Social Links des Projekts zeigen willst, schalte „`Kontaktdaten hinzufügen`“ ein und fülle die gewünschten Felder aus.

<figure><img src="../../.gitbook/assets/en-soltokb-nft-social.png" alt=""><figcaption><p>Kontaktdaten hinzufügen</p></figcaption></figure>

**Website**: Link zur Projektseite.

**Telegram**: Telegram-Link.

**Twitter**: Twitter-(X-)Link.

**Discord**: Discord-Link.

### 4. Erweiterte Optionen setzen (optional)

Nach dem Einschalten der erweiterten Optionen entscheidest du, ob du beim Erstellen auf folgende Rechte verzichtest:

<figure><img src="../../.gitbook/assets/en-soltokb-nft-advanced.png" alt=""><figcaption><p>Berechtigungen einstellen</p></figcaption></figure>

* **Update-Recht aufgeben**: Danach lassen sich die Metadaten des NFTs (Name, Symbol, Bild) nicht mehr ändern.
* **Freeze-Recht aufgeben**: Danach kannst du Token in Holder-Wallets nicht mehr einfrieren.
* **Mint-Recht aufgeben**: Danach lässt sich kein weiteres Angebot mehr prägen.

### 5. Auf „Confirm“ klicken und das NFT erstellen

Prüfe alle Angaben und klicke auf `Confirm`. Das Wallet fragt die Transaktion ab; bestätige dort mit `Confirm` und bezahle die Gebühr – damit ist das NFT angelegt.

<figure><img src="../../.gitbook/assets/en-soltokb-nft-deploy.png" alt=""><figcaption><p>Bestätigung im Wallet</p></figcaption></figure>

### 6. NFT-Daten prüfen

Nach dem Erstellen zeigt die Seite die Contract-Adresse des NFTs, die du kopieren kannst.

<figure><img src="../../.gitbook/assets/image (438).png" alt=""><figcaption><p>Contract-Adresse</p></figcaption></figure>

Danach findest du das NFT unter „`Token verwalten`“ in der NFT-Liste und kannst es dort weiter betreuen; alternativ gibst du die Contract-Adresse oben in die Suche ein. Auch im Solana-Explorer [https://solscan.io](https://solscan.io) lässt sich die Adresse nachschlagen.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_13-07-10.png" alt=""><figcaption><p>Token-Daten im Block-Explorer</p></figcaption></figure>

## Ergebnis und Hinweise

* Zeigt die Seite die Contract-Adresse und findest du das NFT in der NFT-Liste unter „Token verwalten“ oder auf Solscan, ist es angelegt.
* Ein aufgegebenes Recht lässt sich nicht zurückholen – überlege dir das vor dem Erstellen.

## FAQ

### F: Muss der Contract für ein NFT auf Solana Open Source sein?

**A:** Nein. Ein Token auf Solana ist ein Konto, das von dem offiziellen, bereits veröffentlichten Programm angelegt wird – alle SPL-Token nutzen dasselbe Programm.

### F: Warum zeigt das Wallet nach dem Erstellen einen unbekannten Token oder kein Bild?

**A:** Phantom aktualisiert Token-Infos mit Verzögerung; Logo und Name erscheinen erst nach einer Weile. Suche die Contract-Adresse solange im Solana-Explorer.

### F: Kostet der Bild-Upload etwas?

**A:** Nein. Die Plattform speichert auf IPFS, der Upload ist kostenlos.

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
