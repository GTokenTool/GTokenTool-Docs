---
description: "Deploy een ERC-721 NFT-collectie: stel naam, symbool, beschrijving, aantal en omslag in en mint daarna zo vaak je wilt."
---

# NFT aanmaken

**[Tool openen](https://www.gtokentool.com/nl/nft?chainId=56)** <!-- tool-cta -->

Een NFT aanmaken betekent dat je een ERC-721-collectie op de keten deployt. Na het aanmaken kun je onbeperkt naar elk adres minten, en naam, symbool, beschrijving en omslag kun je later in de console wijzigen.

Deze pagina maakt alleen de collectie aan, zonder betaald minten en verwijzingsbonus. Wil je betaald minten, kijk dan bij [NFT-verkoop](nft-sale.md).



## Vereisten

1. Een EVM-wallet ([handleiding voor het installeren van MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)) met native munt voor de deploymentkosten en de gas.
2. Naam, symbool en beschrijving van de NFT.
3. Een omslagafbeelding. Je kunt een afbeelding uploaden of direct een `ipfs://`- of `https://`-link invullen.
4. Een gekozen maximum aantal; de pagina ondersteunt maximaal 7000.

## Stappen

### 1. Verbind je wallet en kies het netwerk

Open [https://www.gtokentool.com/nft?chainId=56](https://www.gtokentool.com/nft?chainId=56) en verbind je wallet. Op het huidige netwerk moet de NFT-collectiefactory al gedeployed zijn; de pagina meldt direct of dat zo is.

<figure><img src="../.gitbook/assets/en-ft-nft-collection-form.png" alt=""><figcaption><p>Vul de gegevens van de NFT-collectie in</p></figcaption></figure>

### 2. Vul de collectiegegevens in

<figure><img src="../.gitbook/assets/en-ft-nft-fields.png" alt=""><figcaption><p>Vul naam, symbool, aantal, eigenaaradres en omslag in</p></figcaption></figure>

* **NFT-naam**: de naam van de collectie, bijvoorbeeld `G Token Pass`.
* **NFT-symbool**: het symbool van de collectie, bijvoorbeeld `GTP`.
* **NFT-beschrijving**: wordt in het contract gezet; mag leeg blijven.
* **Aantal NFT's**: het maximale aantal van de collectie, niet meer dan 7000.
* **Eigenaaradres**: standaard je huidige wallet, maar je kunt ook een ander adres invullen.
* **Logo-URL**: upload een omslagafbeelding of plak direct een afbeeldingslink.

De pagina berekent vooraf het contractadres na de deployment, zodat je dat nog kunt controleren.

### 3. Aanmaken

Controleer de deploymentkosten en klik op `NFT aanmaken`; betaal de kosten en de gas in je wallet. Na een geslaagde aanmaak toont de pagina het NFT-contractadres.

<figure><img src="../.gitbook/assets/en-ft-nft-submit.png" alt=""><figcaption><p>Controleer de deploymentkosten en klik op «NFT aanmaken»</p></figcaption></figure>

## Resultaat en belangrijke opmerkingen

* In [Mijn NFT's](https://www.gtokentool.com/nft/mine?chainId=56) zie je alle collecties die je hebt aangemaakt; klik op «Console» om ze te beheren.
* In de console kun je naam en omslag wijzigen en blijven minten naar elk adres.
* Wil je een prijs, een aankooplimiet en verwijzingsbonus, deploy dan apart een verkoopcontract via [NFT-verkoop](nft-sale.md).

## Veelgestelde vragen (FAQ)

### Q: Wat is het verschil tussen NFT aanmaken en NFT-verkoop?

**A:** NFT aanmaken deployt alleen een collectie waaruit je daarna naar behoefte mint; NFT-verkoop deployt een verkoopcontract met prijs, betaalmunt, aankooplimiet en verwijzingsbonus, bedoeld voor openbare verkoop.

### Q: Hoeveel NFT's kan één collectie maximaal bevatten?

**A:** De pagina staat maximaal 7000 toe.

### Q: Welke afbeeldingsformaten worden ondersteund?

**A:** Gangbare formaten als JPG, PNG, GIF en SVG werken; je kunt ook direct een `ipfs://`- of `https://`-link invullen.

### Q: Kan ik naam en omslag na het aanmaken wijzigen?

**A:** Ja. Na het aanmaken kun je naam, symbool, beschrijving en omslag in de console wijzigen.

### Q: Op welke keten staat de NFT die ik aanmaak?

**A:** Op het netwerk dat je nu hebt gekozen. Wissel je van netwerk, dan maak je een contract op een andere keten aan.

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
