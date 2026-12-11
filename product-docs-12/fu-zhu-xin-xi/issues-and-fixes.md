---
---

# Veelvoorkomende fouten oplossen

Hieronder staan de meest voorkomende problemen per situatie, met per onderwerp een korte controlelijst en een werkbare oplossing. Loop bij een dringend probleem eerst deze pagina door; kom je er niet uit, vraag dan hulp in de community-[Telegram-groep](https://t.me/gtokentool).

{% hint style="warning" %}
Zorg dat je een correcte back-up van je herstelzin of privésleutel hebt voordat je iets doet met «Reset» of «Remove». Met één verkeerde handeling kunnen assets definitief verloren gaan.
{% endhint %}

### 1. Problemen met de walletverbinding

**Hoe het zich uit:** de dApp kan geen verbinding maken met de wallet of je krijgt geen venster voor goedkeuring.

**Stappen:**
1. Controleer of je wallet ontgrendeld is en of je in de juiste browser (of mobiele app) werkt.
2. Controleer of je op het juiste netwerk zit (kijk bovenaan in MetaMask bij de netwerkkeuze).
3. Sluit de browserextensie of mobiele app en open hem opnieuw; helpt dat niet, wissel dan van RPC (gebruik een alternatieve publieke node).
4. Gebruik je een browserextensie, wis dan de cache van de pagina of probeer het in incognitomodus of in een andere browser.
5. Controleer of een adblocker of privacy-extensie de pop-up blokkeert; zet die uit en probeer opnieuw.

### 2. Transactie mislukt / revert (contract-rollback)

**Hoe het zich uit:** de transactie wordt opgenomen in een blok maar heeft de status mislukt (reverted), met de melding revert of een foutmelding erbij.

**Stappen:**
1. Zoek de transactie op in de block explorer en bekijk de reden van mislukken (soms staat er een revert-string bij).
2. Controleer de ingevoerde parameters: doeladres, bedrag en de naam van de contractmethode.
3. Bij een ERC20-transfer: controleer of de afzender genoeg allowance (approve) aan het contract heeft gegeven.
4. Gaat het om een contractaanroep, controleer dan de logica van het contract (bijvoorbeeld een whitelist, een minimale holding of een pauzeschakelaar). Neem contact op met de contractontwikkelaar of lees de openbare documentatie van het contract.
5. Mislukt het aanmaken of deployen van een token? Let dan op de initialisatieparameters en de constructor van het contract.

**Oplossing:**
* Reproduceer het eerst op testnet (sterk aanbevolen).
* Is het een allowance-probleem, roep dan eerst approve aan en doe daarna de transfer of swap.
* Komt het door de logica van het contract zelf, dan moet de ontwikkelaar het oplossen of moet je werken volgens de eisen van het contract.

### 3. Te weinig gas / gas-schatting mislukt

**Hoe het zich uit:** de transactie wordt geweigerd (insufficient funds), de gas-schatting mislukt of de transactie blijft hangen op pending.

**Stappen:**
1. Controleer of het account genoeg van de native munt heeft (de gas-munt van de keten, bijvoorbeeld ETH/BNB/OKB/XPL); het gaat dus niet om je tokenbalans.
2. Op ketens die betaling door derden of met stablecoins ondersteunen: controleer of er toch wat native munt nodig is voor de minimale transactiekosten.
3. Hangt een transactie te lang op pending, gebruik dan in je wallet «Speed up» (vervangen met een hogere prijs) of «Cancel» (een lege transactie met dezelfde nonce en hoger gas versturen om hem te vervangen).
4. Kan je wallet het gas niet schatten, wissel dan van RPC (tijdelijk naar Infura/Alchemy/een publieke node) en verstuur opnieuw.
5. Mislukt de schatting steeds vaker, dan ligt het vaak aan de RPC-node of aan een contract met veel berekeningen waardoor de schatting een time-out krijgt. Gebruik dan een betaalde node of roep het contract in stappen aan (minder complexiteit per keer).

### 4. Transactie blijft hangen op pending

**Hoe het zich uit:** de transactie blijft pending; ze mislukt niet en wordt niet bevestigd.

**Stappen:**
1. Vergelijk in de block explorer de gas price van de transactie met de gemiddelde gas price van de keten.
2. Is die te laag, vervang de transactie dan via Speed Up in je wallet tegen een hogere gas price; in geavanceerde wallets kan dat ook met «Replace transaction» (zelfde nonce, hogere fee).
3. Wil je annuleren, verstuur dan een «cancel»-transactie met dezelfde nonce en een hogere gas price die niets doet. Let op het risico en zorg dat je de herstelzin hebt geback-upt.
4. Werkt de RPC-node niet goed (node loopt achter), wissel dan van node en zoek opnieuw.

### 5. Token verstuurd maar saldo niet zichtbaar / contract niet geverifieerd

**Hoe het zich uit:** de transactie is gelukt, maar in je wallet is geen tokenbalans te zien, of het contract is in de explorer niet geverifieerd.

**Stappen:**
1. Controleer of je het saldo op het juiste netwerk bekijkt (soms is een token naar een andere keten gestuurd).
2. Gaat het om een nieuw token, voeg het dan handmatig toe in je wallet («Token toevoegen») met het contractadres en de tokenstandaard van de keten.
3. Contract niet geverifieerd: zoek het contractadres op in de explorer (Etherscan / BaseScan / BscScan / PlasmaScan). Is het niet geverifieerd, neem dan contact op met de uitgever of dien de broncode in voor verificatie volgens de instructies van de explorer.
4. Begint het contractadres met 0x…, is de transactie gelukt en staat er een Transfer in de logs, dan is de overdracht on-chain wel gebeurd en toont je wallet alleen de metadata van dat token niet.

**Oplossing:**
* Voeg het tokencontract en de decimalen handmatig toe.
* Het is aan te raden dat het project de broncode on-chain publiceert en verifieert, zodat gebruikers meer vertrouwen hebben.

### 6. Goedkeuring (approve) en risico op diefstal

**Hoe het zich uit:** je hebt een contract goedkeuring gegeven en kunt die niet intrekken, of je bent bang dat je bestolen wordt.

**Stappen en advies:**
1. Gebruik Revoke.cash of Etherscan Token Approvals om grote of niet meer gebruikte goedkeuringen te bekijken en in te trekken.
2. Geef onbekende contracten geen unlimited (onbeperkte) goedkeuring; stel liever een minimale hoeveelheid in of keur per keer goed.
3. Controleer je lijst met goedkeuringen regelmatig en trek riskante goedkeuringen indien nodig in.

### 7. Wallet meldt «netwerk komt niet overeen» of foutieve ketenparameters

**Hoe het zich uit:** MetaMask meldt «connected to the wrong network» of een transactie mislukt met de melding dat het chain-ID niet klopt.

**Stappen:**
1. Controleer of de RPC-URL en het chain-ID in de netwerkinstellingen van je wallet overeenkomen met de keten waarop je wilt werken.
2. Gebruik je een eigen RPC, controleer dan of de ingevulde RPC past bij het chain-ID en het symbool.
3. Controleer bij een nieuwe keten (zoals Plasma of X Layer) altijd of je extra gas-munt nodig hebt (OKB, XPL enzovoort).

### 8. Veelvoorkomende problemen met hardware wallets (Ledger/Trezor)

**Hoe het zich uit:** het ondertekenen blijft hangen of het apparaat ziet het verzoek niet.

**Stappen:**
1. Controleer of de firmware van de hardware wallet en de bijbehorende app (Ledger Live) up-to-date zijn.
2. Gebruik bij het verbinden van de hardware wallet de officiële bridgesoftware (zoals Ledger Live of de bijbehorende browserextensie).
3. Wordt de handtekening geweigerd, controleer dan of de transactiegegevens (bedrag, ontvangstadres, keten) correct op het apparaat worden getoond.
4. Sommige complexe contractaanroepen vragen om extra gegevens die je op de hardware wallet moet bevestigen; lees die goed door en bevestig ze.

### 9. Snelle noodoplossingen (gevorderde gebruikers)

* Van RPC wisselen: voeg in de netwerkinstellingen van je wallet een stabiele node toe (Infura/Alchemy/QuickNode) en schakel daarnaar over.
* MetaMask-account resetten (wist alleen de lokale transactiegeschiedenis, je assets blijven staan): «Settings → Advanced → Reset Account». Controleer voor het resetten altijd of je de herstelzin hebt geback-upt.
* Nonce bekijken en een transactie vervangen: zoek de laatste nonce op in de block explorer en verstuur een nieuwe transactie met dezelfde nonce om de oude te overschrijven.

**Let op:** bij het gebruik van GTokenTool komt 90% van de problemen door de **walletconfiguratie** of een **netwerkprobleem**.

{% hint style="success" %}
1. Herlaad de pagina en wissel van netwerk.
2. Leeg de cache van je wallet (MetaMask: Settings > Advanced > Reset).
3. Controleer de status van de transactiehash in de explorer.
{% endhint %}

### Foutmeldingen en oplossingen in één oogopslag

| Foutmelding | Oorzaak | Oplossing |
| :-------------------------------: | :----------: | :-------------------------------------: |
| **Out of Gas** | Gas Limit te laag | Verhoog de Gas Limit handmatig naar 500k+. GTokenTool gebruikt standaard een veilige waarde. |
| **Nonce Too Low/High** | Nonce-conflict | Je wallet wacht op de bevestiging van de vorige transactie, of stel handmatig de volgende nonce in (opzoeken in de explorer). |
| **Insufficient Funds** | Saldo te laag | Controleer de gas-munt (BNB/ETH/OKB) en houd 0.1 eenheid achter. |
| **Replacement Transaction** | Dubbele ondertekening | Annuleer de vorige transactie of versnel hem (verhoog de Priority Fee). |
| **RPC Error / Network Not Found** | RPC werkt niet | Wissel naar een andere RPC uit je lijst met reservebronnen. |
| **User Rejected** | Handtekening geweigerd | Controleer het bevestigingsvenster en verbind de wallet opnieuw. |
| **Contract Deployment Failed** | Probleem in de contractcode | Controleer de parameters (totale supply >0, geen speciale tekens). Test op testnet. |
| **Low Gas Price** | Fooi te laag | Verhoog de Priority Fee naar 1 Gwei+. |
| **Execution Reverted** | Fout in de contractlogica | Bekijk de details van de transactie; komt vaak voor als de LP-pool niet bestaat. |
| **MetaMask Stuck** | Bug in de gas-schatting | Zet «Advanced Gas» aan en stel het gas handmatig in. |

**Nog steeds niet opgelost?** Stuur een schermafbeelding in de [Telegram-groep](https://t.me/gtokentool) en vraag om hulp.

### Verbind met GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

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
