---
description: "Maak een PancakeSwap V2-pool aan en doe meteen de eerste aankoop vanaf meerdere wallets: pool en aankopen gaan in hetzelfde blok."
---

# Pool aanmaken en meteen kopen (alleen BNB)

**[Tool openen](https://www.gtokentool.com/nl/createLiquidityAndBuy?chainId=56)** <!-- tool-cta -->

Een token heeft geen prijs zolang er geen handelspaar is: de prijs bestaat alleen in de liquiditeitspool. **Pool aanmaken en meteen kopen** bundelt «V2-liquiditeitspool aanmaken» en «eerste aankoop vanaf meerdere wallets» in één bundle, zodat de pooltransactie en de aankopen van de wallets zo veel mogelijk in hetzelfde blok vallen en bots minder tijd hebben om ertussen te springen.

Je hebt voor dit proces **geen browserwallet nodig**: de pool en de servicekosten worden betaald door de aanmaakwallet waarvan je de privésleutel invult, en de aankoopwallets voeg je toe via een geïmporteerde privésleutel of door ze te genereren. De privésleutel wordt alleen lokaal gebruikt voor het ondertekenen.

## Vereisten

1. Een computer of een telefoon.
2. Een BSC-wallet ([MetaMask installeren](../fu-zhu-xin-xi/metamask-installation.md)).
3. De privésleutel van de aanmaakwallet: die wallet maakt de pool aan en betaalt de servicekosten en de gas.
4. De adressen van TokenA (de waardemunt) en TokenB (je projecttoken) en de aantallen voor de pool.
5. De privésleutels van de wallets die aan de eerste aankoop meedoen, en het aankoopbedrag per wallet.
6. Servicekosten van 0.005 BNB per adres, betaald door de aanmaakwallet; houd per aankoopwallet ongeveer 0.001 BNB aan gas vrij.

## Stappen

### 1. Pagina openen en netwerk controleren

Ga naar [https://www.gtokentool.com/createLiquidityAndBuy?chainId=56](https://www.gtokentool.com/createLiquidityAndBuy?chainId=56) en controleer of het netwerk rechtsboven **BNB Chain** is.

De pagina vraagt geen walletverbinding: de aanmaakwallet voer je in stap 2 in met de privésleutel.

<figure><img src="../.gitbook/assets/en-bz-liqbuy-page.png" alt=""><figcaption><p>Pool aanmaken en meteen kopen: pool en eerste aankopen vanaf meerdere wallets in hetzelfde blok</p></figcaption></figure>

### 2. De privésleutel van de aanmaakwallet invoeren

Vul bij «Privésleutel van de wallet die de liquiditeit aanmaakt» de privésleutel in (64 tekens hexadecimaal, met of zonder 0x).

Daaronder zie je het **walletadres** en het **BNB-saldo** dat bij deze privésleutel hoort. Het aanmaken van de pool, de servicekosten en de gas voor de eigen aankoop van de aanmaakwallet komen uit dit saldo, dus het moet ruim genoeg zijn.

{% hint style="danger" %}
Gebruik een gloednieuwe wallet voor het aanmaken van de pool en geen wallet waar je langdurig bezittingen bewaart. De privésleutel wordt alleen lokaal gebruikt om te ondertekenen; die wordt niet geüpload en niet opgeslagen.
{% endhint %}

<figure><img src="../.gitbook/assets/en-bz-liqbuy-creator-key.png" alt=""><figcaption><p>Voer de privésleutel van de aanmaakwallet in; de pagina toont adres en BNB-saldo</p></figcaption></figure>

### 3. De liquiditeitsparameters invullen

* **TokenA**: de waardemunt, standaard WBNB; kies een gangbare munt uit de lijst of plak direct een ERC-20-contractadres.
* **Aantal TokenA**: hoeveel van de waardemunt je in de pool stopt.
* **Adres TokenB**: het contractadres van je eigen token.
* **Aantal TokenB**: hoeveel projecttokens je in de pool stopt.

Die twee aantallen bepalen de openingsprijs: `aantal TokenA ÷ aantal TokenB` is de startprijs. Na het invullen toont de pagina symbool, decimalen en walletsaldo.

<figure><img src="../.gitbook/assets/en-bz-liqbuy-liquidity-params.png" alt=""><figcaption><p>Adressen van TokenA / TokenB en de aantallen voor de pool invullen</p></figcaption></figure>

### 4. De handelsschakelaar instellen (optioneel)

Heeft het TokenB-contract een methode zonder parameters om de handel te openen (bijvoorbeeld `openTrading`), dan kun je «Handelsschakelaar» aanvinken en de methodenaam invullen. Na het aanmaken van de pool wordt die methode aangeroepen, zodat je de handel niet later handmatig hoeft te openen.

Weet je niet zeker of TokenB zo'n methode heeft, laat de optie dan uit.

<figure><img src="../.gitbook/assets/en-bz-liqbuy-trading-switch.png" alt=""><figcaption><p>Handelsschakelaar: na het aanmaken van de pool roept de tool de methode zonder parameters van TokenB aan om de handel te openen</p></figcaption></figure>

### 5. Aankoopwallets importeren of genereren

Klik in «Aankoopparameters · gereedschap» op «Wallet genereren» of «Wallet importeren»:

* het aankoopbedrag per wallet vul je rechtstreeks in de kolom «Aankoopbedrag» van de tabel; elke rij moet ingevuld zijn;
* zijn de bedragen gelijk, gebruik dan «Gelijk aankoopbedrag» + «Toepassen op alles»;
* houd per wallet ongeveer 0.001 BNB aan gas vrij;
* de servicekosten en de kosten voor het aanmaken van de pool betaalt de aanmaakwallet hierboven; de wallets in de tabel betalen alleen hun eigen aankoop en gas.

<figure><img src="../.gitbook/assets/en-bz-liqbuy-buy-wallets.png" alt=""><figcaption><p>Drie aankoopwallets genereren en per rij het aankoopbedrag invullen</p></figcaption></figure>

### 6. Op «Bevestigen» klikken

Controleer «Totale servicekosten» (0.005 BNB per adres) en het totale aankoopbedrag en klik op «Bevestigen».

De pagina simuleert eerst de hele bundle; zakt er één transactie, dan stopt het daar en kost het niets. Is de simulatie goed, dan wordt lokaal ondertekend en verstuurd:

1. de servicekosten;
2. goedkeuring van TokenB (indien nodig);
3. het aanmaken van de V2-liquiditeitspool;
4. de eerste aankoop per wallet.

Na succes staat bij «Status» **On-chain** en zie je hieronder elke transactie uit deze bundle (bij drie wallets zijn dat er zes); via «Block explorer» open je de hash.

<figure><img src="../.gitbook/assets/en-bz-liqbuy-on-chain.png" alt=""><figcaption><p>Pool en aankopen gelukt: servicekosten, pool en de aankopen van alle wallets zijn in hetzelfde blok opgenomen</p></figcaption></figure>

## Resultaat en belangrijke opmerkingen

* Het aanmaken van de pool en de eerste aankopen van de wallets vallen zo veel mogelijk in hetzelfde blok, zodat je een vroege instap krijgt; dat verkleint de tijdsverschillen, maar garandeert geen bodemprijs.
* De servicekosten zijn 0.005 BNB per adres en worden betaald door de aanmaakwallet; elke aankoopwallet houdt daarnaast gas vrij.
* Voor het aanmaken wordt de hele bundle gesimuleerd; zakt er één transactie, dan stopt het en kost het niets. Pas na een geslaagde simulatie wordt er verstuurd.
* De privésleutel wordt alleen lokaal gebruikt om te ondertekenen en gaat niet naar de server. Gebruik bij voorkeur een gloednieuwe wallet en wissel die na afloop.
* De pagina ondersteunt het BNB Chain-mainnet en -testnet, maar op het testnet is er geen echte service die transacties in hetzelfde blok bundelt; gebruik voor een echte uitgifte het mainnet.

## Veelgestelde vragen (FAQ)

### Q: Waarom mislukt «pool aanmaken en meteen kopen»?

**A:** Meestal omdat de aanmaakwallet te weinig BNB heeft voor de servicekosten, de pool en de gas, of omdat een aankoopwallet te weinig BNB heeft. De pagina geeft aan welke transactie niet doorkwam; tijdens de simulatie kost het niets.

### Q: Hoe worden de servicekosten berekend?

**A:** 0.005 BNB per adres, betaald door de aanmaakwallet; de gas voor de pool en de gas van elke aankoopwallet komen daar nog bij. Je kunt maximaal 46 wallets gebruiken.

### Q: Moeten de aantallen voor de pool in een bepaalde verhouding staan?

**A:** Nee, dat is niet verplicht. Aantal TokenA ÷ aantal TokenB is de startprijs; stel die in op basis van je tokenomics en de openingsprijs die je verwacht.

### Q: Moet ik de handelsschakelaar altijd invullen?

**A:** Alleen als het TokenB-contract een methode zonder parameters heeft om de handel te openen. Is die er niet, laat het veld dan leeg; dat heeft geen invloed op het aanmaken van de pool of de aankopen.

### Q: Werkt deze pagina op het testnet?

**A:** De pagina ondersteunt het BNB Chain-mainnet en -testnet, maar gebruik voor een echte uitgifte het mainnet; op het testnet is er geen echte service die transacties in hetzelfde blok bundelt, dus het gedrag kan afwijken.

### Q: Is de privésleutel veilig?

**A:** De privésleutel wordt alleen lokaal gebruikt om te ondertekenen en gaat niet naar de server. Gebruik een aparte, nieuwe wallet en wissel die na het aanmaken van de pool.

## Volg GTokenTool

* **Telegram-community**: [Word lid van de officiële groep](https://t.me/gtokentool)
* **Twitter (X)**: [Volg ons voor het laatste nieuws](https://x.com/gtokentool)
* **Officiële documentatie**: [Bekijk de GitBook-documentatie](https://docs.gtokentool.com/)
* **Open source**: [Bezoek de GitHub-repository](https://github.com/GTokenTool/GTokenTool-Docs)
* **Videotutorials**: [Abonneer je op het YouTube-kanaal](https://www.youtube.com/@GTokenTool)

> **Risicowaarschuwing en disclaimer**
>
> GTokenTool behoudt zich het recht voor deze aankondiging op elk moment, naar eigen goeddunken en om welke reden dan ook te wijzigen of in te trekken, zonder voorafgaande kennisgeving.
>
> Bovenstaande informatie is uitsluitend bedoeld als algemene informatie. GTokenTool doet geen aanbeveling of garantie met betrekking tot virtuele activa, producten of acties op dit platform. De prijzen van virtuele activa schommelen sterk en het verhandelen ervan brengt grote risico's met zich mee. **Investeer verstandig.**
