---
description: "Deploy een NFT-verkoopcontract met betaald minten en tot 8 niveaus verwijzingsbonus; stel prijs, betaalmunt en limiet per adres in."
---

# NFT-verkoop

**[Tool openen](https://www.gtokentool.com/nl/nft/sale?chainId=56)** <!-- tool-cta -->

NFT-verkoop deployt een contract op de keten waarmee betaald gemint kan worden: gebruikers minten tegen de prijs en betaalmunt die jij instelt, en verwijzers krijgen per niveau een bonus. Prijs, betaalmunt, maximum aantal en limiet per adres stel je bij het aanmaken in en kun je daarna in de console aanpassen.

Wil je alleen een NFT-collectie waaruit je kunt blijven minten, zonder prijs en bonus, gebruik dan [NFT aanmaken](nft-minting.md).



## Vereisten

1. Een EVM-wallet ([handleiding voor het installeren van MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)) met native munt voor de deploymentkosten en de gas.
2. Naam, symbool en beschrijving van de verkoop.
3. Een NFT-afbeelding; je kunt die uploaden of een `ipfs://`- / `https://`-link invullen.
4. Een gekozen mintprijs, betaalmunt, maximaal aantal en limiet per adres.
5. Wil je verwijzingsbonussen aanzetten, bedenk dan vooraf de percentages voor maximaal 8 niveaus.

## Stappen

### 1. Verbind je wallet en kies het netwerk

Open [https://www.gtokentool.com/nft/sale?chainId=56](https://www.gtokentool.com/nft/sale?chainId=56) en verbind je wallet. De pagina controleert of de NFT-verkoopfactory op het huidige netwerk is gedeployed.

<figure><img src="../.gitbook/assets/en-ft-sale-form.png" alt=""><figcaption><p>Vul de parameters van de NFT-verkoop in</p></figcaption></figure>

### 2. Vul de basisgegevens in

<figure><img src="../.gitbook/assets/en-ft-sale-basics.png" alt=""><figcaption><p>Vul de naam van de verkoop, het NFT-contract en de betaalmunt in</p></figcaption></figure>

* **Naam van de verkoop**: bijvoorbeeld `G Token Pass`.
* **Symbool van de verkoop**: bijvoorbeeld `GTP`.
* **Beschrijving van de verkoop**: wordt op de mintpagina getoond.

### 3. Vul de presentatiematerialen in

<figure><img src="../.gitbook/assets/en-ft-sale-artwork.png" alt=""><figcaption><p>Upload omslag en presentatiemateriaal</p></figcaption></figure>

* **NFT-afbeelding**: de afbeelding op de mintpagina; upload hem of plak een link.
* **Groepslink**: een Telegram-groepslink, bijvoorbeeld `https://t.me/gtoken`, die deelnemers te zien krijgen.

### 4. Stel de verkoopregels in

<figure><img src="../.gitbook/assets/en-ft-sale-rules.png" alt=""><figcaption><p>Stel prijs, aankooplimiet en tijd in</p></figcaption></figure>

* **Mintprijs**: wat een gebruiker betaalt om één NFT te minten.
* **Betaalmunt**: je kunt een gangbare betaalmunt van de keten kiezen of handmatig een ERC-20-adres invullen.
* **Maximaal aantal om te minten**: hoeveel er in deze ronde maximaal in de verkoop gaan.
* **Ontvangstadres**: het geld dat gebruikers betalen komt direct hier binnen; standaard je huidige wallet.
* **Maximum per adres**: hoeveel één adres maximaal kan minten; leeg laten betekent onbeperkt.

### 5. Stel verwijzingsbonussen in (optioneel)

Maximaal 8 niveaus; elk niveau keert een percentage van het mintbedrag uit aan de verwijzer op dat niveau. Met `Niveau toevoegen` voeg je er een toe en met de `✕` rechts verwijder je er een.

### 6. Controleer de kosten en maak de verkoop

Onderaan de pagina staat:

* **Deploymentkosten**: in de valuta van de huidige keten, zoals de pagina toont.
* **Platformkosten**: 2% over de omzet van de NFT-verkoop.

Controleer alles, klik op `NFT-verkoop aanmaken` en betaal de kosten en de gas in je wallet. Na een geslaagde aanmaak toont de pagina het adres van het verkoopcontract.

<figure><img src="../.gitbook/assets/en-ft-sale-submit.png" alt=""><figcaption><p>Controleer de kosten en maak de verkoop aan</p></figcaption></figure>

## Resultaat en belangrijke opmerkingen

* In [Mijn NFT-verkopen](https://www.gtokentool.com/nft/sales?chainId=56) zie je alle verkoopcontracten die je hebt aangemaakt; klik op «Console» om ze te beheren.
* In de console kun je de mintprijs, de verwijzingsbonussen en de mintlimieten wijzigen en blijven minten.
* Stuur de verkooplink naar gebruikers; zij kunnen dan volgens jouw regels minten.

## Veelgestelde vragen (FAQ)

### Q: Wat is het verschil tussen NFT-verkoop en NFT aanmaken?

**A:** NFT aanmaken deployt alleen een collectie; NFT-verkoop deployt een verkoopcontract met prijs, betaalmunt, aankooplimiet en verwijzingsbonus, bedoeld voor openbare verkoop.

### Q: Kan ik in mijn eigen token laten betalen?

**A:** Ja. Als betaalmunt kun je een gangbare munt van de keten kiezen, maar ook handmatig het adres van een willekeurige ERC-20-token invullen.

### Q: Hoeveel niveaus verwijzingsbonus zijn er maximaal?

**A:** Maximaal 8 niveaus; elk niveau keert een percentage van het mintbedrag uit aan de verwijzer op dat niveau.

### Q: Kan ik prijs en limieten na het aanmaken wijzigen?

**A:** Ja. Mintprijs, verwijzingsbonussen en mintlimieten kun je in de console blijven aanpassen.

### Q: Hoe worden de platformkosten geïnd?

**A:** 2% over de omzet van de NFT-verkoop, afgerekend op het moment dat een gebruiker bij het minten betaalt; bij de deployment komt daar een aparte vergoeding voor de deployment bij.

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
