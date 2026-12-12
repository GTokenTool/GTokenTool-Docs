# Token maken op TRON in één klik

**[Tool openen](https://tron.gtokentool.com/createToken)** <!-- tool-cta -->

Met de Tron-tool van GTokenTool maak je op TRON een standaard TRC-20-token of een TRC-20-token met transferbelasting. Je vult de naam, het symbool, de decimalen, de totale supply en het beheerdersadres in, ondertekent met je wallet en het contract staat live. Je schrijft geen code.

De deploykosten van het platform zijn vast **500 TRX**. De energie die je nodig hebt, huurt het platform op het moment dat je op aanmaken klikt automatisch tegen marktprijs; vooraf staken is niet nodig. Een standaardtoken vraagt ongeveer **720,000** energie, een tax-token ongeveer **950,000**. De pagina toont het verwachte totaal op basis van de actuele prijs.

## Videotutorial

{% embed url="https://youtu.be/MRlMsS9LBxg" %}

## Vereisten

1. TronLink, of een andere browserextensie die een Tron-object injecteert.
2. Genoeg TRX in je wallet: 500 TRX platformkosten + energieleasing + een beetje bandbreedte. De prijsopgave op de pagina is leidend.
3. Bedenk de naam, het symbool, de decimalen en de totale supply van het token. Decimalen zijn een geheel getal van 0–18, standaard 6.
4. Kies netwerk «Mainnet». Wil je eerst oefenen, schakel dan naar testnet; tokens van testnet hebben geen waarde en staan op een aparte boekhouding, los van mainnet.

## Stappen

### 1. Open de aanmaakpagina en verbind je wallet

Open de pagina: [https://tron.gtokentool.com/createToken](https://tron.gtokentool.com/createToken)

Controleer eerst of rechtsboven het netwerk op «Mainnet» staat en klik op «Wallet verbinden». Kies in het walletvenster TronLink en geef toestemming. Bovenaan de pagina toont «Energieplan» het energie- en bandbreedtesaldo van het huidige adres. Heb je geen energie, dan hoef je niet vooraf te staken: zodra je op «Aanmaken starten» klikt, wordt het ontbrekende deel automatisch tegen marktprijs gehuurd.

<figure><img src="../.gitbook/assets/en-tron2-create-connect.png" alt="Wallet verbinden"><figcaption><p>Controleer rechtsboven het netwerk en verbind je wallet</p></figcaption></figure>

### 2. Kies het tokentype

De pagina biedt twee TRC-20-contracten:

* **Standaardtoken**: een gewone TRC-20; transfers worden niet belast. De deploy vraagt ongeveer 720,000 energie.
* **Tax-token**: elke transfer houdt markt- en burnkosten in. Beide percentages stel je bij de deploy in (elk 0–100) en daarna zijn ze niet meer te wijzigen; het burn-deel gaat naar `0xdead`. De deploy vraagt ongeveer 950,000 energie.

Wil je alleen een gewoon token, kies dan standaardtoken.

<figure><img src="../.gitbook/assets/en-tron2-create-type.png" alt="Tokentype kiezen"><figcaption><p>Kies een standaardtoken of een tax-token</p></figcaption></figure>

### 3. Vul de tokengegevens in

* **Volledige naam**: de volledige naam van het token, bijvoorbeeld `GToken`.
* **Symbool**: de ticker die wallets en koerssites tonen, bijvoorbeeld `GT`.
* **Decimalen**: een geheel getal van 0 tot 18, standaard 6.
* **Totale supply**: wordt bij de deploy in één keer volledig gemint naar het beheerdersadres. Het contract heeft geen mintfunctie, dus het totaal verandert daarna niet meer.
* **Beheerdersadres**: het walletadres dat de tokens gaat houden, meestal de wallet die nu verbonden is. Dit adres wordt de owner van het contract en houdt alleen de rechten om het eigendom over te dragen (transferOwnership) en ervan af te zien (renounceOwnership). Er is geen ingang om te pauzeren, een blacklist te gebruiken of het belastingtarief aan te passen.

<figure><img src="../.gitbook/assets/en-tron2-create-fields.png" alt="Tokengegevens invullen"><figcaption><p>Vul de tokengegevens in</p></figcaption></figure>

### 4. Controleer de kosten en maak het token aan

Onderaan het formulier zie je live wat deze deploy kost:

* **Deploykosten**: vast 500 TRX, geïnd door het contract van het platform.
* **Energieleasing**: de benodigde energie wordt tegen de actuele marktprijs automatisch gehuurd; voor een standaardtoken vanaf ongeveer 63 TRX, voor een tax-token meer. De opgave op de pagina is leidend.
* **Bandbreedte**: houd wat extra TRX achter om de verbrande bandbreedte te betalen.

Controleer of het totaal bij «Verwacht nodig» binnen je walletsaldo past en klik op «Aanmaken starten». Controleer de transactie in het TronLink-venster en bevestig. Zodra de transactie on-chain is bevestigd, toont de pagina het contractadres van het nieuwe token en de contractbroncode die bij deze deploy is gebruikt.

<figure><img src="../.gitbook/assets/en-tron2-create-fee.png" alt="Kosten controleren en aanmaken"><figcaption><p>Controleer de kosten en klik op «Aanmaken starten»</p></figcaption></figure>

### 5. Open source publiceren (optioneel)

De pagina levert de Solidity-broncode die bij de deploy is gebruikt (Solidity v0.8.6, optimizer aan, 200 runs, MIT-licentie). Dien deze broncode in bij TronScan voor verificatie; daarmee staat het contract als open source gemarkeerd. De stappen staan in de handleiding «Token open source».

{% hint style="info" %}
De prijs van energieleasing beweegt mee met de markt. Het totaal dat de pagina bij «Verwacht nodig» toont, is vóór het bevestigen leidend.
{% endhint %}

## Resultaat en belangrijke opmerkingen

* De pagina toont het contractadres en je vindt het terug op [TronScan](https://tronscan.org); daarmee is de deploy gelukt.
* De totale supply wordt bij de deploy in één keer gemint; daarna kun je niet bijminten.
* De markt- en burnkosten van een tax-token staan bij de deploy vast en zijn daarna niet meer te wijzigen; het burn-deel gaat naar `0xdead`.
* De owner heeft alleen de rechten om over te dragen en af te zien; er is geen ingang om te pauzeren, een blacklist te gebruiken of de kosten aan te passen.
* Testnet en mainnet zijn twee aparte ketens; tokens die je op testnet maakt, verschijnen niet op mainnet.

## Veelgestelde vragen

### Q: Moet ik vooraf energie staken om een token te maken?

**A:** Nee. Bij «Aanmaken starten» wordt de ontbrekende energie automatisch tegen marktprijs gehuurd. Zorg alleen dat er genoeg TRX in je wallet staat voor de platformkosten, de huur en de bandbreedte.

### Q: Hoeveel TRX moet ik klaarzetten?

**A:** De platformkosten zijn vast 500 TRX, plus energieleasing en een beetje bandbreedte. De pagina toont het totaal bij «Verwacht nodig»; er is geen vaste TRX-drempel.

### Q: Kan ik na de deploy nog bijminten?

**A:** Nee. Zowel het standaardtoken als het tax-token mint de volledige supply in de constructor. Het contract heeft geen mintfunctie.

### Q: Hoe kies ik tussen een standaardtoken en een tax-token?

**A:** Wil je geen transferbelasting, kies dan standaardtoken. Wil je bij elke transfer markt- en burnkosten inhouden, kies dan tax-token; beide percentages stel je bij de deploy in en daarna zijn ze niet meer te wijzigen.

### Q: Hoe maak ik het contract open source op TronScan?

**A:** Dien de Solidity-broncode van de pagina (v0.8.6, optimizer 200 runs, MIT-licentie) in bij TronScan voor verificatie. Na goedkeuring staat het contract als open source vermeld.

## Verbind met GTokenTool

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
