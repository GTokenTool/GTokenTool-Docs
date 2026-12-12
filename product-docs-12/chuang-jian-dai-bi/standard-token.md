---
description: "Standaardtoken maken: netwerk kiezen, wallet verbinden, naam en totale voorraad invullen en deployen. Het contract heeft geen transactiekosten."
---

# Standaardtoken

**[Tool openen](https://www.gtokentool.com/nl/tokenfactory?chainId=56)** <!-- tool-cta -->

Het standaardtoken is het meest gebruikte type: een schoon contract zonder transactiekosten of extra mechanismen, dat na de deployment direct werkt in wallets, DEX'en en block explorers. Het werkt op de 14 EVM-netwerken; formulieren en stappen zijn overal gelijk, alleen de tokenstandaard en de platformkosten verschillen.

## Videotutorial

{% embed url="https://youtu.be/vVjm0lt3CGU" %}

Wil je transactiekosten of dividend, kijk dan eerst bij [tokentypes vergelijken](dai-bi-lei-xing.md); de lijst met netwerken en kosten staat in [token maken in één klik op meerdere ketens](../evm/start/duo-lian-zhi-chi.md).

## Vereisten

1. Een EVM-wallet: MetaMask of een andere browserwallet die je doelnetwerk ondersteunt. Installatie: [MetaMask-wallet installeren](../fu-zhu-xin-xi/metamask-installation.md).
2. De native munt van het doelnetwerk, om de platformkosten en de gas op de keten te betalen. Op BSC is dat BNB, op Ethereum / Base / Arbitrum ETH, op de andere netwerken hun eigen munt.
3. Tokeninformatie: naam, symbool, decimalen (0–18, standaard 18) en totale voorraad. Decimalen en voorraad kun je na het on-chain zetten niet meer wijzigen.
4. Eigenaaradres: standaard de wallet die je hebt verbonden, maar je mag ook een ander adres invullen; dat adres wordt de eigenaar van het token.
5. Contractadres: de pagina toont al een standaard contractadres vóór de deployment. Wil je een adres dat je makkelijker onthoudt, dan kies je vóór de deployment een vanity-adres.

## Stappen

### 1. Kies een netwerk en verbind je wallet

Open de [aanmaakpagina](https://www.gtokentool.com/tokenfactory?chainId=56) en kies in het netwerkmenu bovenaan het netwerk waarop je wilt deployen; je kunt ook `?chainId=` in de adresbalk zetten om direct op dat netwerk te openen.

Klik rechtsboven op «Wallet verbinden», kies in de pop-up **Injected** (een wallet als browserextensie, zoals MetaMask) en controleer of het netwerk in je wallet overeenkomt met de pagina.

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Kies een netwerk in het menu bovenaan</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Kies Injected bij het verbinden van je wallet</p></figcaption></figure>

### 2. Kies standaardtoken en vul de gegevens in

Klik in «Tokentype kiezen» op **Standaardtoken** en vul de basisgegevens in:

* **Tokennaam**: de volledige naam, zoals die in wallets en op koerssites verschijnt, bijvoorbeeld `GToken Voorbeeld`.
* **Tokensymbool**: de afkorting, bijvoorbeeld `GTD`, meestal 3–5 hoofdletters.
* **Decimalen**: het aantal cijfers achter de komma, standaard 18; met 18 heb je de beste compatibiliteit.
* **Totale voorraad**: het aantal dat bij de deployment in één keer aan het eigenaaradres wordt gemint.
* **Eigenaaradres**: standaard de verbonden wallet, maar je mag ook een ander adres invullen.

<figure><img src="../.gitbook/assets/en-bsc-form-2026-12.png" alt=""><figcaption><p>Vul de tokeninformatie in</p></figcaption></figure>

### 3. Controleer de kosten en deploy

Scroll naar het onderdeel «Deployen»:

* Het **contractadres** is al gegenereerd en kun je zo gebruiken; wil je een adres dat je makkelijker onthoudt, klik dan op «Liever een vanity-adres?».
* Controleer of «Servicekosten voor deze deployment» past bij het gekozen netwerk. De netwerkkosten van je wallet komen daar bovenop; wat je bij het ondertekenen ziet, is bepalend.

Klik op «Token maken», controleer in je wallet het netwerk, de platformkosten en de gas, en wacht na het bevestigen tot de transactie on-chain staat. Heb je nog geen wallet verbonden, dan vraagt de knop je eerst te verbinden.

<figure><img src="../.gitbook/assets/en-bsc-fee-2026-12.png" alt=""><figcaption><p>Controleer de platformkosten en klik op «Token maken»</p></figcaption></figure>

### 4. Na de deployment

Zodra de transactie is bevestigd, toont de pagina het contractadres van je nieuwe token en de ingang «Tokenbeheer». Naamswijzigingen, extra minten en ander beheer regel je daar.

Kopieer het contractadres en zoek het op in de block explorer van dat netwerk: daar zie je het token en de deployment-transactie. Een nieuw token verschijnt niet automatisch in de assetlijst van je wallet; voeg het daar handmatig toe via «Token toevoegen / Token importeren» en plak het contractadres.

## Resultaat en aandachtspunten

* De pagina geeft een contractadres en je vindt het terug in de block explorer van dat netwerk: dan is de deployment gelukt.
* De platformkosten hangen af van netwerk en tokentype; de gas op de keten betaal je apart. Het exacte bedrag zie je in het bevestigingsscherm van je wallet.
* Naam, symbool, decimalen, voorraad en contractadres kun je na het on-chain zetten niet meer wijzigen; controleer ze voordat je ze invult.
* Een mislukte deployment kost je geen platformkosten: bij ongeldige parameters krijg je een melding voordat je ondertekent en wordt er geen transactie verstuurd.
* Een token maken is pas de eerste stap; wil je kunnen handelen, dan moet je zelf een pool aanmaken en liquiditeit toevoegen.

## Veelgestelde vragen

### Q: Wat kost een standaardtoken op BSC?

**A:** 0.05 BNB aan platformkosten, plus gas op de keten; het totaal zie je in het bevestigingsscherm van je wallet. De kosten op andere netwerken staan in [token maken in één klik op meerdere ketens](../evm/start/duo-lian-zhi-chi.md).

### Q: Wat vul ik in bij decimalen en totale voorraad?

**A:** Bij bijna elk token is 18 de juiste keuze; dat werkt met wallets, DEX'en en exchanges. De voorraad vul je volgens je plan in; beide liggen na de deployment vast.

### Q: Kost een mislukte deployment platformkosten?

**A:** Nee. Bij ongeldige parameters krijg je een melding voordat je ondertekent en wordt er geen transactie verstuurd.

### Q: Kan ik direct handelen na het maken?

**A:** Nee. Met een standaardtoken is alleen de deployment klaar; om te kunnen handelen moet je eerst een liquiditeitspool op een DEX aanmaken.

### Q: Hoe krijg ik een logo of een open-source contract?

**A:** Voor een logo zie je [hoe je een logo aan je token koppelt](../dai-bi-zen-me-shang-tou-xiang-logo.md); voor verificatie zie je [broncode openbaar maken](open-source.md).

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

