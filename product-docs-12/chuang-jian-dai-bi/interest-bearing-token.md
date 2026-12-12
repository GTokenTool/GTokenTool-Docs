---
description: "Token met samengestelde rente: je saldo groeit met een dagelijks rentepercentage op rente. Deployment op BSC kost 0.05 BNB."
---

# Token met samengestelde rente

**[Tool openen](https://www.gtokentool.com/nl/tokenfactory?chainId=56)** <!-- tool-cta -->

Binnen een ingestelde periode laat dit type je saldo continu groeien met een dagelijks rentepercentage op rente: je saldo wordt vanzelf meer, stopt na het einde van de periode op de eindwaarde en valt niet terug naar de inleg.

## Videotutorial

{% embed url="https://youtu.be/i4z7KIMp0WI" %}

Geschikt voor projecten met een duidelijke prikkel om lang vast te houden. De renteparameters stel je bij de deployment in, of je laat ze uit en vult ze later in de tokenconsole aan; zodra de rente loopt, liggen de parameters vast.

## Vereisten

1. Een EVM-wallet: MetaMask of een andere browserwallet die je doelnetwerk ondersteunt. Installatie: [MetaMask-wallet installeren](../fu-zhu-xin-xi/metamask-installation.md).
2. Kosten: op BSC zijn de platformkosten voor dit type **0.05 BNB**; op andere netwerken geldt wat de aanmaakpagina toont. Gas op de keten komt erbij.
3. Tokeninformatie: naam, symbool, decimalen (standaard 18) en totale voorraad. Decimalen en voorraad kun je na het on-chain zetten niet meer wijzigen.
4. Marketingwallet: het adres dat de marketingkosten ontvangt; met «Huidige wallet gebruiken» vul je het in één klik in.
5. Renteparameters: dagelijks rentepercentage, begindatum en looptijd in dagen; zet je de rente niet aan, dan levert het token na de deployment geen rente op.

## Stappen

### 1. Kies een netwerk en verbind je wallet

Open de aanmaakpagina [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56), kies in het netwerkmenu bovenaan een netwerk en klik rechtsboven op «Wallet verbinden». Kies **Injected** (een wallet als browserextensie, zoals MetaMask).

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Kies een netwerk in het menu bovenaan</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Kies Injected bij het verbinden van je wallet</p></figcaption></figure>

### 2. Kies samengestelde rente en vul de basisgegevens in

Klik in «Tokentype kiezen» op **Token met samengestelde rente** en vul de tokennaam, het symbool, de decimalen, de totale voorraad en het adres van het marketingwallet in.

<figure><img src="../.gitbook/assets/en-interest-form1-2026-12.png" alt=""><figcaption><p>Kies samengestelde rente en vul de basisgegevens in</p></figcaption></figure>

### 3. Stel de rente en de kosten in

Zet in «Functieopties» de «Rente-instellingen» aan: vul het dagelijkse rentepercentage, de begindatum en het aantal dagen in; na het einde stopt de groei en blijft de eindwaarde staan.

Stel daarna naar behoefte de aan- en verkoopkosten en de marketing-terugvloei in. Rentetokens hebben complexere transactielogica en gebruiken meer gas dan een standaardtoken.

<figure><img src="../.gitbook/assets/en-interest-form2-2026-12.png" alt=""><figcaption><p>Stel de renteparameters en de kosten in</p></figcaption></figure>

### 4. Controleer de kosten en deploy

Controleer dat «Servicekosten voor deze deployment» **0.05 BNB** zijn; de netwerkkosten van je wallet komen erbij. Klik op «Token maken», controleer in je wallet netwerk, platformkosten en gas, en wacht na het bevestigen tot de transactie on-chain staat.

<figure><img src="../.gitbook/assets/en-interest-fee-2026-12.png" alt=""><figcaption><p>Controleer de platformkosten en klik op «Token maken»</p></figcaption></figure>

### 5. Na de deployment

De pagina toont het contractadres en de ingang «Tokenbeheer». Wil je kunnen handelen, voeg dan eerst liquiditeit toe via de pooltool.

## Resultaat en aandachtspunten

* Vóór de start van de rente kun je parameters aanpassen; zodra de rente loopt, liggen ze vast.
* Rente uitzetten stopt alleen de opbouw; je kunt hem later weer aanzetten.
* Na het einde stopt de groei en blijft de eindwaarde staan; het saldo valt niet terug naar de inleg.
* Zet je de rente bij de deployment niet aan, dan kun je die later in de tokenconsole alsnog instellen.
* Rentecontracten gebruiken meer gas en zijn daarom niet geschikt voor veel handelen op ketens met dure gas.

## Veelgestelde vragen

### Q: Kan ik het rentepercentage nog aanpassen als de rente loopt?

**A:** Nee. Vóór de start kun je het aanpassen; daarna liggen de parameters vast.

### Q: Wat gebeurt er als ik de rente uitzet?

**A:** De opbouw stopt, je saldo blijft op de huidige waarde staan en je kunt de rente later weer aanzetten.

### Q: Wat gebeurt er na het einde van de looptijd?

**A:** De groei stopt, je saldo blijft op de eindwaarde staan en valt niet terug naar de inleg.

### Q: Kan ik direct handelen na het maken?

**A:** Nee. Voeg eerst liquiditeit toe met de pooltool; daarna kun je het token verhandelen.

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

