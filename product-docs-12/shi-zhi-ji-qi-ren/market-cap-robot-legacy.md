---
description: "Marktkapitalisatie-bot (oud): de interface en werkwijze van de vorige versie."
---

# Marktkapitalisatie-bot (oud)

> Dit is de handleiding van de oude marktkapitalisatie-bot. De nieuwe versie is live; interface en functies staan op de pagina [Marktkapitalisatie-bot](market-cap-robot.md).

## Videotutorial marktkapitalisatie-bot

{% embed url="https://www.youtube.com/watch?v=vPbpNPzt8qs" %}

## De marktkapitalisatie-bot ondersteunt deze ketens en DEX's

* ETH: Uniswap V2, Uniswap V3
* BSC: PancakeSwap V2, PancakeSwap V3, PancakeSwap V4(CLAMM), FOUR, Flap
* ARB: Uniswap V2, Uniswap V3
* BASE: Uniswap V2, Uniswap V3
* Polygon: QuickSwap V2, Uniswap V2, Uniswap V3
* X Layer: PotatoSwap V2
* Robinhood: Uniswap V2, Uniswap V3, Flap

## Zo werkt de marktkapitalisatie-bot stap voor stap

### 1. Wallet verbinden

Marktkapitalisatie-bot: [https://robotv2.gtokentool.com/#/marketbot](https://robotv2.gtokentool.com/#/marketbot)

Open de pagina van de marktkapitalisatie-bot, klik rechtsboven op wallet verbinden (kies MetaMask) en selecteer daarna de keten; ik gebruik het BSC-testnet als voorbeeld. Let op dat het netwerk in je wallet overeenkomt met de gekozen keten, om onnodig verlies te voorkomen.

<mark style="color:purple;">Kosten zonder abonnement: 0.0001 BNB per transactie; de tarieven verschillen per keten, de bedragen op de pagina zijn bepalend.</mark> Met een klik op `Abonnementsvoordelen ontgrendelen` ga je naar de pagina waar je een abonnement afsluit.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_15-55-01.png" alt=""><figcaption><p>Wallet verbinden</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-Snipaste_2025-11-19_15-56-14.png" alt=""><figcaption><p>Keten kiezen</p></figcaption></figure>

### 2. Basisconfiguratie

Kies de beurs, vul het tokenadres in en kies of typ het bijbehorende pooltype. Voor PancakeSwap V3 kies je ook de juiste kostenstaffel van de pool.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_16-01-29.png" alt=""><figcaption><p>Tokeninfo configureren</p></figcaption></figure>

Klik na het configureren op `Pool opzoeken` en controleer of de poolgegevens kloppen. Mislukt het opzoeken, controleer dan of de poolgegevens juist zijn.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_16-04-32.png" alt=""><figcaption><p>Pool opzoeken</p></figcaption></figure>

### 3. Kies de handelsmodus en stel de parameters in

Er zijn vier modi: pump, dump, handelsvolume opvoeren en kopen laag / verkopen hoog.

#### Pump-modus:

* **Berekeningswijze aankoop:** bedrag of aantal (vul je aan beide kanten dezelfde waarde in, dan is het een vast bedrag)
* **Tijdsinterval:** standaard 8\~15 seconden, zelf aan te passen
* **Slippage:** verplicht, stel in naar wens
* **Geavanceerde instellingen:** optioneel
* **Gebruik van wallets:** na elkaar of willekeurig
* **Doelprijs:** het programma stopt bij het bereiken van de doelprijs (<mark style="color:purple;">in pump-modus moet de doelprijs hoger zijn dan de huidige prijs</mark>)
* **gasLimit**_**gasPrice**_**, wallets tegelijk laten handelen:** meerdere wallets kopen en verkopen tegelijk (<mark style="color:purple;">pump-modus ondersteunt alleen kopen in één klik; als berekeningswijze moet je bedrag kiezen</mark>), met een instelbaar aantal uitvoeringen (standaard één)

Wil je dat wallets tegelijk handelen, klik dan eerst op `Goedkeuren` en daarna op `Alles in één keer kopen`.

<figure><img src="../.gitbook/assets/en-Snipaste_2025-11-19_16-28-52.png" alt=""><figcaption><p>Parameters van de pump-modus</p></figcaption></figure>

#### Dump-modus:

* **Berekeningswijze verkoop:** percentage, bedrag of aantal (vul je aan beide kanten dezelfde waarde in, dan is het een vast bedrag)
* **Tijdsinterval:** standaard 8\~15 seconden, zelf aan te passen
* **Slippage:** verplicht, stel in naar wens
* **Geavanceerde instellingen:** optioneel
* **Gebruik van wallets:** na elkaar of willekeurig
* **Doelprijs:** het programma stopt bij het bereiken van de doelprijs (<mark style="color:purple;">in dump-modus moet de doelprijs lager zijn dan de huidige prijs</mark>)
* **gasLimit**_**gasPrice**_**, wallets tegelijk laten handelen:** meerdere wallets kopen en verkopen tegelijk (<mark style="color:purple;">dump-modus ondersteunt alleen verkopen in één klik; als berekeningswijze moet je aantal of percentage kiezen</mark>), met een instelbaar aantal uitvoeringen (standaard één)

Wil je dat wallets tegelijk handelen, klik dan eerst op `Goedkeuren` en daarna op `Alles in één keer verkopen`.

<figure><img src="../.gitbook/assets/en-Snipaste_2025-11-19_16-36-20.png" alt=""><figcaption><p>Parameters van de dump-modus</p></figcaption></figure>

#### Modus handelsvolume opvoeren:

* **Kans op kopen:** de kans op verkopen wordt daarna automatisch berekend (is de kans op kopen 40%, dan is de kans op verkopen 60%)
* **Berekeningswijze aankoop:** bedrag of aantal (vul je aan beide kanten dezelfde waarde in, dan is het een vast bedrag)
* **Berekeningswijze verkoop:** percentage, bedrag of aantal (vul je aan beide kanten dezelfde waarde in, dan is het een vast bedrag)
* **Tijdsinterval:** standaard 8\~15 seconden, zelf aan te passen
* **Minimumprijs:** zakt de prijs tijdens de uitvoering onder deze grens, dan stopt het programma; standaard 0 (optioneel)
* **Maximumprijs:** komt de prijs tijdens de uitvoering boven deze grens, dan stopt het programma; standaard oneindig (optioneel)
* **Slippage:** verplicht, stel in naar wens
* **Geavanceerde instellingen:** optioneel
* **Gebruik van wallets:** na elkaar of willekeurig
* **gasLimit**_**gasPrice**_**, wallets tegelijk laten handelen:** meerdere wallets kopen en verkopen tegelijk (<mark style="color:purple;">niet ondersteund in deze modus</mark>), met een instelbaar aantal uitvoeringen (standaard één)

<figure><img src="../.gitbook/assets/en-Snipaste_2025-11-19_16-45-58.png" alt=""><figcaption><p>Parameters van de modus handelsvolume opvoeren</p></figcaption></figure>

#### Modus kopen laag / verkopen hoog:

* **Berekeningswijze aankoop:** bedrag of aantal (vul je aan beide kanten dezelfde waarde in, dan is het een vast bedrag)
* **Berekeningswijze verkoop:** percentage, bedrag of aantal (vul je aan beide kanten dezelfde waarde in, dan is het een vast bedrag)
* **Tijdsinterval:** standaard 8\~15 seconden, zelf aan te passen
* **Minimumprijs:** onder deze prijs wordt begonnen met inkopen, om de prijs in je marktkapitalisatiebeheer te ondersteunen
* **Maximumprijs:** boven deze prijs wordt begonnen met verkopen, als bovengrens in je marktkapitalisatiebeheer
* **Slippage:** verplicht, stel in naar wens
* **Geavanceerde instellingen:** optioneel
* **Gebruik van wallets:** na elkaar of willekeurig
* **gasLimit**_**gasPrice**_**, wallets tegelijk laten handelen:** meerdere wallets kopen en verkopen tegelijk (<mark style="color:purple;">niet ondersteund in deze modus</mark>), met een instelbaar aantal uitvoeringen (standaard één)

<figure><img src="../.gitbook/assets/en-Snipaste_2025-11-19_18-07-57.png" alt=""><figcaption><p>Parameters van de modus kopen laag / verkopen hoog</p></figcaption></figure>

### 4. Wallets importeren

Klik op `Wallets importeren`, vul de privésleutel van de wallet in en klik op `Importeren`.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-12-47.png" alt=""><figcaption><p>Wallets importeren</p></figcaption></figure>

Na een geslaagde import zie je eronder het walletsaldo, het token-saldo in de pool en het token-saldo. Verschijnt er niets, klik dan op «Verversen» om het meest recente saldo op te halen.<mark style="color:purple;">Ververs bij voorkeur voor elke transactie, zodat een transactie niet mislukt door een te laag saldo.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-16-03.png" alt=""><figcaption><p>Wallets succesvol geïmporteerd</p></figcaption></figure>

### 5. Start het handelen

Klik op `Starten` om te beginnen. Heb je geen doelprijs ingesteld en laat je wallets niet tegelijk handelen, dan moet je zelf op `Stoppen` klikken om te eindigen. Na een geslaagde transactie verschijnt de transactiehash; met een klik erop ga je naar de bijbehorende block explorer om de transactie te bekijken.

#### Pump-modus:

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-23-16.png" alt=""><figcaption><p>Transactielog van de pump-modus</p></figcaption></figure>

Met een klik op `Verversen` zie je of de aankoop is gelukt.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-29-57.png" alt=""><figcaption><p>Resultaat van de pump-modus</p></figcaption></figure>

#### Dump-modus:

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-31-34.png" alt=""><figcaption><p>Transactielog van de dump-modus</p></figcaption></figure>

Met een klik op `Verversen` zie je of de verkoop is gelukt.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-32-22.png" alt=""><figcaption><p>Resultaat van de dump-modus</p></figcaption></figure>

#### Modus handelsvolume opvoeren:

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-52-06.png" alt=""><figcaption><p>Transactielog van de modus handelsvolume opvoeren</p></figcaption></figure>

Met een klik op `Verversen` zie je of de transactie is gelukt.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-41-33.png" alt=""><figcaption><p>Resultaat van de modus handelsvolume opvoeren</p></figcaption></figure>

#### Modus kopen laag / verkopen hoog:

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-56-42.png" alt=""><figcaption><p>Transactielog van de modus kopen laag / verkopen hoog</p></figcaption></figure>

Met een klik op `Verversen` zie je of de transactie is gelukt.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-56-57.png" alt=""><figcaption><p>Resultaat van de modus kopen laag / verkopen hoog</p></figcaption></figure>

### 6. Overige functies

#### Wallets genereren:

Klik op `Wallets genereren`, vul het aantal in en klik op `Bevestigen`.<mark style="color:purple;">Let op: het genereren van wallets overschrijft de bestaande wallets en die zijn daarna niet terug te halen. Bewaar dus altijd de privésleutels van de bestaande wallets.</mark><mark style="color:purple;background-color:purple;">Gratis.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-00-32.png" alt=""><figcaption><p>Wallets genereren</p></figcaption></figure>

Klik na het genereren op `Privésleutels exporteren`.<mark style="color:purple;">Controleer altijd of de walletgegevens volledig zijn gedownload, om onnodig verlies te voorkomen.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-08-04.png" alt=""><figcaption><p>Privésleutels exporteren</p></figcaption></figure>

#### Overboeken:

Met de knop `Overboeken` naast de betreffende token maak je de token in je verbonden wallet over naar elke wallet.<mark style="color:purple;">Elke overboeking kost 0.02 BNB, betaald door de verbonden wallet; abonnees betalen de helft.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-10-37.png" alt=""><figcaption><p>Bulkverzending</p></figcaption></figure>

Na een geslaagde overboeking verschijnt een bevestiging; je kunt ook op `Verversen` klikken om de overboekingen te bekijken.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-15-05.png" alt=""><figcaption><p>Bulkverzending geslaagd</p></figcaption></figure>

#### Eén wallet verkopen:

Met de knop `Verkopen` achter de betreffende wallet verkoop je alle tokens in die ene wallet.<mark style="color:purple;">De kosten zijn gelijk aan die van de dump-modus,</mark><mark style="color:purple;background-color:purple;">en gratis voor abonnees.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-17-41.png" alt=""><figcaption><p>Eén wallet verkopen</p></figcaption></figure>

#### Alles verkopen in één klik:

Met `Alles verkopen in één klik` verkoop je de tokens in alle wallets.<mark style="color:purple;">De kosten zijn gelijk aan die van de dump-modus,</mark><mark style="color:purple;background-color:purple;">en gratis voor abonnees.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-20-45.png" alt=""><figcaption><p>Alles verkopen in één klik</p></figcaption></figure>

#### Inzamelen:

Met de inzamelknop naast de betreffende token breng je de tokens van alle wallets naar één gekozen wallet.<mark style="color:purple;background-color:purple;">Gratis.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-23-01.png" alt=""><figcaption><p>Bulkinzameling</p></figcaption></figure>

## Veelgestelde vragen (FAQ)

### Q: Worden wallets die in bulk kopen of verkopen gezien als sandwich-bot of robot?

**A:** Nee. Sandwiches en bots maken gebruik van het inhalen van blocks en zijn daardoor makkelijk te herkennen. Alle transacties van het marktkapitalisatiebeheer zijn normale transacties en worden niet als robot aangemerkt.

### Q: Krijgt het platform je privésleutel?

**A:** Absoluut niet. Je privésleutel wordt niet op het platform opgeslagen en alles gebeurt in de frontend; je kunt het veilig gebruiken.

### Q: Hoeveel wallets kan ik maximaal importeren?

**A:** Om de stabiliteit en soepelheid te garanderen kun je het beste minder dan 100 wallets in één keer importeren.

### Q: Wat kost overboeken per keten (abonnees betalen de helft)?

**A:** De kosten verschillen per keten; de bedragen op de pagina zijn bepalend.

* Ethereum: 0.002 ETH
* BSC: 0.02 BNB
* Arbitrum: 0.002 ETH
* Base: 0.002 BSAE
* Polygon: 0 POL
* X Layer: 0.05 OKB
* Robinhood: 0.002 ETH

### Q: Wat kost het zonder abonnement per keten?

**A:** De kosten verschillen per keten; de bedragen op de pagina zijn bepalend.

* Ethereum: 0.00003 ETH
* BSC: 0.0001 BNB
* Arbitrum: 0.00003 ETH
* Base: 0.00003 BSAE
* Polygon: 0.2 POL
* X Layer: 0.001 OKB
* Robinhood: 0.00003 ETH

### Q: Welke fouten komen vaak voor?

* Er is gas, maar te weinig token in de pool

<figure><img src="../.gitbook/assets/Snipaste_2025-11-24_10-08-38.png" alt=""><figcaption></figcaption></figure>

* Er is genoeg token in de pool, maar te weinig gas

<figure><img src="../.gitbook/assets/Snipaste_2025-11-24_10-13-20.png" alt=""><figcaption></figcaption></figure>

* Zowel gas als token in de pool is te weinig

<figure><img src="../.gitbook/assets/Snipaste_2025-11-24_10-10-19.png" alt=""><figcaption></figcaption></figure>

### Verbind met GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram-community**: [Word lid van de officiële groep](https://t.me/gtokentool)
* **Twitter (X)**: [Volg ons voor de laatste updates](https://x.com/gtokentool)
* **Officiële documentatie**: [Bekijk de GitBook-docs](https://docs.gtokentool.com/)
* **Open source**: [Ga naar de GitHub-repository](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Videotutorials**: [Abonneer je op het YouTube-kanaal](https://www.youtube.com/@GTokenTool)

> Risicowaarschuwing en disclaimer
>
> GTokenTool behoudt zich het recht voor deze aankondiging op elk moment en om welke reden dan ook te wijzigen, aan te passen of in te trekken, zonder voorafgaande kennisgeving.
>
> Bovenstaande informatie is uitsluitend bedoeld als referentie. GTokenTool doet geen aanbeveling en geeft geen garantie met betrekking tot virtuele assets, producten of promoties op dit platform. De prijzen van virtuele assets schommelen sterk; beleggen en handelen in virtuele assets brengt grote risico's met zich mee. **Beleg voorzichtig.**
