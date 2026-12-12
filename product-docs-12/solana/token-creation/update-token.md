---
description: "Wijzig naam, symbool, logo, beschrijving en socials van je token, zolang je het updaterecht nog hebt."
---

# Solana-tokeninfo wijzigen

**[Tool openen](https://sol.gtokentool.com/nl/Token/management/actions/update)** <!-- tool-cta -->

Deze tutorial laat zien hoe je de on-chain informatie (metadata) van een al uitgegeven token aanpast: naam, symbool, logo, beschrijving, website en socials. Dat is handig bij een rebranding, een nieuw logo of een fout die je bij het aanmaken hebt gemaakt.

Of het kan, hangt af van het updaterecht (update authority): alleen als je bij het aanmaken geen afstand hebt gedaan van het updaterecht én de wallet waarmee je nu verbonden bent dat recht heeft, kun je iets wijzigen. Zodra het recht is opgegeven, blijft de info zoals die is.

## Videotutorial

{% embed url="https://youtu.be/6J1c61mLBfI" %}

## Vereisten

1. Een Solana-wallet met het updaterecht op dit token.
2. Genoeg SOL in de wallet om de kosten te betalen: het wijzigen van tokeninfo kost 0.05 SOL.
3. Het adres van het token dat je wilt wijzigen, plus de nieuwe naam, het symbool, het logo enz.

## Stappen

### 1. De updatepagina openen en je wallet verbinden

Open de updatepagina: [https://sol.gtokentool.com/zh-CN/Token/management/actions/update](https://sol.gtokentool.com/zh-CN/Token/management/actions/update)

Verbind je wallet en kies bij de netwerknode **Main** (mainnet).

<figure><img src="../../.gitbook/assets/en-soltokb-update-connect.png" alt=""><figcaption><p>Wallet verbinden en mainnet kiezen</p></figcaption></figure>

### 2. Het token invoeren en controleren of je het updaterecht hebt

Voer het tokenadres in; de pagina laadt de huidige info van het token.

<figure><img src="../../.gitbook/assets/en-soltokb-update-loaded.png" alt=""><figcaption><p>Tokenadres invoeren en tokeninfo laden</p></figcaption></figure>

Heeft de huidige wallet geen updaterecht, dan meldt de pagina onderaan dat wijzigen niet mogelijk is. Verbind dan een wallet die het updaterecht wel heeft. Is het updaterecht al opgegeven, dan valt er niets meer aan de info te veranderen.

<figure><img src="../../.gitbook/assets/en-soltokb-update-noperm.png" alt=""><figcaption><p>Zo ziet het eruit zonder recht</p></figcaption></figure>

### 3. De nieuwe tokeninfo invullen

Zodra vaststaat dat je het updaterecht hebt, vul je in wat je wilt aanpassen:

**Tokennaam**: de naam van het token (bijvoorbeeld GTEST). Engels, Chinees of een mix daarvan mag, maximaal 32 tekens.

**Tokensymbool**: de afkorting van het token (bijvoorbeeld GTT). Maximaal 10 tekens.

**Logo**: de tokenafbeelding, die onder meer in wallets verschijnt. De afbeelding mag maximaal 2 MB zijn.

De volgende velden zijn optioneel:

**Beschrijving (optioneel)**: een korte omschrijving van het token.

**Officiële website**: link naar de website van het project.

**Telegram**: je Telegram-link.

**Twitter**: je Twitter- (X-)link.

**Discord**: je Discord-link.

### 4. Op “Bevestigen” klikken en de wijziging versturen

Controleer de gegevens en klik op “Bevestigen”. Wanneer je wallet om bevestiging van de transactie vraagt, klik je op “`Confirm`”.

<figure><img src="../../.gitbook/assets/image (455).png" alt=""><figcaption><p>Bevestigen in de wallet</p></figcaption></figure>

{% hint style="warning" %}
Meestal betekent een geslaagde afschrijving dat de info is gewijzigd. Is er geld afgeschreven maar meldt de pagina dat wijzigen is mislukt, klik dan niet opnieuw. Zoek eerst het contractadres op in een Solana-explorer en controleer of de info al is aangepast.
{% endhint %}

### 5. Controleren of de wijziging is gelukt

Je kunt de tokeninfo in je wallet bekijken of het tokenadres opzoeken in de [Solana-explorer](https://solscan.io/).

<figure><img src="../../.gitbook/assets/image (460).png" alt=""><figcaption><p>On-chain info naast elkaar vergeleken</p></figcaption></figure>

## Resultaat en aandachtspunten

* Staat de nieuwe info in de Solana-explorer, dan is de wijziging gelukt. De on-chain gegevens zijn direct bijgewerkt; de wallet laat het pas zien als hij de gegevens opnieuw heeft opgehaald.
* Zolang je geen afstand doet van het updaterecht, kun je de info in principe onbeperkt wijzigen. Denk aan de lange termijn van je project en ga er zorgvuldig mee om.

## Veelgestelde vragen (FAQ)

### Q: Welke tokeninfo kan ik via GTokenTool wijzigen?

**A:** Je kunt de volledige tokennaam, het symbool, het logo, de beschrijving en de bijbehorende links aanpassen, kortom de metadata.

### Q: Wat kost het wijzigen van tokeninfo?

**A:** Het wijzigen van tokeninfo kost 0.05 SOL.

### Q: Is de wijziging direct zichtbaar?

**A:** Ja. De on-chain gegevens worden direct bijgewerkt. In je wallet verandert er pas iets nadat de wallet de gegevens opnieuw heeft opgehaald.

## Verbind met GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram-community**: [Word lid van de officiële groep](https://t.me/gtokentool)
* **Twitter (X)**: [Volg de laatste updates](https://x.com/gtokentool)
* **Officiële documentatie**: [Lees de GitBook-docs](https://docs.gtokentool.com/)
* **Open source**: [Bezoek de GitHub-repository](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Videotutorials**: [Abonneer je op het YouTube-kanaal](https://www.youtube.com/@GTokenTool)

> **Risicowaarschuwing en disclaimer**
>
> GTokenTool behoudt zich het recht voor deze kennisgeving op elk moment, om welke reden dan ook en naar eigen goeddunken te wijzigen, aan te passen of in te trekken, zonder voorafgaande kennisgeving.
>
> Bovenstaande informatie is alleen bedoeld als algemene informatie. GTokenTool doet geen aanbevelingen en geeft geen garanties met betrekking tot virtuele activa, producten of promoties op dit platform. De prijzen van virtuele activa schommelen sterk en beleggen of handelen in virtuele activa brengt grote risico's met zich mee. **Investeer voorzichtig.**
