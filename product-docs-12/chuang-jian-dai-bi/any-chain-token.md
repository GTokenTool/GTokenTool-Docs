---
description: "Token maken op elke EVM-keten: de bytecode gaat rechtstreeks via je wallet, ook op nieuwe en minder bekende ketens die de hoofdsite niet ondersteunt."
---

# Token maken op elke keten

De aanmaakpagina op de hoofdsite ondersteunt alleen de gangbare netwerken. Staat je doelketen daar niet bij, gebruik dan [token.gtokentool.com](https://token.gtokentool.com/): er komt geen platformcontract aan te pas, de bytecode gaat rechtstreeks naar je wallet, en elke EVM-keten waar je wallet naartoe kan wisselen werkt.

## Verschil met de aanmaakpagina op de hoofdsite

| | Token maken op elke keten | Aanmaakpagina hoofdsite |
| --- | --- | --- |
| Ondersteunde netwerken | Elke EVM-keten waar je wallet naartoe kan wisselen | De gangbare ketens die de hoofdsite ondersteunt |
| Tokenmodi | Standaardtoken, token met alleen transactiekosten | 7 tokentypes |
| Deployment | Bytecode gaat rechtstreeks via je wallet | Deployment via de platformpagina |
| Geschikt voor | Nieuwe ketens, minder bekende ketens, testnetten | Reguliere projecten op gangbare ketens |

## Vereisten

1. Een EVM-wallet waarin je de RPC en chainId van het doelnetwerk hebt toegevoegd.
2. De native munt van het doelnetwerk, om de deploymentkosten en de gas op de keten te betalen. De FEE bovenaan de pagina toont de kosten van deze deployment; die zie je zodra je wallet verbonden is.
3. Tokeninformatie: naam, symbool, decimalen (standaard 18), totale voorraad en beheerdersadres.

## Stappen

### 1. Open de pagina en verbind je wallet

Open [token.gtokentool.com](https://token.gtokentool.com/), klik rechtsboven op «Wallet verbinden» en schakel in je wallet naar het netwerk waarop je wilt deployen. «Huidig netwerk» bovenaan de pagina toont het netwerk van je wallet.
<figure><img src="../.gitbook/assets/en-any-connect-2026-12.png" alt=""><figcaption><p>Na het verbinden staat je adres bovenaan; FEE en het huidige netwerk staan boven het aanmaakgedeelte</p></figcaption></figure>


### 2. Kies de tokenmodus

- **Standaardtoken**: alleen naam, symbool, decimalen, voorraad en eigenaar; een schoon contract.
- **Token met alleen transactiekosten**: het standaardtoken plus marketingkosten, burnkosten en een marketingwallet.
<figure><img src="../.gitbook/assets/en-any-mode-2026-12.png" alt=""><figcaption><p>Kies je «token met alleen transactiekosten», dan verschijnen marketingkosten, burnkosten en het marketingwallet</p></figcaption></figure>


### 3. Vul de tokeninformatie in

Vul achtereenvolgens de tokennaam, het symbool, de decimalen, de totale voorraad en het beheerdersadres in. Kies je een token met alleen transactiekosten, vul dan ook de marketingkosten, de burnkosten en het marketingwallet in dat de kosten ontvangt.

«Open-sourceparameters» staat standaard dichtgeklapt; klap het alleen open als je die meteen wilt instellen.
<figure><img src="../.gitbook/assets/en-any-form-2026-12.png" alt=""><figcaption><p>Vul de tokennaam, het symbool, de decimalen, de voorraad en het beheerdersadres in</p></figcaption></figure>


### 4. Controleer de kosten en deploy

De pagina toont de kosten van deze deployment in het FEE-gedeelte; de gas op de keten komt erbij. Klik na het controleren op «Token maken», check in de pop-up van je wallet het netwerk en het bedrag en bevestig de transactie.
<figure><img src="../.gitbook/assets/en-any-tools-2026-12.png" alt=""><figcaption><p>Na de deployment kun je in «Tokentools» het eigendom van het contract opgeven</p></figcaption></figure>


## Na de deployment

1. Kopieer het contractadres en controleer in de block explorer van het doelnetwerk de tokennaam en de totale voorraad.
2. Importeer het token handmatig in je wallet via «Token importeren» en plak het contractadres; pas dan zie je je saldo.
3. Wil je dat koerssites een logo tonen, dien je gegevens dan in via [hoe je een logo aan je token koppelt](../dai-bi-zen-me-shang-tou-xiang-logo.md).
4. Met «Tokentools» onderaan de pagina kun je met het tokenadres het eigendom van dat contract opgeven.
5. Wil je kunnen handelen, maak dan eerst liquiditeit aan; zie [liquiditeit en pools](../evm/liquidity/README.md).

## Resultaat en aandachtspunten

* Geeft de pagina een transactie terug en vind je het contractadres in de block explorer van het doelnetwerk, dan is de deployment gelukt.
* FEE zijn de platformkosten voor de deployment; de gas op de keten int het netwerk apart. De FEE per keten zie je op de pagina.
* Naam, symbool, decimalen en voorraad kun je niet meer wijzigen zodra ze in het contract staan.
* Eigendom opgeven kan niet worden teruggedraaid; doe het pas als je zeker weet dat je niets meer wilt aanpassen.
* Een token maken is pas de eerste stap; voor je kunt handelen moet je zelf een pool aanmaken en liquiditeit toevoegen.

## Veelgestelde vragen

### Q: Welke ketens kan ik gebruiken?

Elk EVM-netwerk dat je wallet kan toevoegen en waar je naartoe kan wisselen, ook nieuwe en minder bekende ketens die de hoofdsite niet ondersteunt. Niet-EVM-ketens (Solana, TON, Sui, Tron) staan niet op deze pagina; gebruik daarvoor hun eigen site.

### Q: Wat is het verschil met de aanmaakpagina op de hoofdsite?

De hoofdsite is ingedeeld naar ondersteunde netwerken en 7 tokentypes, en de deployment gebeurt via de platformpagina. De pagina voor elke keten kent alleen het standaardtoken en het token met alleen transactiekosten; de bytecode gaat rechtstreeks via je wallet, wat beter past bij nieuwe ketens.

### Q: Wat kost het?

Het FEE-gedeelte op de pagina toont de kosten van deze deployment; bepalend is wat je ziet zodra je wallet verbonden is. De gas op de keten int het netwerk apart.

### Q: Kan ik na de deployment de naam of de voorraad nog wijzigen?

Nee. Naam, symbool, decimalen en voorraad liggen vast zodra ze in het contract staan; controleer ze voor je verstuurt.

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
