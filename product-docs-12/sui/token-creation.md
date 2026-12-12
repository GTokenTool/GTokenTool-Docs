---
description: "Token maken op Sui in één klik: verbind je wallet, vul de parameters in en onderteken."
---

# Token maken op Sui

**[Tool openen](https://sui.gtokentool.com/nl/Token/createToken)** <!-- tool-cta -->

Met de Sui-tool van GTokenTool heb je geen code nodig: je verbindt je wallet, vult de naam en het symbool in, uploadt een logo en zet het token met één handtekening op de Sui-blockchain. Naam, symbool en decimalen worden in de on-chain metadata vastgelegd en kunnen na uitgifte niet meer worden gewijzigd; de totale voorraad bepaalt hoeveel er bij de eerste mint wordt aangemaakt.

De servicekosten van het platform bedragen **10 SUI per transactie**; netwerkkosten (gas) komen daar bovenop.

## Videotutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Vereisten

1. Installeer de Sui Wallet (tegenwoordig Slush): [Sui Wallet installeren en gebruiken](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Heb je deze wallet niet, dan werkt de OKX Web3-wallet ook.
3. Zet minimaal **11 SUI** in je wallet: 10 SUI servicekosten en ruimte voor netwerkgas. Zonder voldoende saldo mislukt de uitgifte.
4. Voor uitgeven op je telefoon kun je beter de OKX Web3-wallet gebruiken dan de TP-wallet; TP kan geen logo uploaden.

## Stappen

### 1. Open de pagina Token maken en verbind je wallet

Token maken: [https://sui.gtokentool.com/zh-CN/Token/createToken](https://sui.gtokentool.com/zh-CN/Token/createToken)

Controleer rechtsboven of het netwerk op **Mainnet** staat en klik op «Wallet verbinden». Autoriseer de verbinding in de wallet-extensie die verschijnt. Zodra de verbinding tot stand is, zie je rechtsboven je walletadres.

<figure><img src="../.gitbook/assets/en-sui3-create-token-connect.png" alt="Wallet verbinden rechtsboven"><figcaption><p>Controleer rechtsboven Mainnet en klik op «Wallet verbinden»</p></figcaption></figure>

### 2. Vul de basisgegevens in

In het blok «Basisgegevens» vul je vier velden in:

* **Tokennaam:** maximaal 32 tekens, alleen letters, cijfers en Engelse leestekens.
* **Tokensymbool:** maximaal 8 tekens, waarbij het eerste teken geen cijfer mag zijn.
* **Decimalen:** 9 wordt aanbevolen; bij 9 decimalen is de maximale totale voorraad 10,000,000,000.
* **Totale voorraad:** vul alleen een geheel getal in; alles wordt naar de verbonden wallet gemint.

<figure><img src="../.gitbook/assets/en-sui3-create-token-base-info.png" alt="Basisgegevens invullen"><figcaption><p>Basisgegevens: naam, symbool, decimalen en totale voorraad</p></figcaption></figure>

### 3. Upload het logo en een beschrijving (optioneel)

* **Tokenlogo (verplicht):** PNG / JPG / GIF / WebP worden ondersteund. Je kunt een afbeelding uploaden of direct een afbeeldingslink plakken; gebruik bij voorkeur een vierkante afbeelding (1000×1000).
* **Tokenbeschrijving (optioneel):** schrijf een korte projectintroductie van maximaal 320 tekens; die wordt samen met het logo in de metadata opgeslagen.

### 4. Kies de functie-opties

Met «Functie-opties» bepaal je wat het on-chain contract kan. Na uitgifte kun je niets meer toevoegen, dus kies bewust:

* **Blacklist inschakelen:** na uitgifte kun je via «Tokenbeheer → Blokkeren» gekozen adressen op de blacklist zetten.
* **Eigen achtervoegsel:** het achtervoegsel komt als onderdeel van de modulenaam in het contract en mag alleen uit kleine letters bestaan.

<figure><img src="../.gitbook/assets/en-sui3-create-token-features.png" alt="Functie-opties"><figcaption><p>Functie-opties: blacklist en eigen achtervoegsel</p></figcaption></figure>

### 5. Controleer de uitgifte en onderteken

Controleer «Deploymentkosten: **10 SUI**» (netwerkgas komt daar bovenop), klik op «Uitgeven» en keur de betaling in je wallet goed:

<figure><img src="../.gitbook/assets/en-sui3-create-token-launch.png" alt="Uitgeefknop en kosten"><figcaption><p>Uitgifteblok: deploymentkosten 10 SUI</p></figcaption></figure>

Na een geslaagde deployment bekijk je de transactie en tokeninfo in de [Sui-explorer](https://suiscan.xyz/):

<figure><img src="../.gitbook/assets/en-sui4-suiscan-coin-page.png" alt=""><figcaption><p>Tokenpagina in Suiscan</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-sui4-suiscan-token-info.png" alt="" width="497"><figcaption><p>Tokeninfo in Suiscan</p></figcaption></figure>

## Resultaat en belangrijke opmerkingen

* Zie je een transactiehash op de pagina en vind je die transactie terug in Suiscan, dan is de uitgifte geslaagd.
* De servicekosten zijn **10 SUI per transactie**; netwerkgas komt daar bovenop. Zonder voldoende saldo mislukt de uitgifte meteen.
* Naam, symbool, decimalen en functie-opties komen in het on-chain contract terecht en **kunnen na uitgifte niet worden gewijzigd of aangevuld**. Controleer alles goed voordat je verstuurt.
* De volledige beginvoorraad wordt naar de verbonden wallet gemint. Daarna kun je via «Tokenbeheer» extra tokens minten of de metadata aanpassen.
* Test de eerste uitgifte bij voorkeur met een kleine set parameters en ga pas daarna definitief live.

## Veelgestelde vragen (FAQ)

### Q: Kan ik de naam, het symbool of de totale voorraad na uitgifte nog wijzigen?

**A:** Naam, symbool en decimalen kun je niet meer wijzigen; de beginvoorraad staat bij uitgifte vast. Later kun je via «Tokenbeheer → Tokens minten» extra tokens aanmaken, maar daarvoor heb je het mintrecht nodig.

### Q: Waarom is een logo verplicht?

**A:** Het logo wordt samen met de metadata on-chain vastgelegd. Wallets en block explorers lezen het om het tokenicoon te tonen; laat je het leeg, dan mislukt de uitgifte.

### Q: Wat heb ik aan een blacklist en een eigen achtervoegsel?

**A:** Met een blacklist kan het token adressen blokkeren; na uitgifte doe je dat via «Tokenbeheer → Blokkeren». Een eigen achtervoegsel komt in de modulenaam terecht, zodat je het token makkelijker herkent in de explorer. Beide kun je na uitgifte niet meer toevoegen.

### Q: Wat kost het maken van een token?

**A:** Momenteel **10 SUI per transactie**, plus netwerkgas. Het bedrag dat onder «Deploymentkosten» op de pagina staat, is leidend.

## Verbind met GTokenTool

* **Telegram-community**: [Word lid van de officiële groep](https://t.me/gtokentool)
* **Twitter (X)**: [Volg het laatste nieuws](https://x.com/gtokentool)
* **Officiële documentatie**: [Lees de GitBook-docs](https://docs.gtokentool.com/)
* **Open source**: [Bekijk de GitHub-repository](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Videohandleidingen**: [Abonneer je op het YouTube-kanaal](https://www.youtube.com/@GTokenTool)

> **Risicowaarschuwing en disclaimer**
>
> GTokenTool behoudt zich het recht voor deze kennisgeving op elk moment, naar eigen goeddunken en om welke reden dan ook te wijzigen, te veranderen of in te trekken, zonder voorafgaande kennisgeving.
>
> Bovenstaande informatie dient uitsluitend ter referentie. GTokenTool doet geen aanbevelingen en geeft geen garanties met betrekking tot virtuele assets, producten of promoties op dit platform. De prijzen van virtuele assets zijn zeer volatiel; beleggen en handelen in virtuele assets brengt grote risico's met zich mee. **Investeer voorzichtig.**
