---
description: "Zet een stakingpool op: dagelijkse beloning, looptijd, vergrendelperiode en verwijzingsbonus; gebruikers staken tokens en verdienen per seconde."
---

# Stakingpool aanmaken

**[Tool openen](https://www.gtokentool.com/nl/mining?chainId=56)** <!-- tool-cta -->

Staken betekent dat je tokens in een pool legt die met de tijd een andere token blijven opleveren. Hoe meer en hoe langer een gebruiker staakt, hoe meer beloning hij opbouwt; de beloning loopt per seconde door, je kunt hem op elk moment opnemen en bij het unstaken krijg je je eigen tokens terug.

De stakingstool van GTokenTool deployt een pool in één klik: begintijd, looptijd, dagelijkse beloning en vergrendelperiode instellen is genoeg. Daarna kunnen gebruikers op de poolpagina staken, unstaken en beloningen opnemen, en kan het project op de beheerpagina projectgegevens aanvullen en de vergrendelduur aanpassen.



## Vereisten

1. Een EVM-wallet ([handleiding voor het installeren van MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)) met native munt voor de deploymentkosten en de gas.
2. Twee tokens:
   * **Stakingstoken**: de token die gebruikers komen staken.
   * **Beloningstoken**: de beloning die gebruikers verdienen en die de wallet van de maker uitbetaalt.
3. Genoeg beloningstoken: **totale beloning = dagelijkse beloning × aantal dagen**. Bij de deployment wordt eerst goedkeuring gegeven aan de pool die wordt aangemaakt, waarna de pool de tokens van de wallet van de maker haalt.
4. Bepaal of je een minimum- en maximumstaking per adres, een verwijzingsbonus en een vergrendelperiode instelt.

## Stappen

### 1. Verbind je wallet en kies het netwerk

Open [https://www.gtokentool.com/mining?chainId=56](https://www.gtokentool.com/mining?chainId=56), verbind je wallet en kies het netwerk. De deploymentkosten worden getoond in de valuta van het huidige netwerk.

<figure><img src="../.gitbook/assets/en-ft-staking-form.png" alt=""><figcaption><p>Vul de parameters van de pool in</p></figcaption></figure>

### 2. Vul de parameters in

<figure><img src="../.gitbook/assets/en-ft-staking-tokens.png" alt=""><figcaption><p>Vul stakingstoken, beloningstoken en dagelijkse beloning in</p></figcaption></figure>

* **Begintijd**: vanaf dat moment loopt de rente; je kunt een moment in de toekomst kiezen.
* **Looptijd (dagen)**: hoeveel dagen de pool draait.
* **Stakingstoken**: het ERC-20-adres van de token die gebruikers komen staken.
* **Beloningstoken**: het adres van de token die gebruikers verdienen. De pagina leest naam en decimalen automatisch.
* **Eigenaaradres**: de beheerder van de pool, die projectgegevens en vergrendelduur kan wijzigen. Standaard je huidige wallet.
* **Dagelijkse beloning**: hoeveel beloningstokens er per dag worden uitgekeerd; decimalen zijn toegestaan.

### 3. Optionele beperkingen

<figure><img src="../.gitbook/assets/en-ft-staking-limits.png" alt=""><figcaption><p>Stel optionele beperkingen in als vergrendelperiode en maximum per adres</p></figcaption></figure>

* **Maximale staking**: hoeveel elk adres maximaal kan staken.
* **Minimale staking**: hoeveel elk adres minimaal moet staken.
* **Verwijzingsbonus (%)**: de verwijzer krijgt een deel van de stakingsopbrengst van zijn aanbreng.
* **Vergrendelperiode (dagen)**: na het staken moet een gebruiker zoveel dagen wachten voor hij kan unstaken; 0 betekent geen vergrendeling.

De pagina berekent live het «totale aantal beloningstokens»; controleer vóór het indienen of dat past bij het beloningstokensaldo in je wallet.

### 4. Controleer de kosten en maak de pool

Onderaan de pagina staan de deploymentkosten. Controleer de parameters, klik op `Stakingpool aanmaken` en keur in je wallet de beloningstoken goed en betaal de deploymentkosten en de gas. Is de goedkeuring al ruim genoeg, dan slaat de pagina die stap over en deployt ze direct.

<figure><img src="../.gitbook/assets/en-ft-staking-submit.png" alt=""><figcaption><p>Controleer de deploymentkosten en maak de pool</p></figcaption></figure>

## Resultaat en belangrijke opmerkingen

* De pool verschijnt in de [lijst met stakingpools](https://www.gtokentool.com/miningList); gebruikers kunnen op het adres van de stakingstoken zoeken en naar de stakingpagina gaan.
* De poolpagina toont het aantal deelnemers, het totale gestakte bedrag, begin- en eindtijd, het totale uitgekeerde bedrag, de vergrendelduur en de staking- en beloningstoken. Hier staken gebruikers, unstaken ze en nemen ze beloningen op.

<figure><img src="../.gitbook/assets/en-ft-staking-pool-data.png" alt=""><figcaption><p>De on-chain data op de poolpagina</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-ft-staking-pool-stake.png" alt=""><figcaption><p>Gebruikers staken en nemen beloningen op</p></figcaption></figure>

* In [Poolbeheer](https://www.gtokentool.com/mining/info?chainId=56) kan de eigenaar:
  * de projectnaam, beschrijving, website, Telegram, Twitter en YouTube wijzigen; die informatie staat op de stakingpagina;
  * de vergrendelduur wijzigen; die gaat in vanaf de laatste staking van een gebruiker;
  * on-chain gegevens als het gestakte bedrag en het beloningssaldo bekijken.
* Behalve projectgegevens en vergrendelduur zijn parameters als beloning, looptijd en limieten na het aanmaken niet meer te wijzigen.

<figure><img src="../.gitbook/assets/en-ft-staking-console.png" alt=""><figcaption><p>De beheerpagina van de pool</p></figcaption></figure>

## Veelgestelde vragen (FAQ)

### Q: Hoe wordt de beloning berekend?

**A:** Per seconde. De dagelijkse beloning van de pool staat vast en gebruikers verdelen die naar rato van hun aandeel in het totale gestakte bedrag; de opgebouwde beloning op de pagina is een live snapshot van de keten en kun je op elk moment opnemen.

### Q: Worden de gestakte tokens van gebruikers afgepakt?

**A:** Nee. Tijdens het staken bewaart het poolcontract de tokens en bij het unstaken gaan ze terug naar de gebruiker. De maker zorgt voor de beloningstokens, niet voor de gestakte tokens van gebruikers.

### Q: Kan ik tijdens de vergrendelperiode unstaken?

**A:** Nee. De vergrendelperiode gaat in vanaf de laatste staking van de gebruiker en pas daarna kun je unstaken. Beloningen die al zijn opgebouwd, kun je tijdens de vergrendeling wel opnemen.

### Q: Kan ik de dagelijkse beloning of de looptijd na het aanmaken wijzigen?

**A:** Nee. Die twee parameters staan in het contract. De eigenaar kan projectgegevens en de vergrendelduur wijzigen; voor de andere parameters moet je een nieuwe pool aanmaken.

### Q: Wat gebeurt er als de beloningspool leeg raakt?

**A:** Staken kan nog steeds, maar er komen geen nieuwe beloningen meer bij; pas als het project beloningstokens bijstort, wordt er weer uitgekeerd.

## Verbind met GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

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
