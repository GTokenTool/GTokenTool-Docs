---
description: "Maak op Uniswap V2 liquiditeit aan of voeg die toe: aantallen aan beide kanten instellen, goedkeuren en bevestigen."
---

# Uniswap V2: liquiditeit toevoegen en verwijderen

Uniswap V2 werkt met een automatische market maker (AMM): je stort twee tokens in een vaste verhouding in de pool, krijgt LP-tokens terug en verdient de transactiekosten. Tokens met dividend, overdrachtsbelasting en dergelijke horen meestal in een V2-pool.

## Vereisten

1. Een EVM-wallet ([MetaMask installeren](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)) die op Ethereum staat.
2. ETH in de wallet voor de gas, plus de twee tokens die je in de pool stopt.
3. Het tokencontractadres en de basisvaluta (een standaardtokens als ETH of USDT).
4. Een plan voor de aantallen aan beide kanten en de startprijs.

## Stappen

### 1. Open de poolpagina van Uniswap en verbind je wallet

Open: [https://app.uniswap.org/pool](https://app.uniswap.org/pool)

Klik op «Pool» en verbind daarna je wallet.

<figure><img src="../.gitbook/assets/en-solb-uniswap-pools-page.png" alt=""><figcaption><p>Poolpagina openen</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-solb-uniswap-choose-wallet.png" alt=""><figcaption><p>Wallet verbinden</p></figcaption></figure>

### 2. Kies een V2-pool

<figure><img src="../.gitbook/assets/en-solb-uniswap-select-v2.png" alt=""><figcaption><p>V2 kiezen</p></figcaption></figure>

### 3. Pool aanmaken of V2-liquiditeit toevoegen

Op de V2-pagina zie je de liquiditeit die je al hebt toegevoegd; is die er niet, dan staat er «no liquidity found».

<figure><img src="../.gitbook/assets/en-solb-uniswap-v2-add.png" alt=""><figcaption><p>Handelspaar aanmaken of V2-liquiditeit toevoegen</p></figcaption></figure>

* **Create pair**: een nieuw handelspaar aanmaken; kies dit bij je eerste storting.
* **Import pool**: een bestaande pool importeren.
* **Add V2 liquidity**: meer liquiditeit toevoegen aan een bestaande pool.

### 4. Kies de tokens en bepaal de prijsverhouding

Zoek het token op via het contractadres en koppel het aan ETH (of een andere basisvaluta).

<figure><img src="../.gitbook/assets/en-solb-uniswap-token-address.png" alt=""><figcaption><p>Token kiezen op contractadres</p></figcaption></figure>

Vul de aantallen aan beide kanten in. De verhouding bepaalt de startprijs.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v2-amounts.png" alt=""><figcaption><p>Aantallen aan beide kanten invoeren</p></figcaption></figure>

### 5. Goedkeuren en bevestigen

Klik op «Approve» en bevestig de goedkeuring in je wallet; klik dan op «Supply» en bevestig het toevoegen in je wallet. Zodra beide stappen klaar zijn, staan de LP-tokens in je wallet.

## Resultaat en belangrijke opmerkingen

* Na het toevoegen krijg je LP-tokens en verdien je naar rato de transactiekosten van dat handelspaar.
* De eerste keer dat je voor een token liquiditeit toevoegt, moet je goedkeuren; bij latere stortingen van hetzelfde token meestal niet meer.
* Bij het opheffen krijg je beide tokens terug in de verhouding van dat moment. De aantallen kunnen afwijken van wat je stortte en er kan impermanent loss optreden.
* Bestaat de pool nog niet, dan maakt de eerste storting het handelspaar aan; controleer de verhouding en de startprijs voordat je verstuurt.
* Elke stap kost gas; controleer bedrag en contractadres in je wallet voordat je bevestigt.

## Veelgestelde vragen (FAQ)

### Q: Wat is een liquiditeitspool?

**A:** Twee tokens die in een smart contract vastzitten. Handelaars kopen en verkopen ermee, en liquiditeitsverschaffers verdienen naar rato de transactiekosten.

### Q: Wat is het verschil tussen Uniswap V2 en V3?

**A:** V2 gebruikt het volledige prijsbereik en werkt met elk standaardtoken; V3 werkt met geconcentreerde liquiditeit, is alleen geschikt voor standaardtokens en tokens met een eigen mechanisme horen in V2.

### Q: Wat gebeurt er met mijn bezit na het toevoegen?

**A:** Beide tokens gaan de pool in en jij krijgt LP-tokens. De waarde beweegt mee met de prijs; bij het opheffen krijg je beide delen naar verhouding terug, mogelijk met impermanent loss.

### Q: Hoe wordt de liquiditeit van een pool berekend?

**A:** In V2 geldt `x × y = k`. Het product van beide reserves blijft constant; een transactie verandert de verhouding tussen beide kanten en daarmee de prijs.

### Q: Kan ik er altijd weer uit?

**A:** Ja. Opheffen kost geen platformkosten, alleen gas; je krijgt beide tokens in de verhouding van dat moment terug.

## Volg GTokenTool

* **Telegram-community**: [Word lid van de officiële groep](https://t.me/gtokentool)
* **Twitter (X)**: [Volg ons voor het laatste nieuws](https://x.com/gtokentool)
* **Officiële documentatie**: [Bekijk de GitBook-documentatie](https://docs.gtokentool.com/)
* **Open source**: [Bezoek de GitHub-repository](https://github.com/GTokenTool/GTokenTool-Docs)
* **Videotutorials**: [Abonneer je op het YouTube-kanaal](https://www.youtube.com/@GTokenTool)

> **Risicowaarschuwing en disclaimer**
>
> GTokenTool behoudt zich het recht voor deze aankondiging op elk moment, naar eigen goeddunken en om welke reden dan ook te wijzigen of in te trekken, zonder voorafgaande kennisgeving.
>
> Bovenstaande informatie is uitsluitend bedoeld als algemene informatie. GTokenTool doet geen aanbeveling of garantie met betrekking tot virtuele activa, producten of acties op dit platform. De prijzen van virtuele activa schommelen sterk en het verhandelen ervan brengt grote risico's met zich mee. **Investeer verstandig.**
