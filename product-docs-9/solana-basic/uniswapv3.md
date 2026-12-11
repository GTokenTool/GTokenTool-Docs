---
description: Position in der konzentrierten Liquidität von Uniswap V3 hinzufügen oder schließen – Gebührenstufe und Preisbereich festlegen.
---

# Uniswap V3: Liquidität hinzufügen / entfernen

Uniswap V3 setzt auf konzentrierte Liquidität: Du stellst Liquidität nur innerhalb eines Preisbereichs bereit. Das ist kapital-effizienter als V2, aber sobald der Preis aus dem Bereich läuft, verdienst du keine Gebühren mehr. Token mit Dividende oder Transfersteuer gehören ausschließlich in V2, nicht in V3.

## Vorbereitung

1. Eine EVM-Wallet ([MetaMask-Wallet installieren](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), verbunden mit dem passenden Netzwerk.
2. Die native Währung für Gas sowie die beiden Token, die in den Pool sollen.
3. Handelspaar, Gebührenstufe und Preisbereich festlegen.
4. Token mit Mechanik (Dividende, Transfersteuer usw.) nicht in V3 einzahlen.

## Schritte

### 1. Pools öffnen und neue Position anlegen

Klicke auf „Pools“ → „+ New Position“ und wähle zwei Token.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-create-position.png" alt=""><figcaption><p>Neue V3-Position</p></figcaption></figure>

### 2. Gebührenstufe wählen

0,05 % passt zu Stablecoin-Paaren, 0,3 % zu üblichen Assets, 1 % zu Nischen-Assets. Eine höhere Stufe bringt mehr Gebühr pro Trade, aber oft weniger Umsatz.

### 3. Preisbereich festlegen

Min Price ist die Untergrenze, Max Price die Obergrenze, Current Price der aktuelle Kurs. Je enger der Bereich, desto höher die Kapitaleffizienz – desto schneller läuft der Preis aber auch heraus und die Gebühren fallen weg.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-price-range.png" alt=""><figcaption><p>Preisbereich festlegen</p></figcaption></figure>

### 4. Mengen eingeben und autorisieren

Beim ersten Mal Liquidität in einer Währung braucht es eine Freigabe. Bei USDT zum Beispiel zuerst „Approve USDT“, danach „Add“.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-deposit-amounts.png" alt=""><figcaption><p>Autorisieren und Mengen eingeben</p></figcaption></figure>

### 5. Hinzufügen bestätigen

Klicke erneut auf „Add“ und warte auf die Chain. Danach siehst du die Position auf der Pool-Seite.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-create-review.png" alt=""><figcaption><p>Liquidität hinzufügen bestätigen</p></figcaption></figure>

### 6. Positionsnachweis ansehen

Unter „In range“ siehst du das NFT, das deine Position repräsentiert – mit Paar, Gebührenstufe, ID und Preisbereich.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-position-nft.png" alt=""><figcaption><p>V3-Positions-NFT</p></figcaption></figure>

### 7. Liquidität entfernen

Klicke auf der Pool-Seite auf „Remove Liquidity“ und gib die Menge ein; für alles `Max`, dann „Remove“.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-remove-modal.png" alt=""><figcaption><p>Liquidität entfernen</p></figcaption></figure>

Nach einer weiteren Bestätigung wartest du auf die Chain. Das Positions-NFT bleibt danach bestehen, wird in Uniswap aber als Inactive angezeigt.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-remove-review.png" alt=""><figcaption><p>Entfernen bestätigen</p></figcaption></figure>

## Ergebnis und Hinweise

* Eine V3-Position ist ein NFT, das deine Liquidität in einem Preisbereich abbildet; nach dem Zurückziehen kann das NFT bleiben, ist dann aber inaktiv.
* V3 unterstützt keine komplexen Verträge wie LP- oder Holder-Dividende, nur Standard-Token; Token mit Mechanik müssen in V2.
* Läuft der Preis aus dem Bereich, verdient die Position keine Gebühren mehr und es bleibt eventuell nur ein einseitiges Asset – den Bereich musst du aktiv anpassen.
* V3-Pools lassen sich nicht so einfach wie V2 auf Lock-Plattformen von Drittanbietern sperren – prüfe das, bevor du dich langfristig bindest.
* Auf Arbitrum gibt es Uniswap nur als V3; brauchst du V2-Mechanik, nimm SushiSwap V2.

## FAQ

### F: V3 oder V2?

**A:** Standard-Token und mehr Kapitaleffizienz: V3. Token mit Dividende, Transfersteuer oder anderer Mechanik: V2.

### F: Ist ein engerer Preisbereich besser?

**A:** Je enger, desto höher die Kapitaleffizienz – desto eher läuft der Preis aber heraus und die Gebühren fallen weg. Richte dich nach deiner Preiserwartung, nicht nur nach der maximalen Rendite.

### F: Warum sehe ich das Positions-NFT nach dem Zurückziehen noch?

**A:** V3-Positionen sind NFTs. Nach dem Entfernen bleibt das NFT oft bestehen, wird in Uniswap aber als inaktiv markiert und erzeugt keine Gebühren mehr.

### F: Lassen sich V3-Pools sperren?

**A:** Lock-Plattformen von Drittanbietern unterstützen V3 nur eingeschränkt. Für eine langfristige Sperre legst du den Pool in V2 an und nutzt dann das Sperr-Tool.

### F: Warum gehören Dividenden-Token nicht in V3?

**A:** V3 unterstützt nur Standard-ERC-20; Dividende, Transfersteuer und ähnliche Mechaniken funktionieren in V3-Pools oft nicht und können Trades sogar scheitern lassen.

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
