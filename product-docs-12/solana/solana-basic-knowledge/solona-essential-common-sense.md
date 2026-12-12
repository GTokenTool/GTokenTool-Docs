---
description: "Wat je als beginner op Solana eerst moet weten over pooltypes, rechten, interne pools en het verschil met token maken in één klik."
---

# Essentiële basiskennis voor beginners

**[Tool openen](https://sol.gtokentool.com/nl/liquidityManagement/CreatePool)** <!-- tool-cta -->

Voordat je op Solana tokens en liquiditeit aanmaakt, is het verstandig om de pooltypes, de betekenis van de rechten en het verschil tussen een «interne pool» en «token maken in één klik» te kennen. Dat scheelt een hoop valkuilen.

## Vereisten

1. Een geïnstalleerde wallet (zie de [Phantom-tutorial](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. Een kleine hoeveelheid SOL in je wallet voor netwerkkosten en servicekosten van de tools.
3. Duidelijkheid over wat je wilt: standaard een token uitgeven met een eigen pool, of een interne-poolspelvorm zoals Pump.

## Toelichting

### Gangbare pooltypes (in de Raydium-context)

* **AMM / AMM V4 (vaak V2-standaardpool genoemd)**: hangt samen met een OpenBook-markt; kies je in GTokenTool CreatePool voor AMM V4, dan wordt de markt automatisch aangemaakt. De traditionele route ondersteunt Token-2022 maar beperkt.
* **CPMM**: een nieuwere constant-productpool die meestal **geen** eigen OpenBook-markt nodig heeft en beter werkt met Token-2022.
* **CLMM**: geconcentreerde liquiditeit (vergelijkbaar met het idee achter Uniswap V3), met een instelbaar prijsbereik; de parameters zijn ingewikkelder, maar je kunt ook een «stabieler» market making-bereik instellen.

Op GTokenTool vind je al deze ingangen in [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool).

### Wat doen de rechten?

* **Afstand doen van het updaterecht**: je kunt de metadata, zoals de naam en het logo, niet meer wijzigen.
* **Afstand doen van het bevriesrecht**: je kunt de tokenaccounts van houders niet meer bevriezen; veel DEX'en vragen bij poolaanmaak dat je al afstand hebt gedaan van het bevriesrecht.
* **Afstand doen van het mintrecht**: je kunt geen nieuwe tokens meer minten en de totale supply staat vast.

Na het opgeven is het meestal **niet meer terug te draaien**; denk dus vooraf na.

### Interne pool vs. token maken in één klik

| Type                            | Kapitaalpool                                                                              | Waar de tokens staan            | Controle          |
| ------------------------------- | ----------------------------------------------------------------------------------------- | ------------------------------- | ----------------- |
| Token in een interne pool (zoals Pump) | Meestal geregeld door een protocolcurve of het interne-poolsysteem                 | Het project bezit niet per se vanaf het begin de hele circulerende voorraad | Veel mechanismen beperken je |
| Token maken in één klik (SPL)   | Je moet zelf [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool) | De tokens komen meestal eerst in je eigen wallet | Meer vrijheid in rechten en liquiditeit |

### Moet je bij het toevoegen van liquiditeit de hele supply storten?

Nee. De eerste storting mag een deel van de totale supply zijn; hoeveel je achterhoudt bepaal je zelf (blijf wel binnen je walletsaldo en de totale supply).

### Kan een pool helemaal leeggekocht worden tot 0?

Bij constant product worden de tokens in de pool bij het kopen steeds minder en stijgt de prijs; theoretisch nadert het aantal 0, maar de pool raakt niet «leeggekocht». Maak **geen** tokens over naar het pooladres om het op te laden; een verkeerde overboeking kan verlies opleveren.

### In wiens wallet komt het geld van kopers?

Het aankoopgeld gaat naar de **poolreserves**, niet automatisch naar het adres van het project. Wil het project via liquiditeit geld vrijmaken, dan moet het volgens de regels [liquiditeit verwijderen](../liquidity-management/remove-liquidity.md) (op voorwaarde dat er LP is die niet is verbrand of vergrendeld).

## Veelgestelde vragen

### Q: Hoe voorkom ik dat de liquiditeit wordt weggehaald?

**A:** Je kunt [liquiditeit verbranden](../liquidity-management/burn-liquidity.md) of [LP vergrendelen](../lock/create-lock.md). Die twee betekenen iets anders: verbranden geeft de rechten permanent op, vergrendelen houdt ze tegen tot de einddatum.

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
