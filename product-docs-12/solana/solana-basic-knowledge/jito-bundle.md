---
description: "Hoe een Jito Bundle meerdere transacties atomair laat uitvoeren en waarvoor je het in GTokenTool gebruikt."
---

# Jito-bundles

## Wat is een Jito Bundle?

Een Jito Bundle bundelt meerdere transacties en probeert ze in volgorde en **atomair** uit te voeren: de transacties in het pakket komen samen on-chain of, als het misgaat, wordt voorkomen dat er «maar de helft» slaagt (wat uiteindelijk de block builder of bevestiger bepaalt).

Een voorbeeld uit de praktijk: bundel je «liquiditeit aanmaken + kopen» in één bundle, dan is de kans kleiner dat je tussen twee losse transacties wordt gesandwicht of ingehaald.

## De relatie met GTokenTool

1. **Tip voor validators en block builders**: het verhoogt de prioriteit waarmee je bundel wordt opgenomen.
2. **Strategieën met meerdere stappen**: in tools voor pool aanmaken na de uitgifte, kopen en doorsturen kun je, als de pagina een Jito-optie biedt, die volgens de aanwijzingen aanzetten.
3. **Geen wondermiddel**: bij verkeerde parameters, te weinig saldo of onjuiste accountrechten mislukt de bundle ook; bij een mislukking worden meestal geen servicekosten voor een geslaagde uitvoering gerekend, maar netwerkkosten blijven mogelijk.

## Veelgestelde vragen

### Q: Gaan alle GTokenTool-acties via Jito?

**A:** Nee. Alleen sommige tools en modi bieden het; kijk of er op de pagina een bundeltip of een Jito-schakelaar staat.

## Verbind met GTokenTool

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
