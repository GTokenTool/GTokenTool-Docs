---
description: "Voeg op PancakeSwap V2-liquiditeit toe of haal die weg: wallet verbinden, handelspaar kiezen, goedkeuren en de pool opheffen."
---

# PancakeSwap: liquiditeit toevoegen en verwijderen

PancakeSwap is de meest gebruikte DEX op BSC. Deze handleiding volgt de standaardroute van V2: je vormt een handelspaar van je token met een basisvaluta als BNB of USDT en voegt daar liquiditeit aan toe. De pool opheffen doe je op dezelfde liquiditeitspagina.

## Vereisten

1. Een EVM-wallet ([MetaMask installeren](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)) die op BSC staat.
2. Wat BNB in de wallet voor de gas, plus de twee tokens die je in de pool stopt.
3. Het tokencontractadres. Zo voorkom je dat je een nep-token met dezelfde naam kiest.
4. Een idee van de startprijs: in een V2-pool bepaalt de verhouding tussen beide stortingen de prijs.
5. Tokens met overdrachtsbelasting, dividend of een limiet per adres horen alleen in V2, niet in V3.

## Stappen

### 1. Wallet verbinden

Ga naar PancakeSwap: [https://pancakeswap.finance/?chain=bsc](https://pancakeswap.finance/?chain=bsc) en klik rechtsboven op wallet verbinden.

<figure><img src="../.gitbook/assets/en-solb-pancake-home.png" alt=""><figcaption><p>PancakeSwap openen</p></figcaption></figure>

Kies MetaMask en bevestig in je wallet.

<figure><img src="../.gitbook/assets/en-solb-pancake-connect-wallet.png" alt=""><figcaption><p>Wallet kiezen</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-solb-pancake-wallet-connected.png" alt=""><figcaption><p>Verbinding gelukt</p></figcaption></figure>

### 2. Liquiditeitspagina openen en V2 kiezen

Ga in het menu naar «Earn» → «Farms / Liquidity», of open direct de [pagina met je liquiditeitsposities](https://pancakeswap.finance/liquidity/positions).

<figure><img src="../.gitbook/assets/en-solb-pancake-liquidity-pools.png" alt=""><figcaption><p>Naar liquiditeit</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-solb-pancake-positions.png" alt=""><figcaption><p>Overzicht van je liquiditeitsposities</p></figcaption></figure>

Klik op «Add liquidity».

<figure><img src="../.gitbook/assets/en-solb-pancake-add-liquidity.png" alt=""><figcaption><p>Liquiditeit toevoegen</p></figcaption></figure>

### 3. Handelspaar kiezen

Kies twee tokens: meestal BNB of USDT links en je eigen token rechts.

<figure><img src="../.gitbook/assets/en-solb-pancake-choose-pair.png" alt=""><figcaption><p>Handelspaar kiezen</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-solb-pancake-token-search.png" alt=""><figcaption><p>Je eigen token zoeken</p></figcaption></figure>

Na het kiezen van het paar moet je beslist «Add V2 liquidity» selecteren. V3 is alleen geschikt voor standaardtokens; tokens met een eigen mechanisme horen in V2.

<figure><img src="../.gitbook/assets/en-solb-pancake-choose-v2.png" alt=""><figcaption><p>V2 kiezen</p></figcaption></figure>

### 4. Aantallen invoeren, goedkeuren en toevoegen

Vul de aantallen van beide tokens in volgens je planning. De verhouding tussen die twee is de startprijs: 1000 USDT + 1000 tokens betekent bijvoorbeeld een startprijs van 1U.

<figure><img src="../.gitbook/assets/en-solb-pancake-enter-amounts.png" alt=""><figcaption><p>Aantallen aan beide kanten invoeren</p></figcaption></figure>

Keur eerst USDT goed en daarna je eigen token.

<figure><img src="../.gitbook/assets/en-solb-pancake-enable-usdt.png" alt=""><figcaption><p>Tokens goedkeuren</p></figcaption></figure>

Klik na een geslaagde goedkeuring op «Add» en bevestig in je wallet. Daarna zie je de poolgegevens terug op de liquiditeitspagina.

<figure><img src="../.gitbook/assets/14.jpg" alt=""><figcaption><p>Toevoegen voltooid</p></figcaption></figure>

### 5. Liquiditeit verwijderen (pool opheffen)

Zoek je positie op de liquiditeitspagina en klik op «Manage this pair».

<figure><img src="../.gitbook/assets/en-solb-pancake-position-actions.png" alt=""><figcaption><p>Positie beheren</p></figcaption></figure>

Klik op «Remove».

<figure><img src="../.gitbook/assets/en-solb-pancake-remove-form.png" alt=""><figcaption><p>Liquiditeit verwijderen</p></figcaption></figure>

Kies hoeveel je terugtrekt: 50% voor de helft, `Max` voor 100%.

<figure><img src="../.gitbook/assets/en-solb-pancake-remove-percentage.png" alt=""><figcaption><p>Percentage kiezen</p></figcaption></figure>

Klik op goedkeuren en bevestig in je wallet.

<figure><img src="../.gitbook/assets/en-solb-pancake-remove-enable.png" alt=""><figcaption><p>Goedkeuren</p></figcaption></figure>

<figure><img src="../.gitbook/assets/19.jpg" alt=""><figcaption><p>Bevestigen in de wallet</p></figcaption></figure>

Klik nogmaals op «Remove» en bevestig de transactie stap voor stap; daarmee haal je de liquiditeit eruit. Terug op de liquiditeitspagina is je positie verdwenen.

<figure><img src="../.gitbook/assets/en-solb-pancake-remove-confirm.png" alt=""><figcaption><p>Verwijderen bevestigen</p></figcaption></figure>

<figure><img src="../.gitbook/assets/21.jpg" alt=""><figcaption><p>Wachten tot de transactie on-chain staat</p></figcaption></figure>

<figure><img src="../.gitbook/assets/22.jpg" alt=""><figcaption><p>Klaar</p></figcaption></figure>

<figure><img src="../.gitbook/assets/23.jpg" alt=""><figcaption><p>Bevestigen in de wallet</p></figcaption></figure>

<figure><img src="../.gitbook/assets/24.jpg" alt=""><figcaption><p>Positie is opgeheven</p></figcaption></figure>

## Resultaat en belangrijke opmerkingen

* Na het toevoegen krijg je LP-tokens en verdien je naar rato de transactiekosten van dat handelspaar.
* Je haalt alleen je eigen aandeel weg; de liquiditeit die anderen toevoegden blijft staan.
* Stuur tokens nooit rechtstreeks naar het pooladres; liquiditeit toevoegen doe je alleen via «Add liquidity».
* Hoe groter de pool, hoe soepeler de handel. Op PancakeSwap mag één transactie meestal niet meer dan 25% van de poolreserve zijn; bij een kleine pool krijg je snel «insufficient liquidity».
* Tokens met overdrachtsbelasting, dividend of een callback horen in V2; in V3 werken ze mogelijk niet goed.

## Veelgestelde vragen (FAQ)

### Q: Hoeveel moet ik er de eerste keer in stoppen?

**A:** Daar is geen harde regel voor; het hangt af van je tokenomics en je prijsplan. Meestal wordt een pool van minstens 300U of 1 BNB aangeraden, dan loopt de handel soepeler.

### Q: Wat betekent de melding «insufficient liquidity»?

**A:** De pool is te klein voor de omvang van je transactie. Verlaag het bedrag of stort meer liquiditeit om de pool groter te maken.

### Q: Kan ik bij het opheffen ook liquiditeit van anderen weghalen?

**A:** Nee. Je haalt alleen je eigen LP-aandeel weg; het deel van anderen in de pool blijft onaangetast.

### Q: Kan ik tokens rechtstreeks naar het pooladres sturen?

**A:** Nee. Een rechtstreekse overschrijving wordt door arbitragebots misbruikt. De juiste manier is «Add liquidity» in PancakeSwap.

### Q: V2 of V3?

**A:** Tokens met overdrachtsbelasting, dividend of een ander mechanisme horen in V2; V3 is voorlopig alleen geschikt voor standaardtokens.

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
