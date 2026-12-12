---
description: "Kies Raydium CLMM op de pagina voor het aanmaken van liquiditeit en werk met geconcentreerde liquiditeit; servicekosten 0.08 SOL per pool."
---

# Solana: liquiditeit toevoegen voor stablecoins (CLMM)

**[Tool openen](https://sol.gtokentool.com/nl/liquidityManagement/CreatePool)** <!-- tool-cta -->

De tool **liquiditeitspool aanmaken** van GTokenTool brengt het aanmaken van pools op meerdere platforms samen op één pagina: je verbindt je wallet, kiest pooltype "**CLMM stable pool**", vult het tokenpaar en de bedragen (of de prijs) in en ondertekent; daarna staat alles on-chain. De ingang is nu overal [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool), en deze pagina gaat alleen over de werkwijze voor de **CLMM stable pool**. De servicekosten van het platform bedragen **0.08 SOL per pool** (één keer, bij het aanmaken). Daarnaast rekenen we on-chain de kosten van het platform en de accountrente: officieel ongeveer **0.15 SOL**, reserveer bij voorkeur ongeveer **0.25 SOL**. Raydium **CLMM** (geconcentreerde liquiditeit). Geschikt om liquiditeit te bieden rond een gekozen prijsbereik; een pool met één token (alleen het doeltoken storten) is mogelijk.

## Videotutorial

{% embed url="https://youtu.be/cGobK9dgxZ4" %}

## Vereisten

1. Een Solana-wallet ([installatiehandleiding voor de Phantom-wallet](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)), verbonden met **Solana Mainnet**.
2. Reserveer in je wallet de servicekosten van **0.08 SOL per pool** plus de hieronder genoemde kosten voor het aanmaken on-chain; houd ook wat SOL over voor de netwerkkosten.
3. Het **doeltoken** dat je in de pool wilt stoppen (fungible SPL of Token-2022; NFT's kunnen geen pool vormen) en een saldo van de quote-token.
4. De officiële aanmaakkosten voor CLMM zijn ongeveer **0.15 SOL**; reserveer in totaal ongeveer **0.25 SOL** plus de 0.08 SOL platformkosten. De pagina is leidend.
5. Een stabiele verbinding (gebruik indien nodig een VPN of versneller).

## Stappen

### 1. Open de pagina en verbind je wallet

Open de pagina: [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool)

Controleer rechtsboven of de taal op Chinees staat en het netwerk op **Solana Mainnet**, en klik op "Connect" om de wallet met je tokens te verbinden.

<figure><img src="../../.gitbook/assets/en-solliq-createpool-clmm-stable.png" alt="CreatePool CLMM, leeg formulier"><figcaption><p>Liquiditeitspool aanmaken · Raydium CLMM stable pool (kosten: 0.08 SOL per pool)</p></figcaption></figure>

### 2. Kies pooltype "CLMM stable pool"

Kies boven aan de pagina **CLMM stable pool** bij de pooltypen. Elk type hoort bij een andere DEX of een ander poolcontract; posities zijn niet uitwisselbaar.

Bij CLMM vul je de **beginprijs** en het te storten bedrag in, en moet je het prijsbereik begrijpen: alleen zolang de prijs binnen jouw bereik valt, ontvang je handelskosten.

### 3. Kies het tokenpaar en vul de parameters in

* **Beginprijs**: hoeveel quote-token één doeltoken waard is
* **Te storten bedrag**: volgens de vereisten op de pagina; je kunt een pool met één token kiezen en alleen het doeltoken storten
* **Feeniveau**: kies uit de niveaus die de pagina aanbiedt

### 4. Controleer de kosten, klik op aanmaken en onderteken

In de kostenregel op de pagina staan de servicekosten (**0.08 SOL per pool**). Controleer de beginprijs en de bedragen en klik op de knop om aan te maken of te bevestigen; onderteken daarna in je wallet.

{% hint style="warning" %}
Na het aanmaken is de pool direct verhandelbaar. Gebruik de eerste keer alleen geld dat je kunt missen; heeft een Token-2022 een extensie die het platform niet ondersteunt, dan blokkeert de pagina dat vóór het ondertekenen.
{% endhint %}

\### 5. Bewaar de poolgegevens

Bewaar na het aanmaken het **pooladres** en de transactiehandtekening, controleer of je wallet de LP-tokens of de positie-NFT heeft ontvangen en denk pas daarna aan extra liquiditeit toevoegen, vergrendelen of burnen.

## Resultaat en aandachtspunten

* De servicekosten bedragen **0.08 SOL** per pool, plus de kosten voor het aanmaken on-chain en de netwerkkosten.
* Een pool aanmaken is geen permanente vergrendeling: later kun je met [liquiditeit verwijderen](remove-liquidity.md) terugtrekken; wil je laten zien dat het er "niet uit te halen" is, gebruik dan [liquiditeit burnen](burn-liquidity.md) of [een lock aanmaken](../lock/create-lock.md).
* Een positie die je op platform A hebt aangemaakt, is op platform B niet te vinden.

## Veelgestelde vragen

### V: Wat kost het aanmaken van een liquiditeitspool?

**A:** Het platform rekent één keer **0.08 SOL per pool** aan servicekosten. Daar komen de kosten en rente voor het aanmaken on-chain bij de gekozen DEX en de netwerkkosten bij; zie "Vereisten" op deze pagina en de uitleg online.

### V: Wordt Token-2022 ondersteund?

**A:** Fungible SPL en Token-2022 worden ondersteund, maar elk handelsplatform accepteert alleen extensies van zijn whitelist; niet-ondersteunde extensies worden vóór het aanmaken geweigerd. NFT's (decimals 0, totale voorraad 1) kunnen geen pool vormen.

### V: Moet ik eerst een OpenBook-market-ID aanmaken?

**A:** Bij **AMM V4** maakt het aanmaakproces die automatisch aan, dus je hoeft geen market-ID in te vullen. CPMM / CLMM / DLMM / DAMM V2 / PumpSwap / Orca gebruiken geen OpenBook-market.

### V: Zet een pool mijn tokens permanent vast?

**A:** Nee. Je krijgt LP-tokens of een positie-NFT en kunt de liquiditeit later verwijderen. Alleen burnen of een vergrendelingstool beperkt het terugtrekken.

### V: Wat is een pool met één token?

**A:** Daarmee stort je eerst alleen het doeltoken binnen een begrensd prijsbereik; de andere kant ontstaat door de handel. Het kost minder kapitaal, maar de opzet leunt erop dat de prijs in het bereik blijft.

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

