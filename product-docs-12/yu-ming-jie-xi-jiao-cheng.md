---
description: "Koop een domein bij GoDaddy en koppel het aan een IDO-site."
---

# Handleiding domein koppelen

Dit bestaat uit twee delen: eerst koop je een domein bij GoDaddy, dan koppel je het domein aan de IDO-site van GTokenTool en tot slot bind je het domein in de IDO-console.

## Vereisten

1. Een GoDaddy-account en een werkende betaalmethode.
2. Een IDO-project dat je al hebt aangemaakt (in de console kun je «Domeininstellingen» openen).
3. Een gekozen domeinnaam, bijvoorbeeld `jouwmerk.com`.

## 1. Een domein kopen bij GoDaddy

### 1. Open de website van GoDaddy en maak een account aan

[Ga naar de website van GoDaddy](https://www.godaddy.com/)

### 2. Scroll naar de onderkant en kies een betaalmethode

<figure><img src=".gitbook/assets/image (384).png" alt=""><figcaption><p>Kies een betaalmethode</p></figcaption></figure>

### 3. Kies het domein dat je wilt en zet het in je winkelwagen

<figure><img src=".gitbook/assets/image (383).png" alt=""><figcaption><p>Kies een domein</p></figcaption></figure>

### 4. Klik op doorgaan om naar de winkelwagen te gaan

<figure><img src=".gitbook/assets/image (385).png" alt=""><figcaption><p>Naar de winkelwagen</p></figcaption></figure>

### 5. Klik op «Ik ben klaar om te betalen»

<figure><img src=".gitbook/assets/image (388).png" alt=""><figcaption><p>Klaar om te betalen</p></figcaption></figure>

### 6. Rond de betaling af

Rond de betaling af volgens de aanwijzingen op de pagina; het domein verschijnt daarna bij «Mijn producten».

## 2. Het domein aan de IDO-site koppelen

### 1. Open de pagina «Mijn producten»

[Ga naar de pagina Mijn producten](https://account.godaddy.com/products?go_redirect=disabled)

<figure><img src=".gitbook/assets/image (389).png" alt=""><figcaption><p>Mijn producten</p></figcaption></figure>

### 2. Kies het domein dat je net hebt gekocht en klik op DNS

<figure><img src=".gitbook/assets/image (390).png" alt=""><figcaption><p>Naar de DNS-instellingen</p></figcaption></figure>

### 3. Klik op «Nieuwe record toevoegen»

<figure><img src=".gitbook/assets/image (391).png" alt=""><figcaption><p>Nieuwe record toevoegen</p></figcaption></figure>

### 4. Vul de record in zoals op de afbeelding en klik op opslaan

* Type: `CNAME`
* Naam: `ido`
* Waarde: `dns.gtokentool.com`

<figure><img src=".gitbook/assets/image (393).png" alt=""><figcaption><p>De CNAME-record invullen</p></figcaption></figure>

### 5. Bind het domein in de IDO-console

Open in de IDO-console «Domeininstellingen», vul `ido.jouwdomein` in (bijvoorbeeld `ido.example.com`) en klik op bevestigen.

<figure><img src=".gitbook/assets/image (394).png" alt=""><figcaption><p>Domein binden in de console</p></figcaption></figure>

### 6. Wacht tot de DNS is doorgevoerd

Bij een nieuw gekocht domein kan dat ongeveer een uur duren, meestal zo'n 10 minuten. Daarna open je de IDO-site via `ido.jouwdomein`.

## Resultaat en belangrijke opmerkingen

* Gebruik `CNAME` als recordtype en geen A-record; de waarde is altijd `dns.gtokentool.com`.
* Vul bij de recordnaam alleen `ido` in, zonder domeinachtervoer; in de console bind je het volledige adres `ido.jouwdomein`.
* DNS voor een nieuw domein heeft tijd nodig: 10 minuten tot een uur is normaal; lukt het in die periode niet, pas de record dan niet steeds aan.
* Werkt het na meer dan een uur nog niet, controleer dan of de CNAME goed is opgeslagen en meld het daarna in de officiële Telegram-community.

## Veelgestelde vragen (FAQ)

### Q: Hoe lang duurt het voordat de DNS werkt?

**A:** Meestal ongeveer 10 minuten, bij een nieuw domein kan het tot een uur duren.

### Q: Wat vul ik als waarde van de CNAME in?

**A:** Altijd `dns.gtokentool.com`; bij de recordnaam vul je `ido` in.

### Q: Waarom werkt het na het binden nog niet?

**A:** Wacht eerst tot de DNS is doorgevoerd en controleer dan of je in de console `ido.jouwdomein` hebt gebonden en of de CNAME niet door een andere record wordt overschreven.

## Verbind met GTokenTool

* **Telegram-community**: [Word lid van de officiële groep](https://t.me/gtokentool)
* **Twitter (X)**: [Volg ons voor de laatste updates](https://x.com/gtokentool)
* **Officiële documentatie**: [Bekijk de GitBook-docs](https://docs.gtokentool.com/)
* **Open source**: [Ga naar de GitHub-repository](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Videotutorials**: [Abonneer je op het YouTube-kanaal](https://www.youtube.com/@GTokenTool)

> **Risicowaarschuwing en disclaimer**
>
> GTokenTool behoudt zich het recht voor deze aankondiging op elk moment en om welke reden dan ook te wijzigen, aan te passen of in te trekken, zonder voorafgaande kennisgeving.
>
> Bovenstaande informatie is uitsluitend bedoeld als referentie. GTokenTool doet geen aanbeveling en geeft geen garantie met betrekking tot virtuele assets, producten of promoties op dit platform. De prijzen van virtuele assets schommelen sterk; beleggen en handelen in virtuele assets brengt grote risico's met zich mee. **Beleg voorzichtig.**
