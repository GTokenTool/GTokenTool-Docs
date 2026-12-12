---
description: "Start een launch tegen een vaste prijs per eenheid, waarbij overmaken meteen mint, of alleen voor wallets met een Binance AI-identiteit."
---

# Launch aanmaken (Runes / inscripties)

**[Tool openen](https://www.gtokentool.com/nl/createInscription?chainId=56)** <!-- tool-cta -->

Een launch (vaak ook wel Runes of inscriptie genoemd) is een uitgiftemodel waarbij overmaken meteen mint: de gebruiker stuurt een bedrag in de native munt naar het contractadres en het contract stuurt direct «prijs per eenheid × aantal eenheden» tokens naar het adres van de gebruiker. Geen goedkeuring, geen tweede transactie.

De launch-tool van GTokenTool maakt daar één formulier van: contractadres van de token, prijs per eenheid, tokens per eenheid en ontvangstadres invullen en deployen. Je kunt kiezen tussen een **gewone launch** en een **Binance AI-exclusieve launch**, met optioneel een totale mintlimiet en een maximum per adres.



Er zijn twee manieren om deel te nemen: aan een **gewone launch** kan elke wallet meedoen; een **Binance AI-exclusieve launch** accepteert alleen wallets met een Binance Agent ID, en de pagina geeft alleen de instructie die je aan Binance AI kunt geven. Die variant werkt nu alleen op het BNB Chain-mainnet en -testnet.



## Vereisten

1. Een EVM-wallet ([handleiding voor het installeren van MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)) met wat native munt voor de deploymentkosten en de gas.
2. Een ERC-20-token om uit te geven, waarvan de wallet van de maker genoeg in bezit heeft:
   * Bij een launch krijgen gebruikers tokens op basis van het aantal eenheden dat ze minten, dus de maker moet de token eerst goedkeuren aan het contract dat wordt gedeployed.
   * Houd «totaal aantal eenheden × tokens per eenheid» aan; zonder totaallimiet houd je minstens genoeg aan om de werkelijke verkoop te dekken.
3. De tokenhandel moet uit staan. Anders kunnen gebruikers de tokens uit de launch eerst in een pool zetten om te arbitreren en daarna pas meedoen.
4. Het eigendom van de token mag niet verloren gaan, anders kan het contract de tokens mogelijk niet correct uitbetalen.

## Stappen

### 1. Verbind je wallet en kies het netwerk

Open [https://www.gtokentool.com/createInscription?chainId=56](https://www.gtokentool.com/createInscription?chainId=56) en verbind rechtsboven je wallet. Het netwerk bovenin de pagina is de keten waarop je deployt; na een netwerkwissel veranderen servicekosten en beschikbare functies mee.

<figure><img src="../.gitbook/assets/en-mx-runes-form.png" alt=""><figcaption><p>Vul de launchparameters in</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-mx-runes-ai.png" alt=""><figcaption><p>Kies Binance AI-exclusief</p></figcaption></figure>

### 2. Vul de launchparameters in

<figure><img src="../.gitbook/assets/en-mx-runes-form.png" alt=""><figcaption><p>Vul tokenadres, prijs per eenheid, tokens per eenheid en ontvangstadres in</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-mx-runes-ai.png" alt=""><figcaption><p>Gewone launch of Binance AI-exclusief</p></figcaption></figure>

Op BNB Chain vul je bijvoorbeeld in:

* **Tokenadres (in BNB)**: het contractadres van de ERC-20-token die je uitgeeft. Na het invullen leest de pagina automatisch naam, symbool en decimalen.
* **Prijs per eenheid**: hoeveel BNB een gebruiker betaalt om één eenheid te minten.
* **Tokens per eenheid**: hoeveel tokens één eenheid oplevert, omgerekend met de decimalen van de token. Bij 18 decimalen betekent `10000` bijvoorbeeld 10.000 tokens per eenheid.
* **Ontvangstadres**: de BNB die gebruikers bij het minten betalen, komt direct op dit adres binnen.

### 3. Geavanceerde instellingen (optioneel)

Met «Geavanceerd: totale mintlimiet en maximum per adres» kun je beperken:

* **Totaal aantal eenheden**: hoeveel eenheden er in totaal gemint kunnen worden.
* **Maximum per adres (eenheden)**: hoeveel eenheden één adres maximaal kan minten, om te voorkomen dat één adres alles opkoopt.

<figure><img src="../.gitbook/assets/en-mx-runes-advanced.png" alt=""><figcaption><p>Stel het totaal en het maximum per adres in</p></figcaption></figure>

### 4. Controleer de kosten en maak de launch

Onderaan de pagina staat:

* **Deploymentkosten**: in de valuta van de huidige keten, zoals de pagina toont.
* **Platformkosten**: 2% over de omzet van de launch.
* **Benodigde tokens voor de launch**: berekend op basis van het huidige totaal en het aantal tokens per eenheid.

Klopt alles, klik dan op `Launch aanmaken` en betaal de deploymentkosten en de gas in je wallet. Na een geslaagde deployment is minten direct open.

<figure><img src="../.gitbook/assets/en-mx2-runes-submit.png" alt=""><figcaption><p>Controleer de deploymentkosten, dien in en bevestig in je wallet</p></figcaption></figure>

## Resultaat en belangrijke opmerkingen

* Elke launch heeft een eigen detailpagina; die link kun je direct naar gebruikers sturen.
* In [Mijn launches](https://www.gtokentool.com/createInscription/list?chainId=56) zie je de verkoopvoortgang en kun je op elk moment `Minten sluiten` of `Minten openen`. Na sluiten worden geen nieuwe mints meer geaccepteerd; tokens die al zijn uitgegeven blijven gewoon geldig.
* Alle projecten verschijnen in de [launchlijst](https://www.gtokentool.com/fwlist), waar gebruikers op tokenadres kunnen zoeken.

<figure><img src="../.gitbook/assets/en-mx-runes-mine.png" alt=""><figcaption><p>Beheer de mintstatus in «Mijn launches»</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-mx-runes-list.png" alt=""><figcaption><p>De launchlijst</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-mx-runes-detail.png" alt=""><figcaption><p>De launchdetailpagina zoals gebruikers die zien</p></figcaption></figure>

## Veelgestelde vragen (FAQ)

### Q: Zijn launch, Runes en inscriptie hetzelfde?

**A:** Op dit platform zijn het dezelfde soort product: een vaste prijs per eenheid waarbij overmaken meteen mint. De pagina noemt het consequent «launch», terwijl ervaren gebruikers ook «Runes» of «inscriptie» zeggen.

### Q: Komt het geld dat gebruikers betalen via het platform binnen?

**A:** Nee. De native munt die gebruikers bij het minten betalen, komt direct op jouw ontvangstadres binnen; het platform rekent alleen 2% kosten over de omzet.

### Q: Kan ik na het aanmaken de prijs, het aantal tokens per eenheid of het totaal nog wijzigen?

**A:** Nee. Die parameters staan in het contract; na het aanmaken kun je alleen minten aan- en uitzetten. Voor andere parameters moet je een nieuwe launch aanmaken.

### Q: Waarom moet de tokenhandel per se uit staan?

**A:** Het launchcontract geeft tokens uit tegen een vaste prijs per eenheid. Wordt de token al in een pool verhandeld, dan kunnen gebruikers eerst in de pool kopen en daarna meedoen aan de launch, of de tokens uit de launch meteen terug in de pool dumpen om te arbitreren; dan verliest de launchprijs zijn betekenis.

### Q: Wat is het verschil tussen een gewone launch en een Binance AI-exclusieve launch?

**A:** Aan een gewone launch kan elke wallet deelnemen door simpelweg over te maken; een Binance AI-exclusieve launch accepteert op contractniveau alleen wallets met een Binance Agent ID, en de pagina toont alleen de instructie die je aan Binance AI kunt geven, zonder knop om direct te minten.

### Q: Waarom mislukt het aanmaken meestal?

**A:** Meestal door te weinig native munt voor de deploymentkosten, te weinig tokensaldo of goedkeuring, een token waarvan de handel nog aan staat, of een adres dat geen ERC-20-contract is. De pagina zet de reden vóór het indienen al op een rij.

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
