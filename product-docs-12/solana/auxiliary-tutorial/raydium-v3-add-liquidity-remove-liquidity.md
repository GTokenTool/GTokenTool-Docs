---
description: "Aanvullende uitleg over liquiditeit toevoegen en verwijderen in de officiële Raydium-interfaces (standaard/CPMM enz.), met een vergelijking met GTokenTool CreatePool."
---

# Raydium V3: liquiditeit toevoegen en verwijderen

**[Tool openen](https://sol.gtokentool.com/nl/liquidityManagement/CreatePool)** <!-- tool-cta -->

Met «Raydium V3» bedoelen community-documenten meestal de route van **standaardpools zonder eigen OpenBook-markt en met lagere kosten (CPMM enz.)**. De exacte knopteksten volgen de huidige UI van de Raydium-site; op GTokenTool komt dat overeen met de opties **CPMM** (en CLMM enz.) in CreatePool.

## Videotutorial

{% embed url="https://youtu.be/AEkgk44asBI" %}

## Vereisten

1. Een Solana-wallet; regel de freeze- en mintrechten van je token zoals Raydium dat vraagt (meestal moet je afstand doen van het bevriesrecht).
2. Reserveer de kosten voor poolaanmaak (bij de officiële CPMM vaak in de orde van **0.2 SOL**) en de netwerkkosten; GTokenTool rekent daarnaast **0.08 SOL per pool**.
3. Weet dat sommige third-party sniper- en dashboardtools CPMM en CLMM niet volledig ondersteunen.

## Stappen

### Aanbevolen: GTokenTool

1. Open [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool).
2. Kies **CPMM** (standaard constant product) of **CLMM**.
3. Vul het handelspaar en de hoeveelheid of prijs in → onderteken. Zie de [Raydium CPMM-tutorial](../liquidity-management/raydium-cpmm-create-liquidity.md) en de [CLMM-tutorial](../liquidity-management/raydium-clmm-create-liquidity.md).

### Pool toevoegen in de officiële interface (aanvullend)

1. Open [https://raydium.io/liquidity-pools/](https://raydium.io/liquidity-pools/) (of de liquiditeitsingang in de navigatie van de site) en verbind je wallet. Je kunt rechtsboven via de instellingen van taal wisselen:

<figure><img src="../../.gitbook/assets/en-solaux-raydium-settings-language.png" alt=""><figcaption></figcaption></figure>

2. Kies aanmaken → standaard AMM / CPMM (voor geconcentreerde liquiditeit kies je CLMM; dat is ingewikkelder).

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-pools-page.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-create-pool-type.png" alt=""><figcaption></figcaption></figure>

3. Vul het tokenaantal, het quote-aantal, de openingstijd en de startprijs in → initialiseer en bevestig in je wallet.

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-initial-liquidity.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-start-time.png" alt=""><figcaption></figcaption></figure>

Voor de openingstijd laat Raydium meestal UTC en je lokale tijdzone naast elkaar zien:

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-start-time-calendar.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-clmm-price-range.png" alt=""><figcaption></figcaption></figure>

4. Bewaar de poolgegevens uit de bevestiging.

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-clmm-deposit-amount.png" alt=""><figcaption></figcaption></figure>

### Liquiditeit verwijderen

* Officieel: zoek de standaardpool in Portfolio / Mijn posities en verwijder naar verhouding.

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-portfolio-positions.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (325).png" alt=""><figcaption></figcaption></figure>

* Of gebruik [Liquiditeit verwijderen](https://sol.gtokentool.com/zh-CN/liquidityManagement/remove) van GTokenTool.

Heb je een openingstijd in de toekomst ingesteld, dan zie je je positie mogelijk nog niet vóór die tijd.

## Veelgestelde vragen

### Q: Wat is het voordeel van V3/CPMM ten opzichte van het oude V2?

**A:** Je hoeft meestal geen Market ID zelf aan te maken, de kosten voor poolaanmaak zijn lager en Token-2022 werkt makkelijker. Het nadeel is dat sommige oude tooling er nog niet op is aangepast.

### Q: Ik heb het bevriesrecht niet opgegeven?

**A:** Doe in [Tokenbeheer](https://sol.gtokentool.com/zh-CN/Token/management) eerst afstand van het bevriesrecht en probeer opnieuw; lukt het dan nog niet, wis dan je cache of probeer het met een andere verbinding.

## Verbind met GTokenTool

* **Telegram-community**: [Word lid van de officiële groep](https://t.me/gtokentool)
* **Twitter (X)**: [Volg de laatste updates](https://x.com/gtokentool)
* **Officiële documentatie**: [Lees de GitBook-docs](https://docs.gtokentool.com/)
* **Open source**: [Bezoek de GitHub-repository](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Videotutorials**: [Abonneer je op het YouTube-kanaal](https://www.youtube.com/@GTokenTool)

> **Risicowaarschuwing en disclaimer**
>
> GTokenTool behoudt zich het recht voor deze kennisgeving op elk moment, om welke reden dan ook en naar eigen goeddunken te wijzigen, aan te passen of in te trekken, zonder voorafgaande kennisgeving.
>
> Bovenstaande informatie is alleen bedoeld als algemene informatie. GTokenTool doet geen aanbevelingen en geeft geen garanties met betrekking tot virtuele activa, producten of promoties op dit platform. De prijzen van virtuele activa schommelen sterk en beleggen of handelen in virtuele activa brengt grote risico's met zich mee. **Investeer voorzichtig.**
