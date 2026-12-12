---
description: "Verkoop tokens uit een PancakeSwap V3-pool met geconcentreerde liquiditeit vanaf meerdere adressen tegelijk, met een eigen verkoopaantal per adres, in één bundle in hetzelfde blok."
---

# PancakeSwap V3: verkopen in één klik

**[Tool openen](https://www.gtokentool.com/nl/FourSell?chainId=56)** <!-- tool-cta -->

**Verkopen in één klik van GTokenTool** ondersteunt PancakeSwap V3-pools met geconcentreerde liquiditeit: je importeert meerdere wallets, vult per wallet het aantal in dat je wilt verkopen, en goedkeuringen, verkopen en servicekosten worden samen verstuurd zodat ze zo veel mogelijk in hetzelfde blok vallen.

Het verschil met V2 is dat **hetzelfde handelspaar meerdere fee tiers heeft** (0.01%, 0.05%, 0.25%, 1%); bij het verkopen moet je de fee tier van de werkelijke pool kiezen, anders wordt er geen koers gelezen. Zit je token nog op de FOUR.MEME-internemarkt, gebruik dan [FOUR: verkopen in één klik](four-sell.md); voor een standaard V2-pool gebruik je [PancakeSwap V2: verkopen in één klik](pancakeswap-v2-sell.md).

## Vereisten

1. Een computer of een telefoon.
2. Een BSC-wallet ([MetaMask installeren](../fu-zhu-xin-xi/metamask-installation.md)).
3. Het adres van het token dat je wilt verkopen, de bijbehorende basisvaluta en de fee tier van de V3-pool waarin het token zit.
4. De privésleutels van de wallets met het token, en het BNB dat je per wallet voor gas vrijhoudt.

## Stappen

### 1. Pagina openen en netwerk controleren

Ga naar `https://www.gtokentool.com/FourSell?chainId=56` en controleer of het netwerk rechtsboven **BNB Chain** is. Deze pagina vraagt geen walletverbinding.

<figure><img src="../.gitbook/assets/kunbang-sell-00-empty.png" alt=""><figcaption><p>De pagina voor verkopen in één klik: controleer rechtsboven BNB Chain</p></figcaption></figure>

### 2. Tokenadres invullen en SWAP(V3) kiezen

Vul het tokencontractadres in en controleer tokennaam, symbool en decimalen; klik bij «DEX-keuze» op **SWAP(V3)**.

<figure><img src="../.gitbook/assets/kunbang-v3-sell-01.png" alt=""><figcaption><p>SWAP(V3) kiezen, basisvaluta en fee tier instellen</p></figcaption></figure>

### 3. Basisvaluta kiezen

«Kies basisvaluta» staat standaard op WBNB; je kunt ook een gangbare munt uit de lijst kiezen of direct het adres van de basisvaluta plakken.

De basisvaluta moet overeenkomen met de V3-pool waarin het token daadwerkelijk zit; klopt die niet, dan meldt de pagina dat de koers niet kan worden gelezen.

### 4. Fee tier kiezen

Kies bij «Fee Tier» de fee tier van de pool: **0.01% / 0.05% / 0.25% / 1%**.

Hetzelfde handelspaar kan in meerdere fee tiers een pool hebben, maar de liquiditeit zit meestal in één daarvan. Kies je de verkeerde, dan wordt er geen koers gelezen; pas bij «Er is een pool voor dit token gevonden op SWAP(V3)» werkt de route.

Weet je de fee tier niet, kijk dan op de tokenpagina van PancakeSwap naar de fee van de pool.

### 5. Slippage instellen

«Slippage» staat standaard op 10%: de koers van het werkelijke aantal per wallet wordt met die korting het minimumbedrag. In een V3-pool met geconcentreerde liquiditeit kan de prijs sneller bewegen; bij een dunne pool kun je de slippage iets ruimer zetten, maar zet die niet extreem hoog om de verkoop door te drukken.

### 6. Wallets importeren of genereren

Klik op «Wallet genereren» of «Wallet importeren»:

* **Wallet genereren**: vul een aantal in en klik op «Genereren»; de wallets worden versleuteld op je computer bewaard. Exporteer meteen daarna de privésleutels als back-up;
* **Wallet importeren**: per regel één privésleutel.

Houd per wallet minstens 0.001 BNB aan gas vrij.

<figure><img src="../.gitbook/assets/kunbang-v3-sell-02.png" alt=""><figcaption><p>Walletbeheer: privésleutels importeren of nieuwe wallets genereren</p></figcaption></figure>

### 7. Per regel het verkoopaantal invullen

Vul in de kolom «Aantal verkopen (symbool)» per wallet het aantal in; bij gelijke aantallen gebruik je «Toepassen op alles» en om alles te verkopen klik je in die regel op «Max». Elke regel moet ingevuld zijn.

<figure><img src="../.gitbook/assets/kunbang-v3-sell-03.png" alt=""><figcaption><p>Drie wallets met een eigen verkoopaantal; de servicekosten worden per staffel opgeteld</p></figcaption></figure>

### 8. Op «Verkopen in één klik» klikken

Na het klikken doet de pagina achtereenvolgens **koersen ophalen → nonces ophalen → de hele batch simuleren → lokaal ondertekenen → de bundle versturen → wachten op opname**. Zakt de simulatie, dan stopt het voor het ondertekenen en kost het niets.

Na succes staat bij «Status» **On-chain** en zie je per wallet de goedkeuring en de verkoop, plus de servicekosten die de eerste wallet betaalt.

<figure><img src="../.gitbook/assets/kunbang-v3-sell-04.png" alt=""><figcaption><p>Verkocht: goedkeuringen, verkopen en servicekosten zijn samen in een blok opgenomen</p></figcaption></figure>

## Resultaat en belangrijke opmerkingen

* Verkopen vanaf meerdere adressen in hetzelfde blok verkleint de impact van één grote verkoop op de prijs; een topprijs wordt niet gegarandeerd.
* De servicekosten zijn 0.008 BNB per adres (≤10 adressen); bij meer dan 10 adressen geldt voor alles 0.005 BNB per adres, betaald door de eerste wallet. Elke wallet houdt daarnaast ongeveer 0.001 BNB aan gas vrij.
* Bij V3 moet je de juiste fee tier kiezen (0.01% / 0.05% / 0.25% / 1%); anders wordt er geen koers gelezen.
* Zakt de simulatie, dan komt er niets on-chain en worden er geen servicekosten afgeschreven; zet bij een dunne pool de slippage iets ruimer, maar niet extreem hoog.
* De privésleutel wordt alleen lokaal gebruikt om te ondertekenen; gebruik aparte, nieuwe wallets en wissel die na het verkopen.

## Veelgestelde vragen (FAQ)

### Q: Hoe bepaal ik de fee tier?

**A:** Open de poolpagina van dit token op PancakeSwap en kijk naar de fee (0.01%, 0.05%, 0.25% of 1%); kies op de pagina dezelfde optie. Een verkeerde keuze uit zich meestal als «koers kan niet worden gelezen».

### Q: V3 of V2?

**A:** Kijk in wat voor pool de liquiditeit van het token zit. V3 is een pool met geconcentreerde liquiditeit die per fee tier verschilt, V2 is een standaardpool met vaste fee. Kies je de verkeerde DEX, dan wordt er geen koers gelezen.

### Q: Waarom zit er een goedkeuringstransactie bij?

**A:** Heeft de wallet het token nog niet goedgekeurd voor de V3-route, dan keurt het systeem eerst automatisch goed en verkoopt daarna; zowel de goedkeuring als de verkoop staat in de resultatenlijst.

### Q: Hoe worden de servicekosten berekend?

**A:** Tot en met 10 adressen 0.008 BNB per adres, daarboven alles 0.005 BNB per adres, betaald door de eerste wallet; elke wallet houdt daarnaast ongeveer 0.001 BNB aan gas vrij.

### Q: Is de privésleutel veilig?

**A:** De privésleutel wordt alleen lokaal gebruikt om te ondertekenen en gaat niet naar de server. Gebruik bij voorkeur een aparte, nieuwe wallet en wissel die na het verkopen.

## Volg GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram-community**: [Word lid van de officiële groep](https://t.me/gtokentool)
* **Twitter (X)**: [Volg ons voor het laatste nieuws](https://x.com/gtokentool)
* **Officiële documentatie**: [Bekijk de Gitbook-documentatie](https://docs.gtokentool.com/)
* **Open source**: [Bezoek de GitHub-repository](https://github.com/GTokenTool/GTokenTool-Docs)
* **Videotutorials**: [Abonneer je op het YouTube-kanaal](https://www.youtube.com/@GTokenTool)

> Risicowaarschuwing en disclaimer
>
> GTokenTool behoudt zich het recht voor deze aankondiging op elk moment, naar eigen goeddunken en om welke reden dan ook te wijzigen of in te trekken, zonder voorafgaande kennisgeving.
>
> Bovenstaande informatie is uitsluitend bedoeld als algemene informatie. GTokenTool doet geen aanbeveling of garantie met betrekking tot virtuele activa, producten of acties op dit platform. De prijzen van virtuele activa schommelen sterk en het verhandelen ervan brengt grote risico's met zich mee. **Investeer verstandig.**
