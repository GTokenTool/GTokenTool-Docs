---
description: "Voeg in de geconcentreerde liquiditeit van Uniswap V3 een positie toe of haal die weg, met fee tier en prijsbereik."
---

# Uniswap V3: liquiditeit toevoegen en verwijderen

Uniswap V3 werkt met geconcentreerde liquiditeit: je levert alleen binnen een bepaald prijsbereik liquiditeit. Dat is kapitaalefficiënter dan V2, maar zodra de prijs buiten het bereik valt, verdien je geen transactiekosten meer. Tokens met dividend, overdrachtsbelasting en dergelijke horen alleen in V2, niet in V3.

## Vereisten

1. Een EVM-wallet ([MetaMask installeren](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)) die op het juiste netwerk staat.
2. De native coin in de wallet voor de gas, plus de twee tokens die je in de pool stopt.
3. Het handelspaar, de fee tier en het prijsbereik.
4. Tokens met een mechanisme (dividend, overdrachtsbelasting enz.) horen niet in een V3-pool.

## Stappen

### 1. Open de poolpagina en maak een nieuwe positie

Klik op «Pool» → «+ New Position» en kies twee tokens.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-create-position.png" alt=""><figcaption><p>Nieuwe V3-positie</p></figcaption></figure>

### 2. Kies de fee tier

0.05% past bij stablecoinparen, 0.3% bij gangbare assets en 1% bij kleinere assets. Hoe hoger de fee, hoe meer je per transactie verdient, maar hoe minder er vaak wordt gehandeld.

### 3. Stel het prijsbereik in

Min Price is de laagste prijs, Max Price de hoogste en Current Price de huidige koers. Hoe smaller het bereik, hoe efficiënter je kapitaal, maar hoe sneller de prijs eruit loopt en je stopt met verdienen.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-price-range.png" alt=""><figcaption><p>Prijsbereik instellen</p></figcaption></figure>

### 4. Voer de aantallen in en keur goed

De eerste keer dat je voor een token liquiditeit levert, moet je goedkeuren. Bij USDT klik je bijvoorbeeld op «Approve USDT» en daarna, zodra de goedkeuring gelukt is, op «Add».

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-deposit-amounts.png" alt=""><figcaption><p>Goedkeuren en aantallen invoeren</p></figcaption></figure>

### 5. Bevestig het toevoegen

Klik nogmaals op «Add» om te bevestigen en wacht tot de transactie on-chain staat. Daarna zie je de positie op de poolpagina.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-create-review.png" alt=""><figcaption><p>Liquiditeit toevoegen bevestigen</p></figcaption></figure>

### 6. Bekijk het bewijs van je positie

Klik op «In range» om de NFT te zien die je positie vertegenwoordigt. Die toont het handelspaar, de fee, het ID en het prijsbereik.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-position-nft.png" alt=""><figcaption><p>NFT van je V3-positie</p></figcaption></figure>

### 7. Liquiditeit verwijderen

Klik op de poolpagina op «Remove Liquidity» en voer in hoeveel je wilt terugtrekken; voor alles klik je op `Max` en daarna op «Remove».

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-remove-modal.png" alt=""><figcaption><p>Liquiditeit verwijderen</p></figcaption></figure>

Bevestig nog een keer en wacht tot de transactie on-chain staat. Na het terugtrekken blijft de NFT van de positie bestaan, maar staat die in Uniswap op Inactive (niet actief).

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-remove-review.png" alt=""><figcaption><p>Verwijderen bevestigen</p></figcaption></figure>

## Resultaat en belangrijke opmerkingen

* Een V3-positie is een NFT die je liquiditeit in een bepaald prijsbereik vertegenwoordigt; na het terugtrekken kan de NFT blijven bestaan, maar de status wordt niet actief.
* V3 ondersteunt geen ingewikkelde contracten zoals LP-dividend of holding-dividend en werkt alleen met standaardtokens; tokens met een eigen mechanisme horen in V2.
* Loopt de prijs buiten je bereik, dan verdien je geen transactiekosten meer en houd je mogelijk alleen één kant van het paar over; pas het bereik dan zelf aan.
* Een V3-pool is niet zo eenvoudig als een V2-pool op een externe lockdienst te vergrendelen; controleer dat eerst als je je liquiditeit lang wilt vastleggen.
* Op Arbitrum heeft Uniswap alleen V3; heb je V2 nodig, gebruik dan SushiSwap V2.

## Veelgestelde vragen (FAQ)

### Q: V3 of V2?

**A:** Voor standaardtokens waarbij je kapitaalefficiëntie wilt, kies je V3; voor tokens met dividend, overdrachtsbelasting of een ander mechanisme kies je V2.

### Q: Is een smaller prijsbereik beter?

**A:** Hoe smaller het bereik, hoe efficiënter je kapitaal, maar hoe sneller de prijs eruit loopt en je stopt met verdienen. Stel het in op basis van je eigen prijsverwachting en kijk niet alleen naar het hoogste rendement.

### Q: Waarom zie ik de NFT van mijn positie nog na het terugtrekken?

**A:** Een V3-positie is een NFT. Na het verwijderen van de liquiditeit kan die blijven bestaan, maar Uniswap markeert hem als niet actief en er worden geen transactiekosten meer gegenereerd.

### Q: Kan ik een V3-pool vergrendelen?

**A:** Externe lockdiensten ondersteunen V3 beperkt. Wil je je liquiditeit lang vastleggen, maak dan eerst een V2-pool aan en gebruik daarna de vergrendelingstool.

### Q: Waarom kunnen tokens met dividend niet in V3?

**A:** V3 ondersteunt alleen standaard ERC-20. Mechanismen als dividend en overdrachtsbelasting werken in een V3-pool mogelijk niet goed en kunnen transacties zelfs laten mislukken.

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
