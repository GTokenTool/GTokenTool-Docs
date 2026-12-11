---
description: Auf Arbitrum Liquidität in Uniswap V3 hinzufügen – Gebührenstufe, Preisbereich und Position bestätigen.
---

# Arbitrum: Liquidität hinzufügen

Arbitrum ist ein Layer 2 von Ethereum mit deutlich niedrigerem Gas als das Mainnet. Uniswap läuft dort nur als V3 – diese Anleitung legt eine konzentrierte Liquiditätsposition an.

## Vorbereitung

1. Eine EVM-Wallet ([MetaMask-Wallet installieren](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), verbunden mit Arbitrum One.
2. ETH für Gas auf Arbitrum sowie die beiden Token, die in den Pool sollen.
3. Handelspaar, Gebührenstufe und Preisbereich festlegen.
4. Token mit Dividende, Transfersteuer usw. nicht in Uniswap V3 einzahlen, sondern in SushiSwap V2.

## Schritte

### 1. Wallet verbinden und V3-Pools öffnen

Öffne die [Uniswap-Swap-Seite](https://app.uniswap.org/swap?chain=arbitrum), stelle die Wallet auf Arbitrum, verbinde sie und öffne dann die V3-Pool-Seite.

<figure><img src="../.gitbook/assets/en-solb-arbitrum-swap-page.png" alt=""><figcaption><p>Arbitrum-Netzwerk verbinden</p></figcaption></figure>

### 2. Neue Position anlegen

Klicke auf „New Position“ und wähle die beiden Token, für die du Liquidität stellst.

<figure><img src="../.gitbook/assets/en-solb-arbitrum-create-pair.png" alt=""><figcaption><p>Neue Position</p></figcaption></figure>

### 3. Preisbereich eintragen

Lege Min Price und Max Price fest. Enger heißt effizienter, aber der Preis läuft schneller aus dem Bereich.

<figure><img src="../.gitbook/assets/en-solb-arbitrum-price-range.png" alt=""><figcaption><p>Preisbereich festlegen</p></figcaption></figure>

### 4. Gebührenstufe wählen

0,05 % für Stablecoin-Paare, 0,3 % für übliche Assets, 1 % für Nischen-Assets.

<figure><img src="../.gitbook/assets/en-solb-arbitrum-fee-tier.png" alt=""><figcaption><p>Gebührenstufe wählen</p></figcaption></figure>

### 5. Mengen eingeben

Trage die Mengen der beiden Token wie auf der Seite angezeigt ein und prüfe Verhältnis und geschätzte Positionsdaten.

<figure><img src="../.gitbook/assets/en-solb-arbitrum-deposit-amounts.png" alt=""><figcaption><p>Mengen eingeben</p></figcaption></figure>

### 6. Autorisieren und absenden

Beim ersten Mal mit einer Währung ist eine Freigabe nötig; danach bestätigst du das Hinzufügen in der Wallet. Bei Erfolg erscheint das Positions-NFT auf der Pool-Seite.

<figure><img src="../.gitbook/assets/en-solb-arbitrum-review-deposit.png" alt=""><figcaption><p>Hinzufügen bestätigen</p></figcaption></figure>

Das Zurückziehen läuft über die Positionsverwaltung derselben Pool-Seite.

## Ergebnis und Hinweise

* Auf Arbitrum gibt es Uniswap nur als V3, kein V2; brauchst du V2-Mechanik, nimm SushiSwap V2.
* V3-Positionen sind NFTs; läuft der Preis aus dem Bereich, fallen keine Gebühren mehr an und es bleibt eventuell nur ein einseitiges Asset.
* Token mit Dividende oder Transfersteuer nicht in V3 – dort funktionieren sie oft nicht.
* Einzahlen, Freigeben und Zurückziehen kosten Arbitrum-Gas; prüfe Netzwerk und Contract-Adresse vor dem Absenden.

## FAQ

### F: Warum gibt es auf Arbitrum kein Uniswap V2?

**A:** Uniswap hat auf Arbitrum nur V3 deployt. Brauchst du die V2-Art der Liquidität, nimm einen V2-DEX wie SushiSwap V2.

### F: Wie setze ich den Preisbereich?

**A:** Nach deiner Preiserwartung. Enger heißt effizienter, kostet aber Gebühren, sobald der Preis herausläuft; weiter ist bequemer, arbeitet aber ineffizienter.

### F: Bleibt das NFT nach dem Zurückziehen?

**A:** Das V3-Positions-NFT kann bestehen bleiben, wird aber als inaktiv angezeigt und erzeugt keine Gebühren mehr.

### F: Kann ich einen Dividenden-Token hinzufügen?

**A:** Nicht empfohlen. Uniswap V3 passt nur zu Standard-Token; Token mit Mechanik gehören in V2-Pools.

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
