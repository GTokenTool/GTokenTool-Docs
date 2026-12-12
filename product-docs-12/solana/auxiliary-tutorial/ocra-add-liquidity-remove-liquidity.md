---
description: "Aanvullende uitleg over het aanmaken en opheffen van liquiditeit in de officiële Orca-interface of via GTokenTool."
---

# Orca: liquiditeit toevoegen en verwijderen

**[Tool openen](https://sol.gtokentool.com/nl/liquidityManagement/CreatePool)** <!-- tool-cta -->

Orca is een van de bekendste DEX'en op Solana. Je kunt liquiditeit toevoegen in de officiële Orca-UI, of in GTokenTool [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool) de optie **Orca** kiezen.

## Vereisten

1. Een Solana-wallet; reserveer de platformkosten (GTokenTool **0.08 SOL per pool**) en de account- en netwerkkosten aan de Orca-kant.
2. Saldo van de doeltoken en de quote-token; begrijp wat de parameters van een stablepool en van geconcentreerde liquiditeit betekenen.

## Stappen

### Aanbevolen: GTokenTool

1. Open [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool).
2. Kies **Orca**.
3. Vul volgens de pagina de startprijs en de te storten hoeveelheden in → onderteken. Zie de [Orca-tutorial voor pool aanmaken](../liquidity-management/orca-create-stable-liquidity.md).

### Officiële interface (aanvullend)

1. Open op [https://www.orca.so](https://www.orca.so) de ingang voor liquiditeit of pools (in oude documentatie staat vaak `orca.so/create-pool`) en verbind je wallet. Vul de tokeninfo in:

<figure><img src="../../.gitbook/assets/en-solaux-orca-create-pool-types.png" alt=""><figcaption></figcaption></figure>

2. Kies het handelspaar en het pooltype en voer een hoeveelheid of prijsbereik in.

<figure><img src="../../.gitbook/assets/en-solaux-orca-concentrated-pool-range.png" alt=""><figcaption></figcaption></figure>

3. Bevestig de transactie en bewaar de positiegegevens. Je vindt ze onder liquiditeit / Portfolio:

<figure><img src="../../.gitbook/assets/en-solaux-orca-liquidity-pools.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-orca-portfolio-positions.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-orca-create-position-panel.png" alt=""><figcaption></figcaption></figure>

4. Om op te heffen verlaag je op de positiepagina je liquiditeit of sluit je de positie; wat je wallet bevestigt, is bepalend.

<figure><img src="../../.gitbook/assets/image (315).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (316).png" alt=""><figcaption></figcaption></figure>

## Veelgestelde vragen

### Q: Kan ik een positie delen met een Raydium-pool?

**A:** Nee. Posities van verschillende DEX'en zijn niet uitwisselbaar; kies bij het verwijderen het juiste platform.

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
