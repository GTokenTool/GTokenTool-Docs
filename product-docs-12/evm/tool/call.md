---
description: "Plak een contractadres en ABI om de methoden van elk contract te lezen en te schrijven, één keer of herhaald."
---

# Contract-aanroeptool: plak een ABI en lees of schrijf elk contract

**[Tool openen](https://www.gtokentool.com/nl/tool/call?chainId=56)** <!-- tool-cta -->

Plak een contractadres en de ABI, en de pagina zet automatisch alle lees- en schrijfmethoden uit die ABI op een rij. Bij leesmethoden vul je de parameters in en lees je direct, zonder handtekening. Bij schrijfmethoden stel je het aantal uitvoeringen en het interval in: 1 betekent één aanroep, N betekent N keer na elkaar.

## Vereisten

1. Open de contract-aanroeptool: [https://www.gtokentool.com/tool/call?chainId=56](https://www.gtokentool.com/tool/call?chainId=56) en zet de balk bovenin op het netwerk waar het contract staat.
2. Regel het contractadres en de **ABI in JSON-formaat**: je kunt hem in het tabblad Contract van de block explorer in zijn geheel kopiëren; pas het formaat niet handmatig aan.
3. Leesmethoden hebben geen wallet nodig; voor schrijfmethoden verbind je een wallet (bevestigen per transactie) of vul je een lokale privésleutel in (geen bevestiging per transactie), met genoeg native munt voor de gas.

## Stappen

### 1. Vul het contractadres en de ABI in en klik op parseren

Vul in de kaart «Contract en ABI» het adres in, plak de ABI en klik op `ABI parseren`. Na een geslaagde parse staat eronder `X leesmethoden · Y schrijfmethoden`; geparseerde contracten komen in de keuzelijst «Opgeslagen contracten» van je browser, zodat je ze de volgende keer direct kunt kiezen.

<figure><img src="../../.gitbook/assets/en-tool-call-abi.png" alt=""><figcaption><p>Plak de ABI en je ziet hoeveel lees- en schrijfmethoden er zijn</p></figcaption></figure>

### 2. Kies de methode die je wilt aanroepen

De kaart «Methode kiezen» splitst de methoden in lezen en schrijven; op de knoppen staat de volledige signatuur, bijvoorbeeld `balanceOf(address)` of `transfer(address,uint256)`.

<figure><img src="../../.gitbook/assets/en-tool-call-methods.png" alt=""><figcaption><p>Lees- en schrijfmethoden staan in twee groepen</p></figcaption></figure>

### 3. Vul parameters in en lees

Kies je een leesmethode, vul dan de parameters in volgens de veldhints (arrays met komma's gescheiden) en klik op `Lezen`. Het resultaat verschijnt in de kaart «Resultaat»: `1 keer in totaal: 1 geslaagd · 0 mislukt`, met daaronder per poging de status en de retourwaarde.

<figure><img src="../../.gitbook/assets/en-tool-call-read.png" alt=""><figcaption><p>Na het lezen van balanceOf krijg je de ruwe uint256-waarde terug</p></figcaption></figure>

De retourwaarde is de ruwe waarde van de keten, niet omgerekend naar decimalen: een ERC-20-saldo deel je zelf door `10^decimals`, dus de waarde in de afbeelding deel je door 10^18 om het aantal tokens te krijgen.

### 4. Schrijfmethoden: aantal en interval instellen

Kies je een schrijfmethode, dan verschijnt de kaart «Aanroepwijze»: bij `Aantal aanroepen` is 1 een enkele aanroep en is 50 het maximum; bij `Interval per ronde (ms)` betekent 0 dat de volgende ronde direct na de vorige begint, met 60000 ms als maximum. Kies één van de twee manieren van ondertekenen: `Verbonden wallet (bevestigen per transactie)` of `Lokale privésleutel (geen bevestiging per transactie)`.

<figure><img src="../../.gitbook/assets/en-tool-call-loop.png" alt=""><figcaption><p>Bij schrijfmethoden stel je aantal, interval en manier van ondertekenen in</p></figcaption></figure>

Voor het wegschrijven kun je eerst `Statische aanroep (geen gas)` gebruiken; je krijgt dan de retourwaarde of de exacte reden van de fout. Klopt alles, klik dan op `Transactie versturen` of `Transactie N keer herhalen`. `Stoppen` tijdens een reeks beïnvloedt alleen de volgende rondes; transacties die al zijn verstuurd, kun je niet terugdraaien.

## Resultaat en belangrijke opmerkingen

* Elke ronde wacht op de bevestiging van de vorige voordat de volgende vertrekt, dus de volgorde klopt met de keten. Mislukt een ronde, dan stopt de reeks standaard meteen; wil je alle rondes afmaken, vink dan «Doorgaan als een ronde mislukt» aan.
* Maximaal 50 aanroepen en een interval van maximaal 60000 ms per ronde; waarden buiten die grenzen worden geweigerd zodra je op de knop klikt.
* De privésleutel ondertekent alleen in het geheugen van deze pagina: hij wordt niet geüpload, niet lokaal opgeslagen en verdwijnt bij verversen. Gebruik voor een reeks alleen een tijdelijke wallet die je speciaal hiervoor aanhoudt.
* Is de methode `payable`, dan wordt `Native munt per ronde` bij elke transactie meegestuurd; het aantal keer het bedrag gaat van je saldo af.
* Leesmethoden lezen altijd één keer, hebben geen instelling voor aantal en interval en kosten geen gas.

## Veelgestelde vragen (FAQ)

### Q: Kan ik een contract aanroepen dat niet open source is of niet geverifieerd?

**A:** Ja. Deze tool werkt alleen met de ABI en vereist geen verificatie; wijkt de ABI af van de echte methoden van het contract, dan mislukt de aanroep.

### Q: Waarom is het leesresultaat één lange reeks cijfers?

**A:** Dat is de ruwe `uint256`-waarde. Waarden als tokensaldo of totale voorraad reken je met de decimalen van de token (meestal 18) om naar een leesbaar aantal.

### Q: Worden 50 rondes tegelijk verstuurd?

**A:** Nee. Elke ronde wacht op de bevestiging van de vorige en volgt de nonce-volgorde; het interval bepaalt hoe lang er tussen twee rondes wordt gewacht.

### Q: Wordt een ingevulde privésleutel geüpload?

**A:** Nee. Hij ondertekent alleen lokaal in je browser, wordt niet geüpload en niet op schijf opgeslagen, en is weg zodra je de pagina ververs of sluit. Gebruik geen wallet met veel geld erin.

## Verbind met GTokenTool

* **Telegram-community**: [Word lid van de officiële groep](https://t.me/gtokentool)
* **Twitter (X)**: [Volg ons voor de laatste updates](https://x.com/gtokentool)
* **Officiële documentatie**: [Bekijk de GitBook-docs](https://docs.gtokentool.com/)
* **Open source**: [Ga naar de GitHub-repository](https://github.com/GTokenTool/GTokenTool-Docs)
* **Videotutorials**: [Abonneer je op het YouTube-kanaal](https://www.youtube.com/@GTokenTool)

> **Risicowaarschuwing en disclaimer**
>
> GTokenTool behoudt zich het recht voor deze aankondiging op elk moment en om welke reden dan ook te wijzigen, aan te passen of in te trekken, zonder voorafgaande kennisgeving.
>
> Bovenstaande informatie is uitsluitend bedoeld als referentie. GTokenTool doet geen aanbeveling en geeft geen garantie met betrekking tot virtuele assets, producten of promoties op dit platform. De prijzen van virtuele assets schommelen sterk; beleggen en handelen in virtuele assets brengt grote risico's met zich mee. **Beleg voorzichtig.**
