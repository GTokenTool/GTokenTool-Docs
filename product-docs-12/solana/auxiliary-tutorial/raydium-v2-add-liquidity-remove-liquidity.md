---
description: "Aanvullende uitleg over liquiditeit toevoegen en verwijderen in de officiële oude Raydium-interface (V2 / AMM); gebruik bij voorkeur GTokenTool CreatePool."
---

# Raydium V2: liquiditeit toevoegen en verwijderen

**[Tool openen](https://sol.gtokentool.com/nl/Token/management)** <!-- tool-cta -->

Dit artikel beschrijft in grote lijnen hoe je in de **officiële oude liquiditeitsinterface van Raydium** (meestal V2 / standaard AMM genoemd, afhankelijk van de OpenBook-markt) een pool toevoegt en leeghaalt. Gebruik je vooral GTokenTool, dan is de poolaanmaakpagina van het platform de betere route; kosten en stappen volgen de actuele site.

## Vereisten

1. Een Solana-wallet zoals Phantom, op mainnet.
2. De doeltoken moet meestal al **afstand hebben gedaan van het bevriesrecht** (anders kan de officiële poolaanmaak `freeze authority enabled` melden). Dat regel je in [Tokenbeheer](https://sol.gtokentool.com/zh-CN/Token/management).
3. Volg je de officiële oude V2-route, dan heb je meestal eerst een **OpenBook Market ID** nodig. Op GTokenTool gebruik je bij voorkeur [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool) met **AMM V4** (de flow maakt de markt automatisch aan, dus je hoeft de aparte documentatiepagina over het aanmaken en opzoeken van een Market ID niet meer bij te houden).
4. Reserveer de officiële kosten voor poolaanmaak, de markthuur en de netwerkkosten (de bedragen verschillen per Raydium- en OpenBook-configuratie; wat de pagina's tonen, is bepalend).

## Stappen

### Aanbevolen route: pool aanmaken in één flow met GTokenTool

Open [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool), kies **AMM V4** (of CPMM enz.) en volg de bijbehorende tutorial onder [Liquiditeitsbeheer](../liquidity-management/). De servicekosten van het platform zijn **0.08 SOL per pool**.

### Pool toevoegen in de officiële V2-interface (aanvullend)

1. Open met het Market ID bij de hand de liquiditeitspagina's van Raydium (het officiële domein en de ingangen kunnen wijzigen; volg de huidige navigatie op [raydium.io](https://raydium.io); in oude documentatie staat vaak `v2.raydium.io/pools`). Heb je het Market ID niet op tijd opgeslagen, zoek dan in een Solana-explorer op de aanmaakhash en kijk in de transactiedetails:

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-market-id-explorer.png" alt=""><figcaption></figcaption></figure>

2. Verbind je wallet → maak een pool aan → vul het OpenBook Market ID in.

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-pools-connect.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-create-pool-type.png" alt=""><figcaption></figcaption></figure>

3. Stel aan beide kanten de hoeveelheden en de starttijd in → bevestig de initialisatie. Meestal moet je in je wallet **meerdere** transacties goedkeuren; sla je er een over, dan mislukt het geheel.

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-amm-amounts.png" alt=""><figcaption></figcaption></figure>

4. Bewaar het AMM- of pool-ID. Is de openingstijd nog niet bereikt, dan zie je je positie mogelijk nog niet in de interface.

### Liquiditeit verwijderen in de officiële interface

1. Zoek je positie in Raydium onder «Liquiditeit / Portfolio».

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-portfolio-positions.png" alt=""><figcaption></figcaption></figure>

2. Kies verwijderen, voer het aantal of het percentage LP in (MAX is alles) → bevestig in je wallet.

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-pool-position.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-remove-liquidity.png" alt=""><figcaption></figcaption></figure>

Je kunt ook [Liquiditeit verwijderen](https://sol.gtokentool.com/zh-CN/liquidityManagement/remove) van GTokenTool gebruiken (servicekosten **0.005 SOL**).

## Resultaat en belangrijke opmerkingen

* Dat de officiële UI af en toe hapert, is normaal; reageert hij lang niet, ververs dan, wissel van node of stap over op GTokenTool.
* Een pool «vergendelen» doe je op Solana meestal door [LP te verbranden](../liquidity-management/burn-liquidity.md) of [een vergrendeling te maken](../lock/create-lock.md), niet via de aanpak van gecentraliseerde lockplatforms.

## Veelgestelde vragen

### Q: Ik krijg de melding base token freeze authority enabled?

**A:** Doe eerst afstand van het bevriesrecht en maak daarna de pool aan.

### Q: Ik krijg de melding base lot size is zero?

**A:** Het saldo aan de quote-kant is te laag of het aantal te klein; verhoog het aantal quote-tokens.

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
