---
description: "ERC-721-NFT-Kollektion deployen: Name, Symbol, Beschreibung, Auflage und Cover setzen – danach beliebig weiterprägen."
---

# NFT erstellen

„NFT erstellen“ deployt eine ERC-721-Kollektion on-chain. Danach lässt sich jederzeit an beliebige Adressen prägen, und Name, Symbol, Beschreibung sowie Cover sind im Dashboard änderbar.

Diese Seite legt nur die Kollektion an – ohne bezahltes Minting und ohne Empfehlungsprämien. Für kostenpflichtiges Prägen siehe [NFT-Verkauf](nft-sale.md).



## Vorbereitung

1. Eine EVM-Wallet ([MetaMask installieren](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)) mit nativer Währung für Deployment-Gebühr und Gas.
2. Name, Symbol und Beschreibung der NFTs.
3. Ein Cover-Bild. Du kannst es hochladen oder einen `ipfs://`- bzw. `https://`-Link eintragen.
4. Eine Obergrenze für die Auflage; die Seite unterstützt maximal 7000.

## Schritte

### 1. Wallet verbinden und Netzwerk wählen

Öffne [https://www.gtokentool.com/nft?chainId=56](https://www.gtokentool.com/nft?chainId=56) und verbinde die Wallet. Das aktuelle Netzwerk muss die NFT-Kollektion-Factory haben; die Seite sagt direkt, ob es unterstützt wird.

<figure><img src="../.gitbook/assets/en-ft-nft-collection-form.png" alt=""><figcaption><p>Kollektion-Infos eintragen</p></figcaption></figure>

### 2. Kollektion-Infos eintragen

<figure><img src="../.gitbook/assets/en-ft-nft-fields.png" alt=""><figcaption><p>Name, Symbol, Auflage, Eigentümeradresse und Cover eintragen</p></figcaption></figure>

* **NFT-Name**: Name der Kollektion, zum Beispiel `G Token Pass`.
* **NFT-Symbol**: Kürzel, zum Beispiel `GTP`.
* **NFT-Beschreibung**: wird in den Vertrag geschrieben, darf leer bleiben.
* **NFT-Auflage**: maximale Stückzahl, höchstens 7000.
* **Eigentümeradresse**: standardmäßig die aktuelle Wallet, auch eine andere Adresse ist möglich.
* **Logo-URL**: Cover hochladen oder Bildlink einfügen.

Die Seite berechnet vorab die Vertragsadresse nach dem Deployment – vor dem Erstellen prüfbar.

### 3. Erstellen

Deployment-Gebühr prüfen, `NFT erstellen` klicken und Gebühr plus Gas in der Wallet zahlen. Danach zeigt die Seite die NFT-Vertragsadresse.

<figure><img src="../.gitbook/assets/en-ft-nft-submit.png" alt=""><figcaption><p>Deployment-Gebühr prüfen und „NFT erstellen“ klicken</p></figcaption></figure>

## Ergebnis und Hinweise

* Unter [Meine NFTs](https://www.gtokentool.com/nft/mine?chainId=56) siehst du alle Kollektionen, die du angelegt hast; über „Dashboard“ geht es in die Verwaltung.
* Im Dashboard lassen sich Name und Cover ändern und weiter an beliebige Adressen prägen.
* Für Preis, Kauf-Limits und Empfehlungsprämien deploye mit [NFT-Verkauf](nft-sale.md) separat einen Verkaufsvertrag.

## FAQ

### F: Worin unterscheiden sich „NFT erstellen“ und „NFT-Verkauf“?

**A:** „NFT erstellen“ deployt nur eine Kollektion, aus der du nach Bedarf prägst. „NFT-Verkauf“ deployt einen Verkaufsvertrag mit Preis, Zahlungswährung, Kauf-Limits und Empfehlungsprämien – gedacht für den öffentlichen Verkauf.

### F: Wie viele NFTs passen in eine Kollektion?

**A:** Die Seite limitiert auf maximal 7000.

### F: Welche Bildformate gehen?

**A:** Gängige Formate wie JPG, PNG, GIF und SVG; du kannst auch direkt einen `ipfs://`- oder `https://`-Link eintragen.

### F: Lassen sich Name und Cover später ändern?

**A:** Ja. Nach dem Anlegen sind Name, Symbol, Beschreibung und Cover im Dashboard änderbar.

### F: Auf welcher Chain liegen die NFTs?

**A:** Auf dem aktuell gewählten Netzwerk. Nach einem Wechsel erstellst du einen Vertrag auf der anderen Chain.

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
