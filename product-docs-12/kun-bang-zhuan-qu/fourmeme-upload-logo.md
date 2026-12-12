---
description: "Upload je logo eerst op Four.meme of een andere openbare plek, kopieer de static-link en plak die in de Four-zone van GTokenTool."
---

# Logo uploaden voor FOUR.MEME

**[Tool openen](https://www.gtokentool.com/nl/bundle)** <!-- tool-cta -->

De Four-zone van GTokenTool bewaart geen afbeeldingen. Je uploadt het logo eerst op Four.meme (of een andere openbaar bereikbare afbeeldingshost), kopieert de link in de vorm van `https://static.four.meme/...` en plakt die in het veld Logo-URL van de Four-zone.

## Vereisten

1. Een logo-afbeelding: JPG / PNG / GIF / SVG, bij voorkeur niet groter dan 1 MB.
2. Een browser waarin je de aanmaakpagina van Four.meme kunt openen.
3. Een BSC-wallet ([MetaMask installeren](../fu-zhu-xin-xi/metamask-installation.md)).
4. De Four-zone van GTokenTool: [https://www.gtokentool.com/bundle](https://www.gtokentool.com/bundle).

## Stappen

### 1. Upload de afbeelding op Four.meme en kopieer de static-link

Open de aanmaakpagina van Four.meme en upload je logo. Druk daarna op F12 om de ontwikkelaarstools van de browser te openen, ga naar het paneel Network, filter op `static.four.meme` en kopieer het afbeeldingsadres dat na het uploaden is teruggekomen.

<figure><img src="../.gitbook/assets/image (432).png" alt=""><figcaption><p>Na het uploaden op Four.meme vind je de static.four.meme-link in het Network-paneel</p></figcaption></figure>

<figure><img src="../.gitbook/assets/image (433).png" alt=""><figcaption><p>De afbeeldingslink kopiëren</p></figcaption></figure>

Four.meme kan zijn pagina aanpassen; het enige dat telt is dat je een afbeeldingslink hebt die je in een incognitovenster direct kunt openen.

### 2. Plak de link in de Four-zone en ga verder met aanmaken

Open de [Four-zone](https://www.gtokentool.com/bundle) en plak de link bij «Tokeninformatie → Logo-URL» in het vak «Afbeeldingslink plakken».

Controleer of het voorbeeld links goed wordt weergegeven, vul tokennaam, symbool en beschrijving in en rond het aanmaken af volgens [FOUR: token maken met gebundelde aankoop](four-create-and-buy.md).

<figure><img src="../.gitbook/assets/en-bz-bundle-logo-url.png" alt=""><figcaption><p>De static.four.meme-link plakken in het veld Logo-URL van de Four-zone</p></figcaption></figure>

## Resultaat en belangrijke opmerkingen

* De afbeelding staat op Four.meme of op de host die jij kiest en gaat niet via GTokenTool; GTokenTool neemt alleen de link mee in de aanmaakparameters.
* De link moet een openbaar bereikbaar `https://`-adres zijn; `blob:`, een lokaal bestandspad of een link waarvoor je moet inloggen werkt niet.
* Links van `static.four.meme` zijn het betrouwbaarst; gebruik je een andere host, controleer dan eerst of de link in een incognitovenster direct opent.
* Houd de afbeelding bij voorkeur onder 1 MB; JPG / PNG / GIF / SVG worden ondersteund.
* Controleer het voorbeeld nog één keer voor je verstuurt; het logo later wijzigen kan door de regels van Four.meme beperkt zijn.

## Veelgestelde vragen (FAQ)

### Q: Waar upload ik het logo?

**A:** Op de aanmaakpagina van Four.meme; met stap 1 van deze pagina krijg je de `static.four.meme`-link. Je kunt ook een andere openbare host gebruiken, zolang je een link hebt die direct opent.

### Q: Welk formaat moet de link hebben?

**A:** Bij voorkeur `https://static.four.meme/...`; andere `https://`-afbeeldingslinks werken ook, maar moeten openbaar bereikbaar zijn.

### Q: Het voorbeeld blijft leeg na het plakken van de link?

**A:** Controleer eerst of de link in een incognitovenster direct opent en of het geen `blob:`- of lokaal pad is; opent die niet, upload de afbeelding dan opnieuw en kopieer de nieuwe link.

### Q: Hoe groot mag de afbeelding zijn?

**A:** Bij voorkeur niet groter dan 1 MB; een vierkante afbeelding ziet er het beste uit. JPG / PNG / GIF / SVG worden ondersteund.

### Q: Kan ik het logo na het aanmaken nog wijzigen?

**A:** Dat hangt af van de regels van Four.meme en of het tokencontract de metadata mag bijwerken. Controleer het voorbeeld voor het versturen, zodat je het niet achteraf hoeft te wijzigen.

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
