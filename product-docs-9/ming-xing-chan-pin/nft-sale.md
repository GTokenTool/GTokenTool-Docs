---
description: "NFT-Verkaufsvertrag mit bezahltem Prägen und bis zu 8 Empfehlungsebenen deployen – Preis, Zahlungswährung und Limit pro Adresse festlegen."
---

# NFT-Verkauf

„NFT-Verkauf“ deployt einen Vertrag mit bezahltem Prägen: Nutzer prägen zu deinem Preis in deiner Zahlungswährung, Empfehler erhalten je Ebene ihre Beteiligung. Preis, Zahlungswährung, Maximalauflage und Limit pro Adresse setzt du beim Anlegen und kannst sie im Dashboard weiter anpassen.

Willst du nur eine Kollektion, aus der du laufend prägst – ohne Preis und Prämien –, nimm [NFT erstellen](nft-minting.md).



## Vorbereitung

1. Eine EVM-Wallet ([MetaMask installieren](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)) mit nativer Währung für Deployment-Gebühr und Gas.
2. Name, Symbol und Beschreibung des Verkaufs.
3. Ein NFT-Bild, per Upload oder als `ipfs://`- bzw. `https://`-Link.
4. Prägepreis, Zahlungswährung, maximale Auflage und Limit pro Adresse überlegen.
5. Für Empfehlungsprämien vorab die Prozentsätze für bis zu 8 Ebenen planen.

## Schritte

### 1. Wallet verbinden und Netzwerk wählen

Öffne [https://www.gtokentool.com/nft/sale?chainId=56](https://www.gtokentool.com/nft/sale?chainId=56) und verbinde die Wallet. Die Seite prüft, ob im aktuellen Netzwerk eine NFT-Verkaufs-Factory deployt ist.

<figure><img src="../.gitbook/assets/en-ft-sale-form.png" alt=""><figcaption><p>Verkaufsparameter eintragen</p></figcaption></figure>

### 2. Basisinfos eintragen

<figure><img src="../.gitbook/assets/en-ft-sale-basics.png" alt=""><figcaption><p>Verkaufsname, NFT-Vertrag und Zahlungswährung eintragen</p></figcaption></figure>

* **Verkaufsname**: zum Beispiel `G Token Pass`.
* **Verkaufssymbol**: zum Beispiel `GTP`.
* **Verkaufsbeschreibung**: erscheint auf der Prägeseite.

### 3. Präsentationsmaterial

<figure><img src="../.gitbook/assets/en-ft-sale-artwork.png" alt=""><figcaption><p>Cover und Präsentationsmaterial hochladen</p></figcaption></figure>

* **NFT-Bild**: das Bild auf der Prägeseite, per Upload oder Link.
* **Gruppenlink**: Telegram-Gruppenlink, zum Beispiel `https://t.me/gtoken`, wird Teilnehmern angezeigt.

### 4. Verkaufsregeln setzen

<figure><img src="../.gitbook/assets/en-ft-sale-rules.png" alt=""><figcaption><p>Preis, Kauf-Limits und Zeitraum setzen</p></figcaption></figure>

* **Prägepreis**: was ein NFT kostet.
* **Zahlungswährung**: gängige Währung der Chain wählen oder eine ERC-20-Adresse eintragen.
* **Maximale Auflage**: wie viele NFTs in dieser Runde maximal verkauft werden.
* **Empfangsadresse**: Zahlungen landen in Echtzeit hier, standardmäßig die aktuelle Wallet.
* **Limit pro Adresse**: wie viele NFTs eine Adresse höchstens prägt; leer heißt unbegrenzt.

### 5. Empfehlungsbeteiligung (optional)

Bis zu 8 Ebenen; jede Ebene zahlt den Empfehlern dieser Stufe einen Prozentsatz des Präge-Betrags. `Ebene hinzufügen` legt weitere an, `✕` rechts löscht sie.

### 6. Gebühren prüfen und erstellen

Unten auf der Seite steht:

* **Deployment-Servicegebühr**: in der Währung der Chain, maßgeblich ist die Anzeige.
* **Plattformgebühr**: 2 % des NFT-Umsatzes.

Bestätigen, `NFT-Verkauf erstellen` klicken und Gebühr plus Gas in der Wallet zahlen. Danach zeigt die Seite die Vertragsadresse des Verkaufs.

<figure><img src="../.gitbook/assets/en-ft-sale-submit.png" alt=""><figcaption><p>Gebühren prüfen und den Verkauf erstellen</p></figcaption></figure>

## Ergebnis und Hinweise

* Unter [Meine NFT-Verkäufe](https://www.gtokentool.com/nft/sales?chainId=56) siehst du alle Verkaufsverträge, die du erstellt hast; „Dashboard“ öffnet die Verwaltung.
* Im Dashboard lassen sich Prägepreis, Empfehlungsprämien und Präge-Kontingent ändern, und du kannst weiterprägen.
* Gib den Verkaufslink an Nutzer weiter – sie prägen dann nach deinen Regeln.

## FAQ

### F: Worin unterscheidet sich der NFT-Verkauf von „NFT erstellen“?

**A:** „NFT erstellen“ deployt nur eine Kollektion; der NFT-Verkauf deployt einen Vertrag mit Preis, Zahlungswährung, Kauf-Limits und Empfehlungsprämien – für den öffentlichen Verkauf.

### F: Kann ich in meinem eigenen Token kassieren?

**A:** Ja. Als Zahlungswährung geht die gängige Währung der Chain oder eine beliebige ERC-20-Adresse.

### F: Wie viele Prämienebenen sind möglich?

**A:** Bis zu 8 Ebenen; jede zahlt den Empfehlern der jeweiligen Stufe einen Prozentsatz des Präge-Betrags.

### F: Lassen sich Preis und Limits später ändern?

**A:** Ja. Prägepreis, Empfehlungsprämien und Präge-Kontingent sind im Dashboard weiter anpassbar.

### F: Wie wird die Plattformgebühr erhoben?

**A:** 2 % des NFT-Umsatzes, abgerechnet bei der Präge-Zahlung des Nutzers; beim Deployment kommt zusätzlich eine Deployment-Servicegebühr.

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
