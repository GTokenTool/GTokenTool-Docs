---
description: "Burn de LP-tokens of positie-NFT's van een Raydium-, PumpSwap- of Meteora-pool en doe permanent afstand van je recht om liquiditeit terug te trekken; servicekosten 0.01 SOL."
---

# Solana: liquiditeit burnen

**[Tool openen](https://sol.gtokentool.com/nl/liquidityManagement/burnToken)** <!-- tool-cta -->

Met de tool **liquiditeit burnen** van GTokenTool vernietig je in ondersteunde pools je LP-tokens of positie-NFT's, waarmee je het bijbehorende recht op liquiditeit permanent opgeeft. De reserves blijven in de pool voor de handel, maar het geburnde deel kun je daarna niet meer terugtrekken.

De servicekosten van het platform bedragen **0.01 SOL** (op de pagina: `Kosten 0.01 SOL`). Netwerkkosten op Solana komen daar bovenop.

Ondersteunde pooltypen: **Raydium AMM V4, CPMM, CLMM, PumpSwap, Meteora DAMM V2**.

## Vereisten

1. Een Solana-wallet ([installatiehandleiding voor de Phantom-wallet](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)) met de LP-tokens of positie die je wilt burnen.
2. Reserveer **0.01 SOL** voor de servicekosten plus de netwerkkosten.
3. Je moet weten met welk **pooltype** en welke **quote-token** (SOL / USDT / USDC) je de pool destijds hebt aangemaakt.
4. Controleer of je echt permanent afstand wilt doen van het terugtrekken — dit is onomkeerbaar.

## Stappen

### 1. Open de pagina en verbind je wallet

Open de pagina: [https://sol.gtokentool.com/zh-CN/liquidityManagement/burnToken](https://sol.gtokentool.com/zh-CN/liquidityManagement/burnToken)

Controleer of de taal op Chinees staat en het netwerk op **Solana Mainnet**, en klik op "Connect".

<figure><img src="../../.gitbook/assets/en-solliq-burn-liquidity.png" alt="Leeg formulier voor liquiditeit burnen"><figcaption><p>Liquiditeit burnen (niet verbonden / kosten 0.01 SOL)</p></figcaption></figure>

### 2. Vul het token in en kies quote-token en pooltype

* Voer het **tokencontract** in (een LP- of pooladres werkt ook; de pagina herkent dat automatisch).
* Kies de quote-token: **SOL / USDT / USDC**.
* Kies het pooltype: **V4 / CP / CL / PS / D2** (dit moet hetzelfde zijn als bij het aanmaken van de pool).

### 3. Controleer de positie

Bij een match zie je de pool-ID, informatie over de LP en je saldo. Krijg je te horen dat er geen positie is, controleer dan of je het juiste type en de juiste quote-token hebt gekozen.

### 4. Stel het aantal in en bevestig

* AMM V4 / CPMM / PumpSwap: voer een LP-aantal in dat niet hoger is dan je saldo, of gebruik de snelkeuzes **25% / 50% / 75% / 100%**.
* CLMM / DAMM V2: de positie is een NFT en wordt in zijn geheel geburnd; er is geen veld voor een deel van de positie.

Controleer de kosten van **0.01 SOL**, verstuur en onderteken in je wallet.

{% hint style="danger" %}
Burnen is onomkeerbaar: zodra de LP is vernietigd of de positie-NFT naar het burnadres is gestuurd, kun je die liquiditeit niet terugkrijgen en ontvang je ook geen handelskosten meer.
{% endhint %}

## Resultaat en aandachtspunten

* Burnen is niet hetzelfde als terugtrekken: de reserves blijven in de pool en de prijscurve verandert niet; wat verdwijnt is jouw recht op de LP.
* Wil je alleen je tokens terug, gebruik dan [liquiditeit verwijderen](remove-liquidity.md) en niet burnen.

## Veelgestelde vragen

### V: Wat is het verschil tussen burnen en verwijderen?

**A:** Bij verwijderen gaan SOL en tokens naar verhouding terug naar je wallet; bij burnen vernietig je je LP-recht en krijg je je inleg niet terug. Het is bedoeld om te laten zien dat de liquiditeit er niet uit te halen is.

### V: Kan ik een deel burnen?

**A:** Bij vervangbare LP-pools wel; CLMM / DAMM V2 alleen de hele positie.

### V: Wat kost het?

**A:** **0.01 SOL** servicekosten per keer plus de netwerkkosten.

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
