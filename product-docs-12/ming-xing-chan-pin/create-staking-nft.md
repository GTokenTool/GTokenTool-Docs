---
description: "Zet een NFT-stakingpool op: gebruikers staken NFT's uit een gekozen collectie, verdienen per seconde beloningen, met vergrendelperiode en verwijzingsbonus."
---

# NFT-stakingpool aanmaken

**[Tool openen](https://www.gtokentool.com/nl/pledgeNFT?chainId=56)** <!-- tool-cta -->

Bij NFT-staking leg je NFT's in een pool die met de tijd beloningstokens blijven opleveren. Gebruikers kunnen meerdere NFT's tegelijk staken, de beloning loopt per seconde door en is altijd op te nemen, en bij het unstaken krijgen ze dezelfde NFT's terug.

Het aanmaken werkt bijna hetzelfde als bij [Stakingpool aanmaken](create-mining.md); het verschil is dat je geen ERC-20 staket maar NFT's uit een collectie.



## Vereisten

1. Een EVM-wallet ([handleiding voor het installeren van MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)) met native munt voor de deploymentkosten en de gas.
2. Het **NFT-contractadres** dat je accepteert. De pool accepteert alleen NFT's uit deze ene collectie; gebruikers moeten de NFT vóór het staken goedkeuren.
3. **Beloningstoken**: de beloning die gebruikers verdienen en die de wallet van de maker uitbetaalt. Houd «dagelijkse beloning × aantal dagen» aan beloningstokens aan.
4. Bepaal of je een vergrendelperiode en verwijzingsbonus instelt.

## Stappen

### 1. Verbind je wallet en kies het netwerk

Open [https://www.gtokentool.com/pledgeNFT?chainId=56](https://www.gtokentool.com/pledgeNFT?chainId=56), verbind je wallet en kies het netwerk.

<figure><img src="../.gitbook/assets/en-ft-nftstaking-form.png" alt=""><figcaption><p>Vul de parameters van de NFT-stakingpool in</p></figcaption></figure>

### 2. Vul de parameters in

<figure><img src="../.gitbook/assets/en-ft-nftstaking-fields.png" alt=""><figcaption><p>Vul het NFT-contract, de beloningstoken en de dagelijkse beloning in</p></figcaption></figure>

* **Begintijd**: vanaf dat moment loopt de rente.
* **Looptijd (dagen)**: hoeveel dagen de pool draait.
* **NFT-contractadres**: alleen NFT's uit deze collectie worden geaccepteerd.
* **Beloningstoken**: het adres van de token die gebruikers verdienen.
* **Eigenaaradres**: de beheerder van de pool, die projectgegevens en vergrendelduur kan wijzigen; standaard je huidige wallet.
* **Dagelijkse beloning**: hoeveel beloningstokens er per dag worden uitgekeerd; decimalen zijn toegestaan.

### 3. Optionele beperkingen

<figure><img src="../.gitbook/assets/en-ft-nftstaking-limits.png" alt=""><figcaption><p>Stel optionele beperkingen in als vergrendelperiode en maximum per adres</p></figcaption></figure>

Na het aanzetten van de bijbehorende schakelaars kun je instellen:

* **Maximale staking / minimale staking**: het aantal NFT's dat elk adres mag staken.
* **Verwijzingsbonus (%)**: de verwijzer krijgt een deel van de stakingsopbrengst van zijn aanbreng.
* **Vergrendelperiode (dagen)**: na het staken moet een gebruiker zoveel dagen wachten voor hij kan unstaken; 0 betekent geen vergrendeling.

De pagina berekent live het totale aantal beloningstokens; controleer vóór het indienen het saldo aan beloningstokens.

### 4. Controleer de kosten en maak de pool

Controleer de parameters en klik op `NFT-stakingpool aanmaken`; keur in je wallet de beloningstoken goed en betaal de deploymentkosten en de gas. Na een geslaagde deployment verschijnt de pool direct in de [lijst met NFT-stakingpools](https://www.gtokentool.com/miningListnft).

<figure><img src="../.gitbook/assets/en-ft-nftstaking-submit.png" alt=""><figcaption><p>Controleer de kosten en bevestig het aanmaken van de NFT-stakingpool</p></figcaption></figure>

## Resultaat en belangrijke opmerkingen

* Gebruikers vinden de pool in de [lijst met NFT-stakingpools](https://www.gtokentool.com/miningListnft) en kunnen daar meerdere NFT's tegelijk staken, unstaken en beloningen opnemen.
* De poolpagina toont het aantal deelnemers, het totale gestakte bedrag, begin- en eindtijd, het totale uitgekeerde bedrag, de vergrendelduur en de geaccepteerde NFT-collectie met beloningstoken.
* In [Poolbeheer](https://www.gtokentool.com/mining/info?chainId=56) kan de eigenaar de projectnaam, beschrijving, social links en vergrendelduur wijzigen; parameters als beloning, looptijd en limieten zijn na het aanmaken niet meer te wijzigen.
* Tijdens het staken bewaart de pool de NFT's en bij het unstaken krijg je dezelfde tokenId's terug.

## Veelgestelde vragen (FAQ)

### Q: Welke NFT's kan ik staken?

**A:** Alleen die uit de collectie die je bij de deployment van de pool hebt opgegeven. De poolpagina toont het collectieadres; controleer dat vóór het staken.

### Q: Hoeveel NFT's kan ik in één keer staken?

**A:** Je kunt er meerdere tegelijk selecteren. De limiet op de pagina hangt af van hoeveel NFT's uit die collectie je bezit; per adres gelden nog steeds de ingestelde minimum- en maximumstaking.

### Q: Krijg ik dezelfde NFT's terug?

**A:** Ja. Tijdens het staken bewaart het poolcontract de NFT's en bij het unstaken krijg je dezelfde tokenId's terug.

### Q: Kan ik tijdens de vergrendelperiode unstaken?

**A:** Nee. De vergrendelperiode gaat in vanaf de laatste staking en pas daarna kun je unstaken; beloningen die al zijn opgebouwd, kun je tijdens de vergrendeling wel opnemen.

### Q: Wat gebeurt er als de beloningspool leeg is?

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
