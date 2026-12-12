---
description: "Marktkapitalisatie-bot: voer handelsvolume op, koop, verkoop en handel laag in / hoog uit met je eigen bulkwallets, op meerdere EVM-ketens."
---

# Marktkapitalisatie-bot

**[Tool openen](https://www.gtokentool.com/nl/bot/robot?chainId=56)** <!-- tool-cta -->

De marktkapitalisatie-bot koopt en verkoopt je eigen token met een set wallets die je zelf hebt gegenereerd of geïmporteerd: het handelsvolume en de activiteit van houders komen dus van wallets die jij beheert, niet van gehuurde. Er zijn strategieën voor kopen, verkopen, handelsvolume opvoeren en kopen laag / verkopen hoog (inclusief volume met bescherming tegen sandwiches); bedragen, intervallen en slippage zijn instelbaar en elke transactie komt in het logboek.

## Videotutorial

{% embed url="https://youtu.be/wogKatGN3Ls" %}

De bot draait in je eigen browsertabblad en gaat niet naar een server; het netwerk volgt het menu bovenin de pagina en alle EVM-ketens die de site ondersteunt werken.

## Vereisten

1. Een wallet in je browser: MetaMask of een andere EVM-wallet, om als hoofdwallet verbinding te maken. De installatiestappen staan in de [handleiding voor het installeren van MetaMask](../fu-zhu-xin-xi/metamask-installation.md).
2. Wallets om mee te draaien: genereer er in «Botwallets» in één keer een reeks, of importeer bestaande privésleutels. De privésleutels worden alleen in je browser bewaard en je kunt een ontgrendelmethode instellen; elke wallet moet je apart financieren: het bedrag voor één aankoop plus wat gas.
3. Kosten: de servicekosten per transactie verschillen per keten (op BSC 0.0001 BNB per transactie, op Ethereum 0.00003 ETH per transactie, zoals de pagina toont); met een marktkapitalisatie-abonnement betaal je bij gebruik van de gedeelde platformnodes niets per transactie. **Een marktkapitalisatie-abonnement sluit je alleen op BNB Chain af**; daarna werkt het ook op andere ketens.
4. De token heeft al een pool: na het invullen van het contractadres zet het paneel automatisch de pools op een rij waar je volume kunt maken (pooltype, quote-munt, kostenstaffel).

## Stappen

### 1. Kies het netwerk en verbind je wallet

Open de [marktkapitalisatie-bot](https://www.gtokentool.com/bot/robot?chainId=56), kies de keten in het netwerkmenu bovenin en klik rechtsboven op «Wallet verbinden»; kies **Injected** (een browserextensie als MetaMask).

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Kies Injected bij het verbinden van je wallet</p></figcaption></figure>

### 2. Vul het tokenadres in en kies een pool

Plak in «1 · Handelsdoel» het contractadres van de token; het paneel leest dan automatisch de pools waarin je kunt handelen. De node staat standaard op de platformnode (abonnees gebruiken de gedeelde node zonder kosten); bij de pool kies je «Automatisch op liquiditeit» of «Handmatig aanwijzen».

<figure><img src="../.gitbook/assets/en-bot-target-2026-12.png" alt=""><figcaption><p>Vul het tokenadres in en kies node en pool</p></figcaption></figure>

### 3. Kies een strategie en stel de parameters in

Kies in «2 · Strategie» een strategie: kopen, verkopen, handelsvolume opvoeren, kopen laag / verkopen hoog of volume met bescherming tegen sandwiches. Stel daarna het bedrag per transactie, het interval tussen batches en de slippage in; in «Geavanceerde instellingen» kun je een doelprijs en de verdeling over wallets configureren.

<figure><img src="../.gitbook/assets/en-bot-strategy-2026-12.png" alt=""><figcaption><p>Kies een strategie en stel bedrag, interval en slippage in</p></figcaption></figure>

### 4. Bereid de wallets voor en start

Klik in «3 · Uitvoering» op «Wallets beheren» om wallets te genereren of te importeren; doe eerst «Wallets voorbereiden» (gas en het aankoopbedrag op elke wallet zetten) en klik dan op «Vooraf goedkeuren».

Kies bij de uitvoering «Veilig» of «Snel» en stel het aantal wallets per ronde in. Draai de eerste keer met één wallet per ronde en een klein bedrag; pas als de transacties en foutmeldingen in het logboek normaal zijn, schaal je op.

<figure><img src="../.gitbook/assets/en-bot-wallets-2026-12.png" alt=""><figcaption><p>Botwallets: bulkwallets genereren of importeren</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bot-run-2026-12.png" alt=""><figcaption><p>Stel de uitvoeringswijze en het aantal wallets per ronde in en start</p></figcaption></figure>

### 5. Bekijk het logboek en stop

Het logboek toont elke ronde en elke transactie; je kunt een transactiehash direct openen in de block explorer. Naar een andere pagina gaan stopt de bot niet; sluiten of verversen wel. Na het stoppen kun je op dezelfde pagina de tokens en de native munt van alle wallets naar één adres inzamelen.

## Resultaat en belangrijke opmerkingen

* Het vaste verlies per ronde «kopen + verkopen» is: koopbelasting + verkoopbelasting + poolkosten × 2 + prijsimpact × 2 + gas × 2. Bij een pool zonder belasting is dat ongeveer 0.6%–1%; bij een token met 5%/5% belasting is één rondje al meer dan 10%.
* Te snel handelen maakt je kwetsbaar voor sandwich-aanvallen; begin met één wallet per ronde en een ruimer interval.
* De privésleutels staan alleen in je browser; bewaar je exportbestand goed, want wie het heeft, kan het geld eruit halen.
* De bot draait met het tabblad mee; sluiten of verversen stopt de lopende taken.
* Een marktkapitalisatie-abonnement sluit je alleen op BNB Chain af; daarna kunnen de bots op andere ketens ook de gedeelde nodes gebruiken zonder kosten per transactie.

## Veelgestelde vragen (FAQ)

### Q: Moet ik een abonnement hebben om de bot te gebruiken?

**A:** Nee, hij draait ook zonder, maar met een lagere limiet en hogere servicekosten per transactie; met een abonnement betaal je bij gebruik van de gedeelde node niets per transactie. Het abonnement sluit je alleen op BNB Chain af en werkt daarna op elke keten.

### Q: Waar worden de privésleutels van de wallets bewaard?

**A:** Gegenereerde wallets staan in je browser, verdwijnen niet bij verversen en kun je altijd exporteren; je kunt ze versleuteld bewaren met een ontgrendelmethode.

### Q: Welke ketens worden ondersteund?

**A:** Wat er in het netwerkmenu bovenin staat: alle EVM-ketens die de site ondersteunt (BNB Chain, Ethereum, Base, Arbitrum, Polygon, opBNB, Core, X Layer, Conflux eSpace, ApeChain, Morph, ARC, Robinhood enzovoort).

### Q: Waarom word ik gesandwicht?

**A:** Bij een sandwich-aanval ziet iemand anders je kooporder, plaatst er vlak voor en vlak na een eigen transactie en pakt zo het prijsverschil. Kies de strategie met bescherming tegen sandwiches, of maak het interval ruimer en het aantal wallets per ronde kleiner.

### Q: Wat kost volume opvoeren?

**A:** Het vaste verlies per ronde kopen en verkopen staat hierboven bij «Resultaat en belangrijke opmerkingen»; het doel is dat verlies zo klein mogelijk houden, niet om winst te maken.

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

