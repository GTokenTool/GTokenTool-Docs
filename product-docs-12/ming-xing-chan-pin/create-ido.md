---
description: "Zet een IDO op: periode, limieten, wisselkoers en tot 8 niveaus verwijzingsbeloning, plus een template voor de projectwebsite."
---

# IDO aanmaken

**[Tool openen](https://www.gtokentool.com/nl/idov2?chainId=56)** <!-- tool-cta -->

Een IDO is de manier waarop een project tokens publiek on-chain laat inschrijven: gebruikers wisselen een gekozen munt tegen een vaste koers om voor projecttokens, het opgehaalde geld komt direct op het ontvangstadres dat jij invult, en na een geslaagde inschrijving halen gebruikers hun tokens op de IDO-pagina op.

Bij het aanmaken regel je de basis: periode, limieten, wisselkoers en verwijzingsbeloningen. Projectnaam, logo, banner, social links en de projecttoken vul je daarna aan in de console. Het platform rekent 2% kosten over het opgehaalde bedrag.



## Vereisten

1. Een EVM-wallet ([handleiding voor het installeren van MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)) met native munt voor de deploymentkosten en de gas.
2. Bepaal waarmee gebruikers meedoen (BNB of een ERC-20).
3. Zet je verwijzingsbeloningen aan en wil je die in projecttokens uitbetalen, regel dan projecttokens en stort die vooraf in de console.
4. Projectgegevens: naam, logo, banner, website en social links. Die kun je na het aanmaken in de console aanvullen.
5. Optioneel: een eigen domeinnaam. Regel die pas als je het project als website wilt presenteren; voor het aanmaken van de IDO is het niet nodig.

## Stappen

### 1. Verbind je wallet en kies het netwerk

Open [https://www.gtokentool.com/idov2?chainId=56](https://www.gtokentool.com/idov2?chainId=56), verbind je wallet en kies het netwerk. Deploymentkosten en platformkosten worden getoond in de valuta van het huidige netwerk.

<figure><img src="../.gitbook/assets/en-mx-ido-form.png" alt=""><figcaption><p>Vul de IDO-parameters in</p></figcaption></figure>

### 2. Stel begin- en eindtijd in

<figure><img src="../.gitbook/assets/en-mx2-ido-1.png" alt=""><figcaption><p>Stel het begin en het einde van de inschrijving in</p></figcaption></figure>

* **Begintijd**: vanaf dat moment kunnen gebruikers inschrijven.
* **Eindtijd**: moet later zijn dan de begintijd.

Beide tijden kun je na het aanmaken in de console nog wijzigen.

### 3. Kies waarmee gebruikers betalen en tegen welke koers

<figure><img src="../.gitbook/assets/en-mx-ido-form.png" alt=""><figcaption><p>Kies de betaalmunt en de wisselkoers</p></figcaption></figure>

* **Betaalmunt (de munt die je inzamelt)**: bepaalt waarmee gebruikers kopen; je kunt BNB kiezen of een willekeurig ERC-20-adres invullen. Dit is niet de projecttoken die gebruikers uiteindelijk ontvangen.
* **Minimumaankoop / maximumaankoop**: de laagste en hoogste inleg per adres. Leeg laten betekent onbeperkt.
* **Wisselkoers**: vul in «hoeveel projecttokens je voor 1 betaalmunt krijgt», bijvoorbeeld `10000` voor 1 BNB = 10.000 projecttokens. De koers kun je na het aanmaken niet meer wijzigen.
* **Ontvangstadres**: de munt die gebruikers inleggen, komt direct hier binnen.

### 4. Stel verwijzingsbeloningen in (optioneel)

Met «Verwijzingsbeloningen» stel je tot **8 niveaus** in; elk niveau keert een percentage van het inschrijfbedrag van de gebruiker uit aan de verwijzer op dat niveau, maximaal 100% per niveau.

Kies één van de twee uitbetaalwijzen:

* **Direct in de betaalmunt**: de verwijzingsbeloning gaat op het moment van inschrijven direct in de betaalmunt naar de verwijzer.
* **In projecttokens**: de beloning wordt omgerekend naar projecttokens en samen met het eigen aandeel van de gebruiker opgehaald. Hiervoor moet je eerst in de console de projecttoken koppelen en vooraf storten.

<figure><img src="../.gitbook/assets/en-mx-ido-referral.png" alt=""><figcaption><p>Stel de niveaus van de verwijzingsbeloning in</p></figcaption></figure>

### 5. Vanity-adres (optioneel)

Vul bij «Vanity-adres» een hexadecimale suffix in en klik op `Zoeken starten`; de pagina zoekt op de achtergrond een contractadres dat op die tekens eindigt. Je kunt ook zonder zoeken aanmaken; dan wordt een adres op basis van de tijdstempel gebruikt.

### 6. Kies een template voor de projectwebsite

<figure><img src="../.gitbook/assets/en-mx2-ido-2.png" alt=""><figcaption><p>Kies een template voor de projectwebsite</p></figcaption></figure>

Bij het aanmaken kies je voor deze IDO een template voor de projectwebsite; in de console wordt standaard hetzelfde template gebruikt:

* **#1 Klassiek, één kolom**: minimalisme in zuiver zwart.
* **#2 Deep Space Console**: zwart met goud, poster links en aankooppaneel rechts.
* **#3 Aurora**: diepe gradiënten en glassmorphism.
* **#4 Stille orde**: zen in papierkleur, een paginabrede poster met de inschrijfkaart rechts.
* **#5 Horizon**: crèmepapier, een uitwaaierend beeld met het inschrijfpaneel rechts.

<figure><img src="../.gitbook/assets/en-mx-ido-templates.png" alt=""><figcaption><p>Kies een template voor de projectwebsite</p></figcaption></figure>

### 7. Controleer de kosten en maak de IDO

Onderaan de pagina staan de deploymentkosten en «2% platformkosten over het opgehaalde bedrag». Controleer de parameters, klik op `IDO aanmaken` en betaal de deploymentkosten en de gas in je wallet.

Na een geslaagde aanmaak krijgt deze IDO een tijdelijk domein; je kunt de projectwebsite direct openen.

<figure><img src="../.gitbook/assets/en-mx2-ido-submit.png" alt=""><figcaption><p>Controleer de kosten en maak de IDO aan</p></figcaption></figure>

## Resultaat en belangrijke opmerkingen

Ga naar [Mijn IDO's](https://www.gtokentool.com/idov2/list?chainId=56), selecteer deze IDO en open de console. Daar kun je verder:

* **Projectgegevens aanvullen**: projectnaam, beschrijving, logo, banner, website, Telegram, Twitter enzovoort; die verschijnen op de projectwebsite.
* **Tijden en limieten wijzigen**: begin- en eindtijd, minimum- en maximumaankoop per adres en het ontvangstadres kun je nog aanpassen.
* **Projecttoken koppelen en vooraf storten**: stel het tokenadres in dat gebruikers uiteindelijk ontvangen en stort de tokens in de beloningspool; je kunt ook instellen of gebruikers direct kunnen opnemen.
* **Schakelaars omzetten**: of meerdere aankopen zijn toegestaan, de meeliftmodus (verwijzingsbeloningen ontvangen zonder aan de IDO mee te doen), het tonen van het totale opgehaalde bedrag, een virtueel privaat verkoopbedrag enzovoort.
* **Verwijzingsbeloningen wijzigen**: de niveaus kun je blijven aanpassen.
* **Je eigen domein koppelen**: koop een domein bij je domeinprovider en stel de DNS-records in zoals de console aangeeft; daarna is de projectwebsite via jouw domein bereikbaar. Lukt het instellen niet, vraag dan de beheerder om hulp.

## Veelgestelde vragen (FAQ)

### Q: Komt het geld dat gebruikers inleggen eerst bij het platform?

**A:** Nee. Het geld komt op het moment van betalen direct op jouw ontvangstadres binnen; het platform rekent bij de betaling 2% kosten over het opgehaalde bedrag.

### Q: Kan ik de wisselkoers na het aanmaken nog wijzigen?

**A:** Nee. De koers staat vast bij het aanmaken; voor een andere koers moet je een nieuwe IDO aanmaken. Tijden, limieten en het ontvangstadres kun je in de console wel aanpassen.

### Q: Wanneer ontvangen gebruikers hun projecttokens?

**A:** Eerst moet je in de console de projecttoken koppelen en tokens in de beloningspool storten; daarna worden ze uitbetaald volgens de instelling «of gebruikers direct kunnen opnemen». Zonder koppeling of met een lege beloningspool kunnen gebruikers niets opnemen.

### Q: Hoeveel niveaus verwijzingsbeloning zijn er maximaal en waarmee worden ze uitbetaald?

**A:** Maximaal 8 niveaus. Je kunt direct in de betaalmunt uitbetalen, of omrekenen naar projecttokens en die samen met de opname van de gebruiker uitbetalen.

### Q: Kan ik het IDO-domein wijzigen?

**A:** Ja. Na het aanmaken krijg je eerst een tijdelijk domein; koppel je je eigen domein, dan is de projectwebsite via jouw domein bereikbaar. Het domein koop en configureer je zelf bij een domeinprovider.

### Q: Waarom mislukt het aanmaken van een IDO meestal?

**A:** Meestal doordat de eindtijd vóór de begintijd ligt, het adres van de betaalmunt niet kan worden gelezen, de koers of limieten een verkeerd formaat hebben, het ontvangstadres niet klopt of er te weinig native munt in de wallet zit. De pagina zet de exacte reden vóór het indienen op een rij.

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
