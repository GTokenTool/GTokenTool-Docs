---
description: "De 14 EVM-netwerken die GTokenTool ondersteunt, en welke functies op elke keten werken."
---

# Multichain-ondersteuning

De aanmaakpagina en de meeste tools van GTokenTool volgen de netwerkschakelaar bovenaan de pagina: zoals je op BNB Chain werkt, zo werkt het ook op Ethereum, Base, Arbitrum en andere netwerken. De weinige functies die maar op bepaalde ketens beschikbaar zijn, staan hieronder apart.

Hoe je een token maakt en wat je per stap doet, lees je in [standaardtoken](../../chuang-jian-dai-bi/standard-token.md).

## EVM-netwerken (14)

Wissel van netwerk in het menu bovenaan; met `?chainId=` in de adresbalk open je een netwerk direct.

| Netwerk | chainId | Toelichting |
| --- | --- | --- |
| BNB Chain (BSC) | 56 | BEP-20; de hoofdketen voor tokenuitgifte en bijna alle tools |
| Ethereum | 1 | ERC-20 |
| Base | 8453 | Ethereum-L2 van Coinbase |
| Arbitrum One | 42161 | Ethereum-L2 |
| Polygon | 137 | EVM-keten |
| opBNB | 204 | L2 van BNB Chain |
| Core | 1116 | EVM-compatibel |
| X Layer (OKB-keten) | 196 | EVM-netwerk van OKX |
| Conflux eSpace | 1030 | EVM-compatibele omgeving van Conflux |
| ApeChain | 33139 | EVM-keten |
| Morph | 2818 | EVM-keten |
| ARC | 5042 | EVM-keten |
| Robinhood | 4663 | EVM-keten |
| BNB Chain Testnet | 97 | testnet; de tokens hebben geen waarde |

Gas betaal je in de native munt van elke keten. De platformkosten voor deployment verschillen per netwerk en tokentype (standaardtoken: BSC 0.05 BNB, ETH/Base/ARB 0.02 ETH, Core 1 CORE, X Layer 0.2 OKB, Conflux 200 CFX); voor het overige geldt wat de aanmaakpagina toont.

## Welke functies werken op meerdere ketens

Ze volgen de netwerkschakelaar bovenaan en zijn na het wisselen direct bruikbaar:

* Tokenuitgifte en tokenbeheer (7 tokentypes)
* Pools en liquiditeit: V2-liquiditeit toevoegen/verwijderen, liquiditeit aanmaken en kopen
* Batch-tools: bulkverzending, vele-naar-vele-transfer, NFT's in bulk, houderadressen toevoegen, saldo's in bulk controleren, bulkinzameling
* Vergrendelen: tokenlock, LP-lock, lockoverzicht
* Wallet-tools: wallets in bulk genereren, vanity-wallets, saldo opvragen, anonieme transfers, assetmigratie
* On-chain tools: rechtenbeheer, vanity-contractadressen, batchaanroepen, inscripties, tokensnapshot, afbeeldingen uploaden
* Officiële website, IDO, NFT, mining, launchpad

## Functies die alleen op BNB Chain beschikbaar zijn

* **V3-stablepool**: alleen op BNB Chain mainnet en testnet.
* **Interne markt en bundels**: aanmaken, gebundeld kopen en in één klik verkopen bij FOUR / Flap, alleen op BNB Chain mainnet.
* **Marktkapitalisatie-bot, copy trading**: de bot volgt het netwerkmenu en werkt op elke keten; een **marktkapitalisatie-abonnement** sluit je alleen op BNB Chain af en werkt daarna op alle ketens.

Sta je op de verkeerde keten, dan kun je de pagina nog bekijken, maar zijn acties uitgeschakeld of krijg je de vraag om te wisselen.

## Veelgestelde vragen

### Q: Waarom werkt een functie niet meer zodra ik naar een andere keten wissel?

**A:** De V3-stablepool en de interne markt met bundels zijn alleen op BNB Chain beschikbaar; een marktkapitalisatie-abonnement moet je op BNB Chain afsluiten. Alle andere functies volgen de netwerkschakelaar.

### Q: Zijn de kosten na het wisselen van netwerk hetzelfde?

**A:** Nee. De platformkosten voor deployment verschillen per netwerk en tokentype, en ook de gas op de keten verschilt. Wat de pagina toont en wat je in je wallet bevestigt, is bepalend.
