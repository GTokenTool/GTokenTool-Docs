---
description: "Voeg op Arbitrum liquiditeit toe in Uniswap V3: fee en prijsbereik instellen en de positie bevestigen."
---

# Liquiditeit toevoegen op Arbitrum

Arbitrum is een Layer 2 op Ethereum en de gas is er lager dan op het mainnet. Uniswap heeft op Arbitrum alleen V3; deze handleiding voegt met Uniswap V3 een positie met geconcentreerde liquiditeit toe.

## Vereisten

1. Een EVM-wallet ([MetaMask installeren](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)) die op Arbitrum One staat.
2. ETH in de wallet voor de gas op Arbitrum, plus de twee tokens die je in de pool stopt.
3. Het handelspaar, de fee tier en het prijsbereik.
4. Tokens met dividend, overdrachtsbelasting en dergelijke horen niet in een Uniswap V3-pool; gebruik daarvoor SushiSwap V2.

## Stappen

### 1. Wallet verbinden en de V3-poolpagina openen

Open de [swap-pagina van Uniswap](https://app.uniswap.org/swap?chain=arbitrum), zet je wallet op Arbitrum, verbind de wallet en open daarna de V3-poolpagina.

<figure><img src="../.gitbook/assets/en-solb-arbitrum-swap-page.png" alt=""><figcaption><p>Netwerk Arbitrum verbinden</p></figcaption></figure>

### 2. Nieuwe positie aanmaken

Klik op «New Position» en kies de twee tokens waarvoor je liquiditeit wilt leveren.

<figure><img src="../.gitbook/assets/en-solb-arbitrum-create-pair.png" alt=""><figcaption><p>Nieuwe positie</p></figcaption></figure>

### 3. Prijsbereik invullen

Stel Min Price en Max Price in. Hoe smaller het bereik, hoe efficiënter je kapitaal, maar hoe sneller de prijs eruit loopt.

<figure><img src="../.gitbook/assets/en-solb-arbitrum-price-range.png" alt=""><figcaption><p>Prijsbereik instellen</p></figcaption></figure>

### 4. Fee tier kiezen

0.05% past bij stablecoinparen, 0.3% bij gangbare assets en 1% bij kleinere assets.

<figure><img src="../.gitbook/assets/en-solb-arbitrum-fee-tier.png" alt=""><figcaption><p>Fee kiezen</p></figcaption></figure>

### 5. Aantallen aan beide kanten invoeren

Vul de aantallen van beide tokens in volgens de aanwijzingen op de pagina en controleer de verhouding en de geschatte positiegegevens.

<figure><img src="../.gitbook/assets/en-solb-arbitrum-deposit-amounts.png" alt=""><figcaption><p>Aantallen invoeren</p></figcaption></figure>

### 6. Goedkeuren en versturen

De eerste keer dat je een token gebruikt, moet je goedkeuren; bevestig daarna het toevoegen in je wallet. Na afloop staat de NFT van je positie op de poolpagina.

<figure><img src="../.gitbook/assets/en-solb-arbitrum-review-deposit.png" alt=""><figcaption><p>Toevoegen bevestigen</p></figcaption></figure>

Liquiditeit verwijderen doe je via het beheer van je positie op dezelfde poolpagina.

## Resultaat en belangrijke opmerkingen

* Op Arbitrum heeft Uniswap alleen V3 en geen V2; heb je V2 nodig, gebruik dan SushiSwap V2.
* Een V3-positie is een NFT; loopt de prijs buiten je bereik, dan verdien je geen transactiekosten meer en houd je mogelijk maar één kant van het paar over.
* Tokens met dividend, overdrachtsbelasting of een ander mechanisme horen niet in V3 en werken daar mogelijk niet goed.
* Toevoegen, goedkeuren en opheffen kosten allemaal gas op Arbitrum; controleer netwerk en contractadres voordat je verstuurt.

## Veelgestelde vragen (FAQ)

### Q: Waarom is er geen Uniswap V2 op Arbitrum?

**A:** Uniswap heeft op Arbitrum alleen V3 uitgerold. Wil je op de V2-manier liquiditeit toevoegen, gebruik dan een DEX die V2 ondersteunt, zoals SushiSwap V2.

### Q: Hoe stel ik het prijsbereik in?

**A:** Op basis van je eigen prijsverwachting. Hoe smaller het bereik, hoe efficiënter je kapitaal, maar zodra de prijs eruit loopt stop je met verdienen; hoe breder het bereik, hoe minder je eromheen hoeft te kijken, maar hoe lager de kapitaalefficiëntie.

### Q: Blijft de NFT na het opheffen bestaan?

**A:** De NFT van een V3-positie kan blijven bestaan, maar wordt als niet actief weergegeven en levert geen transactiekosten meer op.

### Q: Kan ik tokens met dividend toevoegen?

**A:** Dat wordt afgeraden. Uniswap V3 is alleen geschikt voor standaardtokens; tokens met een eigen mechanisme horen in een V2-pool.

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
