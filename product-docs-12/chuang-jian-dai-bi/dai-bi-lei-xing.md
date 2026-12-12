---
description: "De 7 tokentypes van GTokenTool vergeleken: mechanisme, geschikte projecten en advies. Standaard, «zwart gat»-dividend, marketing-terugvloei, dividend voor houders, LP-dividend, samengestelde rente en NFT-dividend."
---

# Tokentypes (7)

Je kiest het type één keer in «Tokentype kiezen» op de aanmaakpagina; het type bepaalt hoe het contract transacties afhandelt en hoe de kosten zijn opgebouwd. Kies je verkeerd, dan moet je opnieuw deployen. Loop daarom eerst de tabel hieronder langs.

## Videotutorial

{% embed url="https://youtu.be/ez5duspVQEc" %}

| Type | Mechanisme | Geschikt voor | BSC-kosten | Let op |
| --- | --- | --- | --- | --- |
| [Standaardtoken](../evm/start/duo-lian-zhi-chi.md) | Geen transactiekosten, geen extra mechanismen; een schoon contract | Projecten die een universeel contract willen en alles zelf regelen | 0.05 BNB | Wallets, DEX'en en block explorers herkennen het als standaardtoken |
| [«Zwart gat»-dividend](black-hole-dividends.md) | Transactiekosten gaan naar het zwarte-gatadres en worden geburnd; dat geeft gewicht aan het dividend voor houders | Wie een deflatoir model wil en handelsvolume wil laten terugvloeien naar houders | 0.01 BNB; per transactie 0.25% | Complexe logica, hogere gas per transactie; niet aan te raden op ketens met dure gas |
| [Marketing-terugvloei](liquidity-generator-token.md) | Transactiekosten vloeien terug naar het marketingwallet, dat automatisch bijkoopt om de liquiditeit aan te vullen | Wie een langlopend promotiebudget en doorlopend werkkapitaal nodig heeft | 0.05 BNB | Aan- en verkooptarief zijn apart instelbaar |
| [Dividend voor houders](baby-token.md) | Keert transactiekosten naar rato van het houdersbelang uit in een gangbaar token | Communityprojecten die lang vasthouden willen belonen | 0.05 BNB | Drempel en minimale houding instelbaar; hogere gas |
| [Pool toevoegen (LP-dividend)](add-pool-lp-dividend-token.md) | Transactiekosten gaan naar rato naar de LP-houders | Wie de pool dieper wil maken en de slippage wil verlagen | 0.05 BNB | Gebruikers moeten eerst liquiditeit toevoegen, anders is er geen LP om te verdelen |
| [Samengestelde rente](interest-bearing-token.md) | Je saldo groeit automatisch door rente op rente | Wie lang vasthoudt en niet snel wil verkopen | 0.05 BNB | Parameters aanpasbaar tot de rente start, daarna vergrendeld; zonder rente geen uitkering, later aan te zetten |
| [NFT-dividend + LP-dividend](nft-dividend-token.md) | Transactiekosten gaan tegelijk naar NFT-houders en naar LP's | Een bestaande NFT-community die NFT en token wil koppelen | 0.05 BNB | Er moet eerst een NFT-contract zijn; de weging tussen NFT en LP is instelbaar |

De bedragen gelden voor een standaardtoken op BSC. Op ETH, Base en Arbitrum is dat 0.02 ETH, op X Layer 0.2 OKB, op Core 1 CORE; voor andere ketens en andere types geldt wat de aanmaakpagina toont. Gas op de keten komt daar nog bij. Welke van de 7 types per keten echt beschikbaar zijn, zie je op de aanmaakpagina.

## Zo kies je: drie vragen

1. **Heb je transactiekosten nodig?** Nee? Kies dan standaardtoken: het contract is eenvoudiger en latere tools leggen minder beperkingen op.
2. **Aan wie gaat het geld?** Naar houders: dividend voor houders. Naar promotie: marketing-terugvloei. Een diepere pool: LP-dividend. Deflatie: «zwart gat»-dividend.
3. **Heb je nog andere assets?** Met een NFT-community kun je NFT-dividend toevoegen; wil je rente op rente, kies dan samengestelde rente.

## De tarieven zijn geen platformprovisie

De 0.25% die het «zwart gat»-dividend per transactie inhoudt, wordt door het tokencontract uitgevoerd; dat staat los van de servicekosten van het platform. Die servicekosten worden één keer bij de deployment geïnd; het exacte bedrag staat in [servicekosten](../fu-wu-fei-yong.md).

## Veelgestelde vragen

### Q: Kan ik het tarief later nog aanpassen als ik een type met kosten heb gekozen?

Dat hangt ervan af of het contract van dat type een wijzigingsoptie heeft; de aanmaakpagina geeft dat aan. Bij types zonder zo'n optie staat het tarief bij de deployment vast.

### Q: Wanneer worden de parameters van een rentetoken vergrendeld?

Vóór de start van de rente kun je de uitkeringsparameters aanpassen; zodra de rente loopt, liggen ze vast. Rente uitzetten stopt alleen de opbouw; je kunt hem later weer aanzetten.

### Q: Kan ik op één keten zowel een standaardtoken als een dividendtoken uitgeven?

Ja. Dat zijn twee losse deployments met twee onafhankelijke contracten, en per deployment betaal je één keer servicekosten.

### Q: Hoe combineer ik type en keten?

De types werken op elke EVM-keten en de flow is overal gelijk. Kies eerst je type op deze pagina en daarna je keten en ingang in [de handleidingen voor token maken per keten](biao-zhun-dai-bi/README.md).

