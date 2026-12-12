---
description: "Elke verzendwallet hoort bij één ontvangstadres: een EVM-bulktool die per paar lokaal ondertekent en transactie voor transactie verstuurt."
---

# Vele-naar-vele-transfer

**[Tool openen](https://www.gtokentool.com/nl/sendertoken/many-to?chainId=56-many?chainId=56)** <!-- tool-cta -->

Bij een vele-naar-vele-transfer stuurt niet één wallet naar de hele lijst, maar gaat «de eerste verzendwallet naar het eerste adres, de tweede naar het tweede»: elk paar hoort bij een rij. Elk paar wordt door de bronwallet zelf ondertekend en verstuurd, en je kunt één bedrag voor alles gebruiken of per paar het bedrag en het tempo instellen. Handig om het saldo van meerdere wallets volgens een lijst te verdelen.

## Vereisten

1. De pagina voor de vele-naar-vele-transfer: [https://www.gtokentool.com/sendertoken/many-to?chainId=56-many?chainId=56](https://www.gtokentool.com/sendertoken/many-to?chainId=56-many?chainId=56).
2. De privésleutels van de verzendwallets, één per regel. Houd per wallet genoeg voor «het te versturen bedrag + servicekosten + gas».
3. De ontvangstadressen, één per regel; het aantal regels moet gelijk zijn aan het aantal privésleutels: privésleutel 1 hoort bij adres 1.
4. Om een token te versturen heb je het contractadres van een ERC-20 / BEP-20 nodig; laat je het tokenadres leeg, dan verstuur je de hoofdvaluta van de huidige keten.
5. Deze tool vraagt geen browserwallet; er wordt ondertekend met de privésleutels die je invult.
6. De servicekosten worden per walletpaar gerekend: op BNB Chain toont de pagina 0.0005 BNB per walletpaar; op een andere keten geldt de hoofdvaluta van die keten, zoals de kostenregel onderaan de pagina aangeeft.

## Stappen

### 1. Privésleutels en ontvangstadressen invullen

Open de pagina en controleer of het netwerk rechtsboven BNB Chain is (je kunt ook direct met `?chainId=56` binnenkomen). Laat je het tokenadres leeg, dan verstuur je BNB; vul je een contractadres in, dan gaat dat token mee.

Links vul je bij «Verzendadressen (privésleutels)» één privésleutel per regel in, rechts bij «Ontvangstadressen» één adres per regel; beide kanten worden per rij aan elkaar gekoppeld. Bij veel wallets klik je op «Paarbestand uploaden»; de CSV bevat per regel een paar «privésleutel, ontvangstadres», met optioneel een bedrag. Ken je het formaat niet, klik dan op «Sjabloon downloaden».

Bij het verlaten van een veld worden dubbele regels automatisch verwijderd, en onderaan zie je «Verzendwallets: N / ontvangstadressen: N». Pas als beide getallen gelijk zijn, kun je verder.

<figure><img src="../.gitbook/assets/en-mm-step1-pairs.png" alt=""><figcaption><p>Vul per regel de privésleutel en het ontvangstadres in en klik op «Volgende» (de privésleutels zijn in de afbeelding afgeschermd)</p></figcaption></figure>

### 2. Bedragsmodus en verzendinterval kiezen

Klik op «Volgende» om naar de bevestigingspagina te gaan. Boven aan de pagina geven vier getallen je meteen het totaal: bezit, aantal paren, totaal van de overboekingen en geschatte gas.

* **Overboekingsbedrag**: vast bedrag, volledig saldo, een vast saldo behouden, willekeurig binnen een bereik, of per rij zelf invullen. Bij «volledig saldo» worden bij de native coin eerst de servicekosten en gas afgetrokken voordat er wordt verstuurd; bij «per rij zelf invullen» vul je in de tabel hieronder de kolom «Aantal» regel voor regel in.
* **Verzendinterval**: geen interval, vast interval of willekeurig interval. Zonder interval gaan er per batch maximaal 5 bronwallets tegelijk; met een interval wacht de tool op de bevestiging van de vorige transactie voordat de volgende vertrekt.

De tabel toont per paar «verzendwallet / saldo / ontvangstadres / aantal». Is het saldo niet genoeg voor de overboeking, de servicekosten en de gas, dan wordt het aantal rood gemarkeerd en zie je daaronder waarom. Met het vernieuwingspictogram naast «Saldo» lees je het saldo opnieuw uit.

<figure><img src="../.gitbook/assets/en-mm-step2-confirm.png" alt=""><figcaption><p>Bevestigingspagina: bedragsmodus, verzendinterval en de controlelijst per paar</p></figcaption></figure>

### 3. Servicekosten controleren en versturen

Onderaan de pagina staan de servicekosten van de huidige keten, bijvoorbeeld op BNB Chain «Kosten: 0.0005 BNB per walletpaar», dus 3 paren kosten 0.0015 BNB. Klopt dat, klik dan op «Transacties versturen».

Bij het versturen ondertekent de privésleutel van de bronwallet lokaal en wordt de transactie direct uitgezonden; je hoeft niet per transactie in een browserwallet te bevestigen. Tussendoor kun je op «Stoppen» klikken; dat stopt alleen de paren die nog moeten. Mislukte paren kun je los opnieuw proberen en het resultaat kun je als CSV exporteren om af te stemmen.

<figure><img src="../.gitbook/assets/en-mm-fee.png" alt=""><figcaption><p>De servicekosten per walletpaar staan onderaan de pagina; controleer ze nog één keer voor het versturen</p></figcaption></figure>

## Resultaat en belangrijke opmerkingen

* Elk paar stuurt eerst het bezit naar de ontvanger en betaalt daarna apart de servicekosten (is het tarief op die keten 0, dan is er alleen de overboeking); de gas voor beide transacties komt van de bronwallet.
* Mislukt alleen de servicekostenbetaling, dan zijn de tokens al verstuurd. Het resultaat markeert dat apart met «servicekosten niet verstuurd»; betaal die ene transactie dan na en verstuur het hele paar niet opnieuw.
* Dezelfde verzendwallet mag niet twee keer voorkomen; bij gelijktijdig versturen botsen de nonces. Wil één wallet naar meerdere adressen sturen, gebruik dan de gewone bulkverzending.
* Voor ERC-20 is geen goedkeuring (approve) nodig: de bronwallet stuurt het token direct naar de ontvanger.
* De privésleutel blijft alleen in het geheugen van het huidige tabblad voor het lokaal ondertekenen; die wordt niet geüpload en ook niet in een formulierconcept opgeslagen.
* Kies je bij de native coin «volledig saldo», dan blijft er ruimte over voor servicekosten en gas, zodat de wallet niet leegloopt en de transactie nog kan vertrekken.

## Veelgestelde vragen (FAQ)

### Q: Wat is het verschil met gewoon bulk versturen?

**A:** Bij gewoon bulk versturen stuurt één wallet naar veel adressen; bij een vele-naar-vele-transfer hoort elke verzendwallet bij precies één ontvangstadres, dus elke overboeking komt van een ander adres.

### Q: Worden privésleutels geüpload of opgeslagen?

**A:** Nee. Ze staan alleen in het geheugen van het huidige tabblad, worden gebruikt om lokaal te ondertekenen, gaan niet naar de server en komen niet in een formulierconcept terecht.

### Q: Moet ik eerst goedkeuren om USDT en dergelijke te versturen?

**A:** Nee. De bronwallet stuurt het token direct naar de ontvanger en vraagt geen goedkeuring. Zorg dat elke bronwallet genoeg van de hoofdvaluta van de keten heeft voor de servicekosten en de gas.

### Q: Heeft één mislukte transactie invloed op de andere wallets?

**A:** Nee. De andere paren gaan gewoon door en de resultatentabel toont successen, fouten en nog niet verwerkte paren apart; met opnieuw proberen verstuur je alleen de niet-afgeronde paren en niet wat al gelukt is.

### Q: Hoe worden de servicekosten berekend?

**A:** Per paar, zonder staffelkorting op aantallen: op BNB Chain 0.0005 BNB per walletpaar, plus de gas van beide transacties per paar, die de bronwallet zelf betaalt.

### Q: Welke ketens worden ondersteund?

**A:** Alle EVM-ketens die je in het netwerkmenu rechtsboven kunt kiezen: BNB Chain, Ethereum, Base, Arbitrum, Polygon, opBNB, X Layer enz. De servicekosten per keten worden in de hoofdvaluta van die keten gerekend; na het wisselen van keten geldt de kostenregel onderaan de pagina.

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
