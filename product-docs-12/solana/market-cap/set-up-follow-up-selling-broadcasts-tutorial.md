---
description: "Stuur de resultaten van de copy-sellbot naar een Telegram-groep."
---

# Copy-sellmeldingen instellen

**[Tool openen](https://sol.gtokentool.com/nl/market/followUpSell)** <!-- tool-cta -->

Met de copy-sellbot kun je de opgevangen kooporders en verkoopresultaten naar een Telegram-groep van jouw keuze sturen. Daarvoor heb je eerst het groeps-ID nodig, nodig je de meldingsbot uit in de groep en vul je daarna op de copy-sellpagina het groeps-ID in.

## Vereisten

1. Een werkend Telegram-account en een groep om de meldingen in te ontvangen (begin bij voorkeur met een testgroep).
2. Het groeps-ID. Je kunt dat via een bot opvragen; hoe dat werkt, staat hieronder. Het ID van een supergroep begint meestal met `-100`.
3. De pagina van de copy-sellbot geopend, klaar om «Groeps-ID» in te vullen. Zie [Copy-sellbot op Solana](solana-follow-up-robot-tutorial.md) voor de verdere instellingen.

## Stappen

### 1. Telegram-groeps-ID opvragen

Nodig <mark style="color:purple;">@raw\_data\_bot</mark> uit in de groep en stuur `/start`. De bot stuurt de volledige gegevens van de groep terug, inclusief het groeps-ID. Noteer dat ID; je hebt het zo nodig op de copy-sellpagina.

Voorbeeld (de cijfers zijn placeholders, gebruik je eigen groeps-ID):

```
P.S. Your ID: 123456789
This group ID: -100xxxxxxxxxx
```

`This group ID` is het ID dat je moet invullen. Bij een supergroep begint het groeps-ID meestal met `-100`.

### 2. De meldingsbot uitnodigen

Nodig in dezelfde groep <mark style="color:purple;">@hdjfnmdbot</mark> uit. Daarna moet je op de copy-sellpagina de meldingen aanzetten en het groeps-ID invullen, anders worden er geen meldingen verstuurd.

### 3. Het groeps-ID op de copy-sellpagina invullen

Open de pagina van de copy-sellbot: [https://sol.gtokentool.com/zh-CN/market/followUpSell](https://sol.gtokentool.com/zh-CN/market/followUpSell)

Zoek onder «Verkoopregels» het blok «Meldingen en infrastructuur». Dat is optioneel: zonder invulling werkt de monitoring gewoon. Op de copy-sellpagina staat «Telegram-meldingen» standaard aan. Vul bij «Groeps-ID» het ID in dat je net hebt gekopieerd; de placeholder is «Voer je Telegram-groeps-ID in».

<figure><img src="../../.gitbook/assets/a5-followupsell-telegram.png" alt="Telegram-meldingen en groeps-ID onder Meldingen en infrastructuur"><figcaption><p>Vul bij «Groeps-ID» je Telegram-groeps-ID in</p></figcaption></figure>

Start daarna de monitoring en laat de pagina open staan. Klopt de configuratie, dan verschijnen er verkoopberichten in de groep. De afbeelding hieronder is een ouder meldingsformaat: alleen om de opbouw van het bericht te vergelijken, niet het resultaat van deze sessie.

<figure><img src="../../.gitbook/assets/photo_2025-07-18_11-28-52.jpg" alt="Voorbeeld van een Telegram-verkoopbericht"><figcaption><p>Voorbeeld van het Telegram-meldingsformaat (niet het resultaat van deze sessie)</p></figcaption></figure>

## Resultaat en belangrijke opmerkingen

* Een verkeerd groeps-ID, een ontbrekende uitnodiging voor <mark style="color:purple;">@hdjfnmdbot</mark> of «Telegram-meldingen» dat niet aanstaat, kan ervoor zorgen dat je geen berichten krijgt.
* «Meldingen en infrastructuur» is optioneel: zonder groeps-ID werkt de monitoring ook, er gaat alleen niets naar Telegram.
* Laat de copy-sellpagina open staan zolang de bot draait, anders kunnen monitoring en meldingen stoppen.
* Deel je echte persoonlijke ID of groeps-ID niet in het openbaar.

## Veelgestelde vragen

### Q: Waarom krijg ik nog steeds geen meldingen?

**A:** Loop dit na: is <mark style="color:purple;">@hdjfnmdbot</mark> uitgenodigd in de groep; staat «Telegram-meldingen» aan op de copy-sellpagina en is het juiste groeps-ID ingevuld; is de monitoring gestart en staat de pagina nog open.

### Q: Kan ik copy-sell gebruiken zonder groeps-ID?

**A:** Ja. De pagina zegt zelf «optionele instelling, zonder invulling werkt de monitoring gewoon». Het groeps-ID bepaalt alleen of er iets naar Telegram gaat.

### Q: Waar vul ik het groeps-ID in op de copy-sellpagina?

**A:** Op de pagina uit [Copy-sellbot op Solana](solana-follow-up-robot-tutorial.md), in «Meldingen en infrastructuur», bij «Telegram-meldingen» en «Groeps-ID».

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
