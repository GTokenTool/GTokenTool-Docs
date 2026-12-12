---
description: "Bekijk de token- en LP-vergrendelingen die je wallet heeft aangemaakt: ontgrendelen, de looptijd verlengen en meer vergrendelen."
---

# Mijn lockrecords: ontgrendelen, verlengen en bijvergrendelen

**[Tool openen](https://www.gtokentool.com/nl/lockrecords?chainId=56)** <!-- tool-cta -->

Zowel tokenvergrendelingen als LP-vergrendelingen komen na het aanmaken in «Mijn lockrecords». Daar staan al je records per wallet, en het vergrendelde aantal, het al ontgrendelde aantal, de ontgrendeltijd en de status worden rechtstreeks uit het contract op de blockchain gelezen.

## Vereisten

1. Een EVM-wallet ([MetaMask installeren](../fu-zhu-xin-xi/metamask-installation.md)).
2. Verbind de wallet waarmee je de vergrendeling hebt aangemaakt en schakel naar het juiste netwerk.
3. Lockrecords worden per wallet en per keten bijgehouden; met een andere wallet of een ander netwerk zie je ze niet.

## Stappen

### 1. Pagina openen en wallet verbinden

Open [https://www.gtokentool.com/lockrecords?chainId=56](https://www.gtokentool.com/lockrecords?chainId=56), verbind de wallet waarmee je hebt vergrendeld en kies het juiste netwerk.

<figure><img src="../.gitbook/assets/en-lock2-records-2026-12.png" alt=""><figcaption><p>Mijn lockrecords: token- en LP-vergrendelingen bij elkaar</p></figcaption></figure>

De lijst toont zowel token- als LP-vergrendelingen, met recordnummer, type, token- of LP-adres, naam van de vergrendeling, vergrendeld aantal, al ontgrendeld aantal, ontgrendeltijd en status.

Is de lijst leeg, controleer dan of je de wallet hebt verbonden waarmee je hebt vergrendeld en of het netwerk rechtsboven goed staat.

### 2. Records zoeken

Vul het volledige token- of LP-adres in het zoekveld en klik op `Zoeken` om alleen de vergrendelingen van dat token of die LP te zien. Met `Terug naar alles` zie je weer de volledige lijst.

### 3. Ontgrendelen

Na het verstrijken van de ontgrendeltijd wordt de status ontgrendelbaar. Klik in die regel op `Ontgrendelen` en bevestig de transactie in je wallet; de vergrendelde tokens of LP komen terug in de huidige wallet.

Voor de termijn is er geen ontgrendeloptie en het contract ondersteunt ook geen eerder ontgrendelen.

### 4. De looptijd verlengen

<figure><img src="../.gitbook/assets/en-lock-records-extend.png" alt=""><figcaption><p>Na «Vergrendelingsduur verlengen» vul je een latere ontgrendeltijd in</p></figcaption></figure>


Klik rechts in het record op `Vergrendelingsduur verlengen` en kies een moment dat later ligt dan de huidige ontgrendeltijd. Na bevestiging blijft het vergrendelde aantal gelijk en schuift alleen de ontgrendeltijd op.

### 5. Meer vergrendelen

Klik rechts in het record op `Meer vergrendelen` en vul het nieuwe totaal in. Het extra bedrag moet je eerst goedkeuren en daarna wordt het vergrendeld. Na bevestiging blijft de ontgrendeltijd gelijk en neemt alleen het vergrendelde aantal toe.

Het contract ondersteunt alleen meer vergrendelen, niet minder; vul je minder in dan er nu vergrendeld is, dan wordt dat geweigerd.

## Resultaat en belangrijke opmerkingen

* Na het ontgrendelen van een tokenvergrendeling komen de tokens terug in je wallet en kun je ze normaal versturen of verhandelen.
* Na het ontgrendelen van een LP-vergrendeling krijg je LP-tokens terug; de pool opheffen doe je nog steeds op de betreffende DEX.
* Verlengen en bijvergrendelen kunnen alleen omhoog; eerder ontgrendelen of minder vergrendelen kan niet.
* Elke stap kost gas; de status en aantallen in een record zijn wat het contract on-chain teruggeeft.

## Veelgestelde vragen (FAQ)

### Q: Waarom staat mijn vergrendelde token niet in de lijst?

**A:** Controleer of je de wallet hebt verbonden waarmee je hebt vergrendeld en of het netwerk klopt. Lockrecords worden per wallet en per keten bijgehouden; met een andere wallet of een ander netwerk zie je ze niet.

### Q: Kan ik eerder ontgrendelen?

**A:** Nee. De ontgrendeltijd staat in het lockcontract en voor die tijd kun je niet eerder opnemen.

### Q: Kan ik meteen verkopen na het ontgrendelen?

**A:** Na het ontgrendelen van een tokenvergrendeling komen de tokens terug in je wallet en kun je ze normaal versturen of verhandelen; na het ontgrendelen van een LP-vergrendeling krijg je LP-tokens terug en moet je naar de betreffende DEX om de pool op te heffen.

### Q: Kan ik minder vergrendelen?

**A:** Nee. Het lockcontract ondersteunt alleen toevoegen, niet verminderen; verlengen kan ook alleen naar een later moment.

### Q: Hoe laat ik de community zien dat de liquiditeit vergrendeld is?

**A:** Stuur het lockcontractadres of de transactiehash naar de community; ontgrendeltijd en vergrendeld aantal zijn openbaar te controleren in een block explorer.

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
