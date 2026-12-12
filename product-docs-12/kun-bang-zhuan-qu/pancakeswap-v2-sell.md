---
description: "Verkoop tokens uit een PancakeSwap V2-pool vanaf meerdere adressen tegelijk, met een eigen verkoopaantal per adres, in één bundle in hetzelfde blok, zodat één grote verkoop de prijs niet ineens omlaag drukt."
---

# PancakeSwap V2: verkopen in één klik

**[Tool openen](https://www.gtokentool.com/nl/FourSell?chainId=56)** <!-- tool-cta -->

**Verkopen in één klik van GTokenTool** ondersteunt PancakeSwap V2-liquiditeitspools: je importeert meerdere wallets, vult per wallet het aantal in dat je wilt verkopen, en goedkeuringen, verkopen en servicekosten worden samen verstuurd zodat ze zo veel mogelijk in hetzelfde blok vallen.

Deze route is bedoeld voor tokens die al naar PancakeSwap V2 zijn gegradueerd of die altijd al in een V2-pool handelden. Zit je token nog op de FOUR.MEME-internemarkt, gebruik dan [FOUR: verkopen in één klik](four-sell.md); voor een PancakeSwap V3-pool met geconcentreerde liquiditeit gebruik je [PancakeSwap V3: verkopen in één klik](pancakeswap-v3-sell.md).

## Vereisten

1. Een computer of een telefoon.
2. Een BSC-wallet ([MetaMask installeren](../fu-zhu-xin-xi/metamask-installation.md)).
3. Het adres van het token dat je wilt verkopen, en de basisvaluta waarmee het in PancakeSwap V2 een paar vormt (meestal WBNB of USDT).
4. De privésleutels van de wallets met het token, en het BNB dat je per wallet voor gas vrijhoudt.

## Stappen

### 1. Pagina openen en netwerk controleren

Ga naar `https://www.gtokentool.com/FourSell?chainId=56` en controleer of het netwerk rechtsboven **BNB Chain** is.

Deze pagina vraagt geen walletverbinding: de wallets voeg je toe door een privésleutel te importeren of door ze direct te genereren.

<figure><img src="../.gitbook/assets/kunbang-sell-00-empty.png" alt=""><figcaption><p>De pagina voor verkopen in één klik: controleer rechtsboven BNB Chain</p></figcaption></figure>

### 2. Tokenadres invullen en SWAP(V2) kiezen

Vul het tokencontractadres in, controleer of de getoonde tokennaam, het symbool en de decimalen kloppen en klik bij «DEX-keuze» op **SWAP(V2)**.

<figure><img src="../.gitbook/assets/kunbang-v2-sell-01.png" alt=""><figcaption><p>SWAP(V2) kiezen, tokenadres en basisvaluta invullen</p></figcaption></figure>

### 3. Basisvaluta kiezen

«Kies basisvaluta» staat standaard op WBNB; je kunt ook een gangbare munt uit de lijst kiezen of direct het contractadres van de basisvaluta plakken.

Een verkeerde basisvaluta betekent dat de pool niet wordt gevonden: de pagina meldt dan «koers kan niet worden gelezen». Controleer eerst met welke munt dit token op PancakeSwap V2 daadwerkelijk een pool vormt (WBNB, USDT, BUSD enz.) en kies die. Pas bij «Er is een pool voor dit token gevonden op SWAP(V2)» werkt de route.

### 4. Slippage instellen

«Slippage» staat standaard op 10%: de koers van het werkelijke aantal per wallet wordt met die korting het minimumbedrag. Te weinig slippage laat de transactie snel mislukken, te veel kan een slechtere prijs opleveren.

### 5. Wallets importeren of genereren

Klik op «Wallet genereren» of «Wallet importeren» om het walletbeheer te openen:

* **Wallet genereren**: vul een aantal in en klik op «Genereren»; de wallets worden versleuteld in je browser bewaard. Exporteer meteen daarna de privésleutels als back-up.
* **Wallet importeren**: plak per regel één privésleutel.

Houd per wallet minstens 0.001 BNB aan gas vrij.

<figure><img src="../.gitbook/assets/kunbang-v2-sell-02.png" alt=""><figcaption><p>Walletbeheer: privésleutels importeren of nieuwe wallets genereren</p></figcaption></figure>

### 6. Per regel het verkoopaantal invullen

Vul in de kolom «Aantal verkopen (symbool)» per wallet het aantal in:

* zijn de aantallen gelijk, vul dan één getal in bij «Gelijk aantal verkopen» en klik op «Toepassen op alles»;
* wil je alles verkopen, klik dan in die regel op «Max»;
* elke regel moet ingevuld zijn; bij een lege regel noemt de pagina de betreffende wallet.

<figure><img src="../.gitbook/assets/kunbang-v2-sell-03.png" alt=""><figcaption><p>Drie wallets met een eigen verkoopaantal; de servicekosten worden per staffel opgeteld</p></figcaption></figure>

### 7. Op «Verkopen in één klik» klikken

Na het klikken doet de pagina achtereenvolgens **koersen ophalen → nonces ophalen → de hele batch simuleren → lokaal ondertekenen → de bundle versturen → wachten op opname**. Zakt er één simulatie, dan stopt het voor het ondertekenen en kost het niets.

Na succes staat bij «Status» **On-chain** en zie je per wallet de goedkeuring en de verkoop, plus de servicekosten die de eerste wallet betaalt; elke hash open je via «Block explorer».

<figure><img src="../.gitbook/assets/kunbang-v2-sell-04.png" alt=""><figcaption><p>Verkocht: goedkeuringen, verkopen en servicekosten zijn samen in een blok opgenomen</p></figcaption></figure>

## Resultaat en belangrijke opmerkingen

* Verkopen vanaf meerdere adressen in hetzelfde blok verkleint de impact van één grote verkoop op de prijs; een topprijs wordt niet gegarandeerd.
* De servicekosten zijn 0.008 BNB per adres (≤10 adressen); bij meer dan 10 adressen geldt voor alles 0.005 BNB per adres, betaald door de eerste wallet. Elke wallet houdt daarnaast ongeveer 0.001 BNB aan gas vrij.
* De basisvaluta moet overeenkomen met de V2-pool van het token, anders wordt er geen koers gelezen; V2 is een standaardpool met vaste fee.
* Zakt de simulatie, dan komt er niets on-chain en worden er geen servicekosten afgeschreven; los eerst het saldo, de goedkeuring of de koers op.
* De privésleutel wordt alleen lokaal gebruikt om te ondertekenen; gebruik aparte, nieuwe wallets en wissel die na het verkopen.

## Veelgestelde vragen (FAQ)

### Q: V2 of V3?

**A:** Kijk in wat voor pool de liquiditeit van het token zit. PancakeSwap V2 is een standaardpool met vaste fee, V3 is een pool met geconcentreerde liquiditeit die per fee tier verschilt; kies je op de pagina de verkeerde DEX, dan wordt er geen koers gelezen.

### Q: Welke basisvaluta vul ik in?

**A:** De andere munt waarmee dit token in de V2-pool een paar vormt. Meestal is dat WBNB, soms USDT of BUSD; weet je het niet zeker, kijk dan op de tokenpagina van PancakeSwap naar het handelspaar.

### Q: Waarom zit er een goedkeuringstransactie bij?

**A:** Heeft de wallet het token nog niet goedgekeurd voor de V2-route, dan keurt het systeem eerst automatisch goed en verkoopt daarna; zowel de goedkeuring als de verkoop staat in de resultatenlijst.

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
