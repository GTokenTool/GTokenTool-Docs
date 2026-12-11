---
description: "Veelvoorkomende Program Error-meldingen bij Solana en GTokenTool, met een aanpak per melding."
---

# Veelvoorkomende fouten op de chain

Fouten on-chain komen meestal doordat één instructie mislukt. `Instruction #N Failed` in je wallet of op de pagina betekent dat instructie N is mislukt; hieronder volgt een aantal veelvoorkomende betekenissen.

## Vereisten

1. Kopieer de volledige foutmelding (inclusief het instructienummer).
2. Open de transactiesignatuur op [Solscan](https://solscan.io) en bekijk de logs.
3. Controleer dat het netwerk Mainnet is en dat je walletsaldo voldoende is.

## Veelvoorkomende fouten

### Account is frozen

**Betekenis:** het tokenaccount is bevroren. Zolang er geen afstand is gedaan van het bevriesrecht, kan de partij met dat recht een ATA bevriezen, waardoor overboeken of handelen niet meer lukt.

**Aanpak:** ben je de uitgever, controleer dan of je per ongeluk hebt bevroren; is het account van de tegenpartij bevroren, dan komt er geen transactie tot stand. Wil je na de uitgifte naar een DEX, dan doe je meestal afstand van het bevriesrecht.

### Instruction #N Failed - InvalidInput / null

**Betekenis:** de parameters van instructie N zijn ongeldig of de invoer is leeg.

**Aanpak:** controleer of tokenadres, aantal, pooltype, slippage en openingstijd goed zijn ingevuld; ververs de pagina en probeer opnieuw; dien geen testnetadressen in op mainnet.

### insufficient funds

**Betekenis:** onvoldoende saldo (SOL of een SPL-token).

**Aanpak:** vul SOL aan (servicekosten + huur + priority fee) of het benodigde aantal tokens en dien daarna opnieuw in.

### Overige controles, in deze volgorde

1. Wissel naar de officiële RPC of probeer het later opnieuw (bij drukte ontstaan makkelijk time-outs).
2. Wis de cache van de site (zie de [handleiding cache wissen](../auxiliary-tutorial/gu-ge-liu-lan-qi-qing-chu-huan-cun-jiao-cheng.md)).
3. Controleer of je het juiste pooltype hebt gekozen (bij de verkeerde DEX meldt de tool dat er geen positie is).
4. Stel je vraag in de Telegram-groep en stuur de **transactiesignatuur** en een screenshot mee.

## Veelgestelde vragen

### Q: Hebben de nummers #3 en #5 in een foutmelding een vaste betekenis?

**A:** Het nummer geeft alleen de volgorde van de instructies aan. De oorzaak lees je in het programmalog van die instructie; aan het nummer alleen kun je niets afleiden.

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
