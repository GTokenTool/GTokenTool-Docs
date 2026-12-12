---
description: "Overzicht van verkopen in één klik: wanneer kies je FOUR.MEME, PancakeSwap V2 of PancakeSwap V3, wat het kost en hoe veilig je privésleutel blijft."
---

# Verkopen in één klik (FOUR / V2 / V3)

**[Tool openen](https://www.gtokentool.com/nl/FourSell?chainId=56)** <!-- tool-cta -->

Verkopen in één klik werkt via één ingang, met **FOUR.MEME-internemarkt**, **SWAP(V2)** of **SWAP(V3)** als DEX. Je importeert meerdere wallets, vult per wallet het aantal in dat je wilt verkopen, en goedkeuringen, verkopen en servicekosten worden samen verstuurd zodat ze zo veel mogelijk in hetzelfde blok vallen. Zo drukt één grote verkoop de prijs niet in één keer omlaag.

Welke optie je kiest, hangt af van waar de liquiditeit van je token nu zit. De stappen staan per DEX in deze drie pagina's:

* [FOUR: verkopen in één klik](../kun-bang-zhuan-qu/four-sell.md): het token zit nog op de FOUR.MEME-internemarkt.
* [PancakeSwap V2: verkopen in één klik](../kun-bang-zhuan-qu/pancakeswap-v2-sell.md): het token zit in een standaard V2-pool.
* [PancakeSwap V3: verkopen in één klik](../kun-bang-zhuan-qu/pancakeswap-v3-sell.md): het token zit in een V3-pool met geconcentreerde liquiditeit; je moet dan een fee tier kiezen.

## Vereisten

1. Een computer of een telefoon.
2. Een BSC-wallet ([MetaMask installeren](../fu-zhu-xin-xi/metamask-installation.md)).
3. Het adres van het token dat je wilt verkopen en de DEX waar het op staat: FOUR, V2 of V3.
4. Voor V2/V3 moet je de basisvaluta weten; voor V3 ook de fee tier (0.01% / 0.05% / 0.25% / 1%).
5. De privésleutels van de wallets met het token, en ongeveer 0.001 BNB aan gas per wallet.
6. Servicekosten: tot en met 10 adressen 0.008 BNB per adres, daarboven alles 0.005 BNB per adres, betaald door de eerste wallet.

## Stappen

### 1. Kijk eerst in welke pool het token zit

* Nog op de FOUR.MEME-internemarkt: gebruik FOUR.
* Al gegradueerd naar PancakeSwap V2: gebruik SWAP(V2).
* In een V3-pool met geconcentreerde liquiditeit: gebruik SWAP(V3) en controleer de fee tier.

Kies je de verkeerde DEX, dan leest de pagina geen koers.

### 2. Open de pagina en kies de DEX

Open [https://www.gtokentool.com/FourSell?chainId=56](https://www.gtokentool.com/FourSell?chainId=56) en controleer of het netwerk rechtsboven **BNB Chain** is. De pagina vraagt geen walletverbinding.

<figure><img src="../.gitbook/assets/en-kunbang-sell-00-empty.png" alt=""><figcaption><p>De pagina voor verkopen in één klik: controleer rechtsboven BNB Chain</p></figcaption></figure>

Klik bij «DEX-keuze» op de juiste optie: FOUR.MEME, SWAP(V2) of SWAP(V3).

### 3. Token, basisvaluta en slippage invullen

* Vul het tokencontractadres in en controleer naam, symbool en decimalen.
* Kies bij V2/V3 de basisvaluta; kies bij V3 ook de fee tier.
* Stel de slippage in: de koers van het werkelijke aantal per wallet wordt met die korting het minimumbedrag. Te weinig slippage laat de transactie snel mislukken, te veel kan een slechte prijs opleveren.

### 4. Wallets importeren of genereren

Klik op «Wallet genereren» of «Wallet importeren»:

* **Wallet genereren**: vul een aantal in en genereer; de wallets worden versleuteld in je browser bewaard. Exporteer meteen daarna de privésleutels als back-up.
* **Wallet importeren**: plak per regel één privésleutel.

Houd per wallet minstens 0.001 BNB aan gas vrij.

### 5. Per regel het aantal invullen

Vul in de kolom «Aantal verkopen» per wallet het aantal in:

* Zijn de aantallen gelijk: vul één getal in bij «Gelijk aantal verkopen» en klik op «Toepassen op alles».
* Alles verkopen: klik in die regel op «Max».
* Elke regel moet ingevuld zijn; bij een lege regel noemt de pagina de betreffende wallet.

### 6. Op «Verkopen in één klik» klikken

De pagina haalt achtereenvolgens koersen op → haalt nonces op → simuleert de hele batch → ondertekent lokaal → verstuurt de bundle → wacht op opname in een blok. Zakt er één simulatie, dan stopt het voor het ondertekenen en kost het niets.

Na succes staat bij de status **On-chain** en zie je per wallet de goedkeuring, de verkoop en de servicekosten; via «Block explorer» open je de hash.

## Resultaat en belangrijke opmerkingen

* Verkopen vanaf meerdere adressen in hetzelfde blok verkleint de impact van één grote verkoop op de prijs; het verkleint de impact, maar garandeert niet dat je op de hoogste prijs verkoopt.
* De servicekosten lopen in staffels per adres en worden betaald door de eerste wallet; elke wallet houdt daarnaast gas vrij.
* De privésleutel wordt alleen lokaal gebruikt om te ondertekenen en gaat niet naar de server; gebruik een aparte, nieuwe wallet en wissel die na het verkopen.
* Zakt de simulatie, dan komt er niets on-chain en worden er geen servicekosten afgeschreven; los eerst het saldo, de goedkeuring of de koers op volgens de melding op de pagina.
* Je kunt maximaal 46 wallets gebruiken; de pagina werkt op mainnet en testnet, maar gebruik voor echte acties het mainnet.

## Veelgestelde vragen (FAQ)

### Q: FOUR, V2 of V3?

**A:** Kijk waar de liquiditeit van je token zit: nog op de FOUR-internemarkt kies je FOUR; al gegradueerd naar PancakeSwap V2 kies je SWAP(V2); in een V3-pool met geconcentreerde liquiditeit kies je SWAP(V3).

### Q: Hoe bepaal ik de fee tier bij V3?

**A:** Open de pool van dit token op PancakeSwap en kijk naar de fee (0.01% / 0.05% / 0.25% / 1%); kies op de pagina dezelfde optie. Een verkeerde keuze uit zich meestal als «koers kan niet worden gelezen».

### Q: Hoe worden de servicekosten berekend?

**A:** Tot en met 10 adressen 0.008 BNB per adres, daarboven alles 0.005 BNB per adres, betaald door de eerste wallet; elke wallet houdt daarnaast ongeveer 0.001 BNB aan gas vrij.

### Q: Is de privésleutel veilig?

**A:** De privésleutel wordt alleen lokaal gebruikt om te ondertekenen en gaat niet naar de server. Gebruik bij voorkeur een aparte, nieuwe wallet en wissel die na het verkopen.

### Q: Waarom zit er een goedkeuringstransactie bij?

**A:** Heeft de wallet het token nog niet goedgekeurd voor de bijbehorende route, dan keurt het systeem eerst automatisch goed en verkoopt daarna. Zowel de goedkeuring als de verkoop staat in de resultatenlijst.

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
