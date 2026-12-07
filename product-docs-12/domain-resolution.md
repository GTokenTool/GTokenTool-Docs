---
description: Koop een domein bij GoDaddy en wijs een CNAME naar GTokenTool.
icon: globe
---

# Tutorial domeinresolutie

## Een domein kopen bij GoDaddy

### 1. Open GoDaddy en maak een account

[Naar GoDaddy](https://www.godaddy.com/nl)

![GoDaddy-startpagina in het Nederlands met domeinzoekopdracht](.gitbook/assets/domain-godaddy-home-nl.png)

GoDaddy-startpagina（Nederland - Nederlands）. Navigatie: Domeinen, Websites, E-mail, Hosting. Zoekveld en knop Domeinen zoeken. Rechtsboven: Inloggen.

### 2. Controleer de voettekst（taal en juridische links）

De huidige openbare voettekst toont taal-/valutakiezer en juridische links. **Er staan geen logo’s van betaalmethoden** op de openbare voettekst（noch in het winkelwagentje zonder account）. Zoek niet naar betaalpictogrammen die er niet meer zijn.

![GoDaddy-voettekst（Nederlands）](.gitbook/assets/domain-godaddy-footer-nl.png)

Voettekst（Nederlands）: Nederland - Nederlands, USD $, juridische en privacylinks. Geen betaallogo’s.

### 3. Zoek het gewenste domein

Typ de naam in het zoekveld. Het voorbeeld hieronder is alleen een dummy-naam voor de tutorial.

![GoDaddy-domeinzoekresultaten（Nederlands）](.gitbook/assets/domain-godaddy-search-nl.png)

Domeinnaamzoekopdracht（Nederlands）. Tabbladen resultaten / geschiedenis / favorieten / premiumdomeinen. Knop toevoegen aan winkelwagen. Prijzen op het scherm volgen de actuele GoDaddy-aanbiedingen.

### 4. Open het winkelwagentje

Na het kiezen van een domein opent u het winkelwagentje. Het openbare winkelwagentje is zonder inloggen zichtbaar. **Stop vóór betaling.**

![GoDaddy-winkelwagen（Engelse UI）](.gitbook/assets/domain-godaddy-cart-en.png)

Het openbare winkelwagen-screenshot is Engels（Your Cart, Ready for Checkout）. Betaalformulier/kaartvelden zijn niet geopend. Ook in de winkelwagen geen logo’s van betaalmethoden.

### 5. Rond de betaling af bij GoDaddy

Wanneer u klaar bent, gaat u verder met checkout bij GoDaddy en betaalt u daar. Deze tutorial beschrijft geen kaartinvoer of een voltooide aankoop.

## Het domein naar GTokenTool wijzen

### 1. Mijn producten en DNS vereisen inloggen

[Mijn producten](https://account.godaddy.com/products?go_redirect=disabled) openen zonder account leidt naar de inlogpagina. **Mijn producten, DNS-editor, CNAME toevoegen en opslaan kunnen niet worden getoond zonder GoDaddy-account.** We verzinnen die schermen niet.

![GoDaddy-inlogmuur（Mijn producten）](.gitbook/assets/domain-godaddy-login-wall.png)

Sign In to Your Account - GoDaddy（Engels）. Bevestigt alleen de inlogmuur — DNS-UI is niet geopend.

Na inloggen met uw account: **My Products** → kies het domein → **DNS** → **Add New Record**.

### 2. CNAME toevoegen（na inloggen）

Op de DNS-pagina（inloggen vereist）:

* **Type:** CNAME
* **Name:** `ido`
* **Value:** `dns.gtokentool.com`
* Record opslaan.

### 3. GTokenTool-console — domeininstellingen

Open in de GTokenTool-console de domeininstellingen, voer `ido.uw-domein` in en bevestig. **Deze console-stap vereist ook een sessie/wallet op de productsite**, dus er is geen openbare screenshot.

### 4. Resolutie gereed

Een zojuist gekocht domein kan ongeveer een uur nodig hebben om te propageren（vaak \~10 minuten）. Open daarna `ido.uw-domein` voor de IDO-site. Als het na een uur nog faalt, neem contact op met support.

### Verbinden met GTokenTool

* **💬 Telegram-community**: [Word lid van de officiële groep](https://t.me/gtokentool)
* **🐦 X (Twitter)**: [Volg updates](https://x.com/gtokentool)
* **📚 Documentatie**: [Docs lezen](https://docs.gtokentool.com/nl)
* **💻 Open source**: [GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **📺 Videotutorials**: [YouTube](https://www.youtube.com/@GTokenTool)

> ⚠️ Risicodisclaimer
>
> GTokenTool kan deze melding op elk moment wijzigen, aanpassen of intrekken, naar eigen goeddunken en om welke reden dan ook, zonder voorafgaande kennisgeving.
>
> Bovenstaande informatie is alleen ter referentie. GTokenTool beveelt of garandeert geen virtuele activa, producten of promoties op dit platform. Prijzen van virtuele activa zijn sterk volatiel en handelen brengt aanzienlijk risico met zich mee. **Investeer voorzichtig.**
