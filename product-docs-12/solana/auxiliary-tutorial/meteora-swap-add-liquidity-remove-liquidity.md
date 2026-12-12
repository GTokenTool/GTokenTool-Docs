---
description: "Aanvullende tutorial over het aanmaken en opheffen van DLMM- en DAMM-liquiditeit in de officiële Meteora-interface of via GTokenTool."
---

# Meteora Swap: liquiditeit toevoegen en verwijderen

**[Tool openen](https://sol.gtokentool.com/nl/liquidityManagement/CreatePool)** <!-- tool-cta -->

Meteora levert liquiditeitsinfrastructuur op Solana (met dynamische pools, DLMM enz.). Zodra je een pool hebt aangemaakt, kan je token door aggregators zoals Jupiter worden gerouteerd (of dat gebeurt, hangt af van de regels van Jupiter en de kwaliteit van de pool).

## Vereisten

1. Een Solana-wallet met genoeg doeltokens en quote-tokens (SOL/USDC enz.).
2. Wil je makkelijker door aggregators worden opgenomen, dan moet je aan hun eisen voor onder meer liquiditeitsomvang voldoen (volgens de Jupiter-documentatie).
3. Je kunt ook direct in GTokenTool CreatePool **DLMM** of **DAMM V2** kiezen.

## Stappen

### Aanbevolen: GTokenTool

Open [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool), kies **DLMM** of **DAMM V2** en vul in volgens de bijbehorende tutorial. De platformkosten zijn **0.08 SOL per pool**.

### Officiële interface (aanvullend)

1. Open de Meteora-app: [https://app.meteora.ag](https://app.meteora.ag) (de ingangen per pooltype volgen de navigatie van de site). Zoek Create Pool / pool aanmaken:

<figure><img src="../../.gitbook/assets/en-solaux-meteora-pools-page.png" alt=""><figcaption></figcaption></figure>

2. Kies Create Pool / pool aanmaken en kies het pooltype dat bij je project past (volatiele pool / stablepool enz.; sommige meme-opties vergrendelen de liquiditeit mogelijk permanent, lees de uitleg goed).

<figure><img src="../../.gitbook/assets/en-solaux-meteora-choose-pool-type.png" alt=""><figcaption></figcaption></figure>

3. Kies Base (jouw token) en Quote (SOL/USDC enz.) en voer de starthoeveelheden in om de prijs te bepalen.

<figure><img src="../../.gitbook/assets/en-solaux-meteora-create-pool-form.png" alt=""><figcaption></figcaption></figure>

4. Na bevestiging in je wallet kom je op de poolpagina, waar je met Deposit / Withdraw / Swap beheert.

<figure><img src="../../.gitbook/assets/en-solaux-meteora-pool-page.png" alt=""><figcaption></figcaption></figure>

### Liquiditeit verwijderen

Kies op de officiële poolpagina **Withdraw**, of gebruik [Liquiditeit verwijderen](https://sol.gtokentool.com/zh-CN/liquidityManagement/remove) van GTokenTool (kies bij DAMM V2 enz. het juiste pooltype).

## Veelgestelde vragen

### Q: Is minimaal 500 dollar liquiditeit verplicht?

**A:** Dat was een vuistregel uit oude documentatie om «makkelijker op Jupiter te komen», geen harde on-chain voorwaarde voor poolaanmaak; volg de actuele eisen van Jupiter voor listings en routering.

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
