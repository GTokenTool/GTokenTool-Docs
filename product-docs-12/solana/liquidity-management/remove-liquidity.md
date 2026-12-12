---
description: "Haal liquiditeit uit directe pools van Raydium, PumpSwap of Meteora; servicekosten 0.005 SOL per keer."
---

# Solana: liquiditeit verwijderen

**[Tool openen](https://sol.gtokentool.com/nl/liquidityManagement/remove)** <!-- tool-cta -->

De tool **liquiditeit verwijderen** van GTokenTool zoekt je directe positie op basis van "tokencontract + quote-token + pooltype" en zet na je handtekening de bijbehorende SOL en tokens terug in je wallet.

De servicekosten van het platform bedragen **0.005 SOL per keer** (op de pagina: `Kosten 0.005 SOL`). Netwerkkosten betaal je apart.

Ondersteund: **Raydium AMM V4, CPMM, CLMM, PumpSwap, Meteora DAMM V2**.

## Vereisten

1. De Solana-wallet met die positie ([installatiehandleiding voor Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)), netwerk **Solana Mainnet**.
2. Reserveer **0.005 SOL** plus de netwerkkosten.
3. Het pooltype en de quote-token (SOL / USDT / USDC) die je bij het aanmaken van de pool hebt gebruikt.

## Stappen

### 1. Open de pagina en verbind je wallet

Open de pagina: [https://sol.gtokentool.com/zh-CN/liquidityManagement/remove](https://sol.gtokentool.com/zh-CN/liquidityManagement/remove)

<figure><img src="../../.gitbook/assets/en-solliq-remove-liquidity.png" alt="Leeg formulier voor liquiditeit verwijderen"><figcaption><p>Liquiditeit verwijderen op Solana (niet verbonden / kosten 0.005 SOL)</p></figcaption></figure>

### 2. Vul het token, de quote-token en het pooltype in

Kies dezelfde **V4 / CP / CL / PS / D2** als bij het aanmaken van de pool en voer het tokencontract en de quote-token in. De tool herkent alleen directe pools met hetzelfde type.

### 3. Bekijk de positie en stel in hoeveel je verwijdert

Nadat de pool-ID, het totale LP-bedrag en jouw LP-saldo zijn getoond:

* AMM / CPMM / PumpSwap: je verwijdert op basis van **LP-aantal**; de snelkeuzes 25/50/75/100% werken ook.
* CLMM / DAMM V2: je verwijdert een percentage van **0–100%**; bij 100% wordt de positie-NFT gesloten.

### 4. Onderteken

Controleer de kosten van **0.005 SOL** en onderteken. Wat je terugkrijgt, komt in de wallet die nu verbonden is. De pagina geeft vooraf geen exacte schatting van de opbrengst; de afwikkeling on-chain is leidend.

## Resultaat en aandachtspunten

* Geen positie gevonden: meestal is de quote-token of het pooltype verkeerd gekozen, of staat de positie op een andere DEX.
* Wil je permanent afstand doen van terugtrekken, gebruik dan [liquiditeit burnen](burn-liquidity.md).
* Voor meerdere PumpSwap-posities kun je [in bulk verwijderen](batch-remove-liquidity.md) gebruiken.

## Veelgestelde vragen

### V: Kan ik vóór het terugtrekken zien hoeveel ik terugkrijg?

**A:** De pagina toont de pool en de LP-informatie; het werkelijke bedrag volgt de verhoudingen in de pool op het moment van afwikkeling.

### V: Wat betaal ik naast 0.005 SOL?

**A:** Netwerkkosten en prioriteitskosten op Solana, betaald door de verbonden wallet.

## Verbind met GTokenTool

* **Telegram-community**: [Word lid van de officiële groep](https://t.me/gtokentool)
* **Twitter (X)**: [Volg de laatste updates](https://x.com/gtokentool)
* **Officiële documentatie**: [Bekijk de GitBook-documentatie](https://docs.gtokentool.com/)
* **Open source**: [Bezoek de GitHub-repository](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Videotutorials**: [Abonneer je op het YouTube-kanaal](https://www.youtube.com/@GTokenTool)

> **Risicowaarschuwing en disclaimer**
>
> GTokenTool behoudt zich het recht voor om deze kennisgeving op elk moment en naar eigen goeddunken, om welke reden dan ook, te wijzigen, aan te passen of in te trekken, zonder voorafgaande kennisgeving.
>
> De informatie hierboven is uitsluitend bedoeld als referentie. GTokenTool doet geen aanbeveling en geeft geen garantie met betrekking tot virtuele activa, producten of promoties op dit platform. De prijzen van virtuele activa schommelen sterk; beleggen en handelen in virtuele activa brengt grote risico's met zich mee. **Beleg voorzichtig.**
