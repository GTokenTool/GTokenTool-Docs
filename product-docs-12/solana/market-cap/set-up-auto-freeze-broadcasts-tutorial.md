---
description: "Stuur de meldingen van automatisch bevriezen naar een Telegram-groep."
---

# Auto-freezemeldingen instellen

**[Tool openen](https://sol.gtokentool.com/nl/market/autoFreeze)** <!-- tool-cta -->

Met automatisch bevriezen kun je gedetecteerde situaties naar een Telegram-groep van jouw keuze sturen, zodat je eerst kunt beoordelen en daarna handelen; je kunt het ook samen met automatisch bevriezen gebruiken. Daarvoor heb je eerst het groeps-ID nodig, nodig je de meldingsbot uit in de groep en ga je daarna terug naar de auto-freezepagina om de meldingen aan te zetten en het groeps-ID in te vullen.

## Vereisten

1. Een werkend Telegram-account en een groep om de meldingen in te ontvangen (begin bij voorkeur met een testgroep).
2. Het groeps-ID. Je kunt dat via een bot opvragen; hoe dat werkt, staat hieronder. Het ID van een supergroep begint meestal met `-100`.
3. De auto-freezepagina geopend, klaar om «Groeps-ID» in te vullen. Zie [Automatisch bevriezen op Solana](solana-auto-freeze-tutorial.md) voor de verdere instellingen.

## Stappen

### 1. Telegram-groeps-ID opvragen

Nodig <mark style="color:purple;">@raw\_data\_bot</mark> uit in de groep en stuur `/start`. De bot stuurt de volledige gegevens van de groep terug, inclusief het groeps-ID. Noteer dat ID; je hebt het zo nodig op de auto-freezepagina.

Voorbeeld (de cijfers zijn placeholders, gebruik je eigen groeps-ID):

```
P.S. Your ID: 123456789
This group ID: -100xxxxxxxxxx
```

`This group ID` is het ID dat je moet invullen. Bij een supergroep begint het groeps-ID meestal met `-100`.

### 2. De auto-freezemeldingsbot uitnodigen

Nodig in dezelfde groep <mark style="color:purple;">@OfflineTxBot</mark> uit. Daarna moet je op de auto-freezepagina «Telegram-meldingen» aanzetten en het groeps-ID invullen, anders komen er geen meldingen.

### 3. Meldingen aanzetten en het groeps-ID invullen

Open de auto-freezepagina: [https://sol.gtokentool.com/zh-CN/market/autoFreeze](https://sol.gtokentool.com/zh-CN/market/autoFreeze)

Zet in «Monitorinstellingen» de «Geavanceerde instellingen» aan (optioneel, standaard ingeklapt). Op deze pagina staat «Telegram-meldingen» standaard uit; die moet je zelf aanzetten. Vul daarna bij «Groeps-ID» het ID in dat je net hebt gekopieerd; de placeholder is «Voer je Telegram-groeps-ID in».

<figure><img src="../../.gitbook/assets/b3-autofreeze-telegram.png" alt="Telegram-meldingen aanzetten en groeps-ID invullen"><figcaption><p>Op de auto-freezepagina staan Telegram-meldingen standaard uit; zet ze aan en vul «Groeps-ID» in</p></figcaption></figure>

Automatisch bevriezen en Telegram-meldingen zijn twee losse schakelaars: je kunt alleen meldingen sturen, alleen automatisch bevriezen, of beide tegelijk aanzetten. Laat de pagina na het invullen open staan. De afbeelding hieronder is een ouder meldingsformaat: alleen om de opbouw van het bericht te vergelijken, niet het resultaat van deze sessie.

<figure><img src="../../.gitbook/assets/Snipaste_2025-09-05_14-16-45.png" alt="Voorbeeld van een Telegram-melding bij automatisch bevriezen"><figcaption><p>Voorbeeld van het Telegram-meldingsformaat (niet het resultaat van deze sessie)</p></figcaption></figure>

## Resultaat en belangrijke opmerkingen

* Een verkeerd groeps-ID, een ontbrekende uitnodiging voor <mark style="color:purple;">@OfflineTxBot</mark> of «Telegram-meldingen» dat niet aanstaat, kan ervoor zorgen dat je geen berichten krijgt.
* Op de auto-freezepagina staan Telegram-meldingen standaard uit, anders dan op de copy-sellpagina (waar ze standaard aan staan). Zet dus eerst de schakelaar aan en vul daarna het groeps-ID in.
* Laat de auto-freezepagina open staan zolang automatisch bevriezen draait, anders kunnen monitoring en meldingen stoppen.
* Deel je echte persoonlijke ID of groeps-ID niet in het openbaar.

## Veelgestelde vragen

### Q: Waarom krijg ik nog steeds geen meldingen?

**A:** Loop dit na: is <mark style="color:purple;">@OfflineTxBot</mark> uitgenodigd in de groep; staan de «Geavanceerde instellingen» open op de auto-freezepagina, is «Telegram-meldingen» aan en is het juiste groeps-ID ingevuld; is de monitoring gestart en staat de pagina nog open.

### Q: Kan ik alleen Telegram-meldingen aanzetten zonder automatisch bevriezen?

**A:** Ja. De pagina zegt zelf dat automatisch bevriezen en Telegram-meldingen twee losse schakelaars zijn: je kunt alleen meldingen sturen, of beide tegelijk aanzetten.

### Q: Waar vul ik het groeps-ID in op de auto-freezepagina?

**A:** Op de pagina uit [Automatisch bevriezen op Solana](solana-auto-freeze-tutorial.md), in «Geavanceerde instellingen», bij «Telegram-meldingen» en «Groeps-ID».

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
