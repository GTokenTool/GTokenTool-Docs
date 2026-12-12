---
description: "Verzamel BNB of BEP20-tokens uit meerdere wallets in één keer op je hoofdadres en beheer al je assets op één plek."
---

# Bulkinzameling

De **bulkinzameling-tool** van **GTokenTool** is een krachtig hulpmiddel om geldstromen te bundelen: assets uit meerdere wallets komen in één keer samen. De tool biedt **inzameling van specifieke assets, import van privésleutels van meerdere adressen en volledig geautomatiseerde uitvoering**, zodat verspreide assets direct bij elkaar staan. Dat maakt het beheer eenvoudiger, het bundelen veel sneller en de drempel om ermee te werken heel laag. Vooral bruikbaar voor **Web3-beleggers met veel sub-accounts, professionele airdrop-boeren en assetmanagement-teams**: het is het standaardgereedschap om je wallet-matrix op te schonen en geld efficiënt terug te halen.

## Videotutorial

{% embed url="https://youtu.be/56z-yi6AK6I" %}

## Vereisten

* De privésleutels van de bronwallets, één per regel.
* Het ontvangstadres en de asset die je wilt inzamelen.
* Laat op elke bronwallet wat native munt staan om de gas van te betalen.

## Stappen

### 1. Stel de inzameling in

Open [Bulkinzameling](https://gtokentool.com/collection?chainId=56). Laat het tokenadres leeg om de native munt te verzamelen. Vul bij «Inzamelen naar» het doeladres; laat je «Bedrag per wallet» leeg, dan wordt alles overgemaakt zodra er genoeg voor de gas is overgebleven.

<figure><img src="../.gitbook/assets/en-ft-sweep-settings.png" alt=""><figcaption><p>Tokenadres, inzameldoel en het bedrag per wallet</p></figcaption></figure>

### 2. Importeer de bronwallets

Eén privésleutel per regel, of gescheiden door komma's of spaties. De privésleutels bestaan alleen in het geheugen van de pagina om lokaal te ondertekenen; ze worden niet geüpload en niet op schijf opgeslagen. Na het importeren zie je de herkende wallets met hun saldo.

<figure><img src="../.gitbook/assets/en-ft-sweep-wallets.png" alt=""><figcaption><p>Na het importeren zie je de herkende wallets en saldo's</p></figcaption></figure>

### 3. Start de inzameling en bevestig in je wallet

Controleer het doeladres en het aantal wallets en klik op «Inzameling starten». Elke wallet betaalt zijn eigen gas; wallets met te weinig saldo worden overgeslagen met vermelding van de reden.

<figure><img src="../.gitbook/assets/en-ft-sweep-submit.png" alt=""><figcaption><p>Na controle start je de inzameling</p></figcaption></figure>

## Resultaat en belangrijke opmerkingen

* De tool brengt de assets van meerdere bronwallets samen op één ontvangstadres.
* Privésleutels worden alleen lokaal gebruikt om te ondertekenen; gebruik sub-accounts die je speciaal voor het inzamelen aanhoudt, niet je wallet met langetermijnbezit.
* Test eerst met een klein bedrag en controleer of de assets en adressen kloppen.

## Veelgestelde vragen (FAQ)

### Q: Welke assets ondersteunt bulkinzameling?

**A:** Je kunt BNB op de BSC-keten inzamelen en elk token dat de BEP20-standaard volgt. Per keer kies je één asset om te verzamelen.

### Q: Kan ik assets terugvinden als ik een verkeerd adres heb ingevuld?

**A:** Transacties op de keten zijn onomkeerbaar. Zodra een adres is verstuurd, kun je het niet terugdraaien of aanpassen; controleer het ontvangstadres dus altijd eerst goed.

### Q: Wat zijn de kosten?

**A:** Op de EVM-site (BNB Chain, Ethereum, Base enzovoort) rekent bulkinzameling op dit moment geen servicekosten; je betaalt alleen de gas per wallet. Laat op elke wallet daarom wat native munt staan, anders mislukt de transactie. Op de Solana-, TON-, Sui- en Tron-site gelden de eigen tarieven; zie [Servicekosten](../fu-wu-fei-yong.md).

### Verbind met GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram-community**: [Word lid van de officiële groep](https://t.me/gtokentool)
* **Twitter (X)**: [Volg ons voor de laatste updates](https://x.com/gtokentool)
* **Officiële documentatie**: [Bekijk de GitBook-docs](https://docs.gtokentool.com/)
* **Open source**: [Ga naar de GitHub-repository](https://github.com/GTokenTool/GTokenTool-Docs)
* **Videotutorials**: [Abonneer je op het YouTube-kanaal](https://www.youtube.com/@GTokenTool)

> Risicowaarschuwing en disclaimer
>
> GTokenTool behoudt zich het recht voor deze aankondiging op elk moment en om welke reden dan ook te wijzigen, aan te passen of in te trekken, zonder voorafgaande kennisgeving.
>
> Bovenstaande informatie is uitsluitend bedoeld als referentie. GTokenTool doet geen aanbeveling en geeft geen garantie met betrekking tot virtuele assets, producten of promoties op dit platform. De prijzen van virtuele assets schommelen sterk; beleggen en handelen in virtuele assets brengt grote risico's met zich mee. **Beleg voorzichtig.**

