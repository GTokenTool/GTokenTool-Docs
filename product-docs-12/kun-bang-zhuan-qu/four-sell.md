---
description: "Verkoop FOUR.MEME-internemarkttokens vanaf meerdere adressen tegelijk, met een eigen verkoopaantal per adres, in één bundle in hetzelfde blok, zodat één grote verkoop de prijs niet ineens omlaag drukt."
---

# FOUR: verkopen in één klik

**[Tool openen](https://www.gtokentool.com/nl/FourSell?chainId=56)** <!-- tool-cta -->

**Verkopen in één klik van GTokenTool** zet de tokens van meerdere wallets in dezelfde batch: je vult per wallet het aantal in dat je wilt verkopen, en goedkeuringen, verkopen en servicekosten worden samen verstuurd zodat ze zo veel mogelijk in hetzelfde blok vallen. Deze pagina gaat over tokens op de FOUR.MEME-internemarkt; is je token al gegradueerd naar PancakeSwap, gebruik dan [PancakeSwap V2: verkopen in één klik](pancakeswap-v2-sell.md) of [PancakeSwap V3: verkopen in één klik](pancakeswap-v3-sell.md).

## Vereisten

1. Een computer of een telefoon.
2. Een BSC-wallet ([MetaMask installeren](../fu-zhu-xin-xi/metamask-installation.md)).
3. Het adres van het FOUR.MEME-token dat je wilt verkopen, terwijl het token nog op de internemarkt handelt.
4. De privésleutels van de wallets met het token, en het BNB dat je per wallet voor gas vrijhoudt.

## Stappen

### 1. Pagina openen en netwerk controleren

Ga naar `https://www.gtokentool.com/FourSell?chainId=56` en controleer of het netwerk rechtsboven **BNB Chain** is.

Deze pagina vraagt **geen walletverbinding**: de wallets voeg je toe door een privésleutel te importeren of door ze direct te genereren; de privésleutel blijft op je eigen computer.

<figure><img src="../.gitbook/assets/kunbang-sell-00-empty.png" alt=""><figcaption><p>De pagina voor verkopen in één klik: controleer rechtsboven BNB Chain</p></figcaption></figure>

### 2. Tokenadres invullen en FOUR.MEME kiezen

Vul bij «Tokenadres» het contractadres in van het token dat je wilt verkopen. Zodra het contract is uitgelezen, zie je daaronder de **tokennaam, het symbool en de decimalen**, zodat je kunt controleren of je het juiste token hebt.

Klik daarna bij «DEX-keuze» op **FOUR.MEME**. De pagina controleert of dit token op FOUR.MEME nog een actieve pool op de internemarkt heeft; pas bij «Er is een pool voor dit token gevonden op FOUR.MEME» werkt deze route.

Krijg je de melding «Dit token is al gegradueerd van FOUR.MEME», dan is de internemarkt gesloten; kies dan **SWAP(V2)** of **SWAP(V3)**.

<figure><img src="../.gitbook/assets/kunbang-four-sell-01.png" alt=""><figcaption><p>Tokenadres invullen, FOUR.MEME kiezen en controleren of de pool beschikbaar is</p></figcaption></figure>

### 3. Slippage instellen

«Slippage» staat standaard op 10% en bepaalt het minimumbedrag dat elke wallet accepteert: de koers wordt met die korting het minimum, en daaronder wordt er niet verkocht.

Meme-tokens bewegen sterk; te weinig slippage laat de verkoop snel mislukken. Zet de slippage om de verkoop door te drukken ook niet bijna op 100%, want dan kun je tegen een slechte prijs verkopen.

### 4. Wallets importeren of genereren

Klik op «Wallet genereren» of «Wallet importeren» om het walletbeheer te openen.

* **Wallet genereren**: vul een aantal in en klik op «Genereren»; de nieuwe wallets worden versleuteld in je browser bewaard. Klik meteen daarna op «Privésleutel exporteren» en maak een back-up; na het wissen van de cache, een ander apparaat of een nieuwe browserinstallatie zijn ze niet meer terug te halen.
* **Wallet importeren**: plak per regel één privésleutel in het vak «Privésleutels importeren».

Sluit het venster als je klaar bent; de wallets verschijnen in de tabel eronder. Elke wallet moet wat BNB voor gas aanhouden, bij voorkeur minstens 0.001 BNB.

<figure><img src="../.gitbook/assets/kunbang-four-sell-02.png" alt=""><figcaption><p>Walletbeheer: je kunt privésleutels importeren of direct nieuwe wallets genereren</p></figcaption></figure>

### 5. Per regel het verkoopaantal invullen

Vul in de kolom «Aantal verkopen (symbool)» per wallet het aantal in dat je wilt verkopen.

* Zijn de aantallen gelijk, vul dan één getal in bij «Gelijk aantal verkopen» en klik op «Toepassen op alles».
* Wil je een wallet helemaal leeg verkopen, klik dan in die regel op «Max»; dan wordt het huidige tokensaldo ingevuld.
* Elke regel moet ingevuld zijn; bij een lege regel noemt de pagina de betreffende wallet.

Boven de tabel telt «Totale verkoop» alle aantallen op, zodat je kunt controleren of het totaal klopt.

<figure><img src="../.gitbook/assets/kunbang-four-sell-03.png" alt=""><figcaption><p>Drie wallets met een eigen verkoopaantal; de servicekosten worden per staffel opgeteld</p></figcaption></figure>

### 6. Op «Verkopen in één klik» klikken

Na het klikken voert de pagina achtereenvolgens uit:

1. **Koersen ophalen**: de actuele koers voor het aantal per wallet, als minimumbedrag;
2. **Nonces ophalen**: de volgende nonce van elke wallet;
3. **De hele batch simuleren**: eerst een simulatie; zakt er één transactie, dan stopt het en kost het niets;
4. **Lokaal ondertekenen**: elke transactie wordt op je eigen computer ondertekend;
5. **Bundle versturen / wachten op opname**: de batch gaat naar de bundel-node en wacht op opname in een blok.

Na succes staat bij «Status» **On-chain** en zie je elke transactie uit deze bundle (de goedkeuring en verkoop per wallet, plus de servicekosten die de eerste wallet betaalt); elke hash open je via «Block explorer».

<figure><img src="../.gitbook/assets/kunbang-four-sell-04.png" alt=""><figcaption><p>Verkocht: goedkeuringen, verkopen en servicekosten zijn samen in een blok opgenomen</p></figcaption></figure>

## Resultaat en belangrijke opmerkingen

* Verkopen vanaf meerdere adressen in hetzelfde blok verkleint de impact van één grote verkoop op de prijs; het verkleint de impact, maar garandeert niet dat je op de hoogste prijs verkoopt.
* De servicekosten zijn 0.008 BNB per adres (≤10 adressen); bij meer dan 10 adressen geldt voor alles 0.005 BNB per adres, betaald door de eerste wallet. Elke wallet houdt daarnaast ongeveer 0.001 BNB aan gas vrij.
* Zakt de simulatie, dan komt er niets on-chain en worden er geen servicekosten afgeschreven; los eerst het saldo, de goedkeuring of de koers op volgens de melding op de pagina.
* Gebruik voor FOUR-internemarkttokens de FOUR-pagina; voor tokens die naar PancakeSwap V2/V3 zijn gegradueerd de bijbehorende V2/V3-pagina.
* De privésleutel wordt alleen lokaal gebruikt om te ondertekenen; gebruik aparte, nieuwe wallets en wissel die na het verkopen.

## Veelgestelde vragen (FAQ)

### Q: Moet ik eerst een wallet verbinden?

**A:** Nee. Verkopen in één klik werkt met de privésleutels die je importeert (of met wallets die je lokaal genereert) en is niet afhankelijk van een walletverbinding in de browser.

### Q: Waarom staat er nog een goedkeuringstransactie in de resultatenlijst?

**A:** Heeft een wallet dit token nog niet goedgekeurd voor het verkoopcontract, dan stuurt het systeem eerst automatisch een goedkeuring en daarna de verkoop. Beide staan in de resultaten; dat is normaal.

### Q: Hoe worden de servicekosten berekend?

**A:** Tot en met 10 adressen 0.008 BNB per adres, daarboven alles 0.005 BNB per adres, betaald door de eerste wallet. Elke wallet houdt daarnaast zelf ongeveer 0.001 BNB aan gas vrij.

### Q: Is de privésleutel veilig?

**A:** De privésleutel wordt alleen lokaal in de browser gebruikt om te ondertekenen en gaat niet naar de server. Gebruik toch bij voorkeur een aparte, nieuwe wallet, wissel die na het verkopen en werk niet met een wallet waar je langdurig bezittingen bewaart.

### Q: Wat doe ik bij «koers kan niet worden gelezen»?

**A:** Controleer eerst of je de juiste DEX hebt gekozen: voor een FOUR-token dat nog op de internemarkt zit **FOUR.MEME**, voor een gegradueerd token **SWAP(V2)/(V3)**. Klopt de DEX, dan is de pool meestal te dun of kan de node de koers tijdelijk niet lezen; probeer het later opnieuw.

### Q: Hoeveel wallets kunnen er mee?

**A:** Maximaal 46 wallets. Hoe meer wallets, hoe meer transacties er in één bundle gaan; probeer eerst een kleine batch.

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
