---
description: "Maak in één klik een SPL-token op Solana, zonder code, met de optie om een vanity-contractadres te genereren."
---

# Solana-token maken in één klik (met vanity-adres)

**[Tool openen](https://sol.gtokentool.com/nl/Token/createToken)** <!-- tool-cta -->

Met de tokenmaker van GTokenTool wordt het aanmaken van een SPL-token een invulformulier: je vult naam, symbool, decimalen en supply in, uploadt een logo en bevestigt. Daarna staat je token op Solana, zonder dat je code hoeft te schrijven. De tool kan ook een vanity-contractadres genereren en je kiest bij het aanmaken of je afstand doet van het update-, bevries- en mintrecht.

Deze pagina gaat over een standaard SPL-token. Wil je een token waarbij elke transfer een fee afdraagt, lees dan [Solana SPL Token 2022: token met overdrachtskosten maken](token-2022-creation.md).

## Videotutorial

{% embed url="https://youtu.be/lWb8YsgsTTA?si=t8B6hd5b8YZ32Qix" %}

## Vereisten

1. Een Solana-wallet ([Phantom-wallet installeren](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. De servicekosten van het platform zijn 0.05 SOL. Met huur van accounts, netwerkkosten en andere bijkomende kosten heeft je wallet meer nodig dan 0.05 SOL, vaak ongeveer 0.07 SOL of meer. Wat de pagina vlak voor het versturen aangeeft, is bepalend.
3. Een VPN of vergelijkbare tool, zodat je verbinding naar Solana stabiel blijft.
4. Het tokenlogo en de tokeninfo (naam, symbool, supply, beschrijving, socials enz.).
5. Maak je een token op je telefoon, gebruik dan Phantom of de OKX Web3-wallet. TP Wallet werkt niet: daarmee kun je geen logo uploaden.

## Stappen

### 1. Phantom-wallet verbinden

Open de tokenmaker: [https://sol.gtokentool.com/zh-CN/Token/createToken](https://sol.gtokentool.com/zh-CN/Token/createToken)

Klik op “Wallet verbinden”, bevestig de verbinding in je wallet en kies bij de netwerknode **Main** (mainnet). Zodra de verbinding staat, zie je je walletadres rechtsboven. De schermafbeelding hieronder is gemaakt op testnet; kies bij het echte werk Main.

<figure><img src="../../.gitbook/assets/en-soltokb-create-connect.png" alt=""><figcaption><p>Wallet verbinden</p></figcaption></figure>

### 2. Tokenmodus kiezen, tokeninfo invullen en logo uploaden

Kies eerst bij “Tokenmodus” hoe je het token wilt aanmaken (voor deze pagina: “Standaardtoken”) en vul daarna de tokeninfo in:

<figure><img src="../../.gitbook/assets/en-soltokb-spl-details.png" alt=""><figcaption><p>Tokeninfo invullen</p></figcaption></figure>

**Volledige tokennaam**: de naam van het token (bijvoorbeeld GTokenTool). Engels, Chinees of een mix daarvan mag, maximaal 32 tekens.

**Tokensymbool**: de afkorting van het token, dus het symbool (bijvoorbeeld GTT). Maximaal 10 tekens.

**Decimalen**: bepaalt hoe fijn je het token kunt opdelen. SPL-tokens gaan tot 9 decimalen; gangbaar zijn 6 (voor gebruikerstokens) en 9 (voor toepassingen die precisie nodig hebben). 0 decimalen gebruik je meestal voor NFT's. Onderstaande tabel helpt bij het kiezen:

<figure><img src="https://docs.slerf.tools/~gitbook/image?url=https%3A%2F%2F4224157678-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252F4xjUClsdH3VznI0Aws3J%252Fuploads%252F60ZDrvO0VnA1jOtAwlvi%252Fimage.png%3Falt%3Dmedia%26token%3D6ea135ca-037f-4519-8741-7e33c7a8f773&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=f0232ea0&#x26;sv=2" alt=""><figcaption><p>Referentie voor decimalen</p></figcaption></figure>

**Totale supply**: het totale aantal tokens dat je uitgeeft. De bovengrens hangt af van de decimalen: bij 9 decimalen maximaal 10 miljard, bij 8 decimalen maximaal 100 miljard, en zo verder.

**Beschrijving (optioneel)**: een korte omschrijving van het token.

**Logo**: de tokenafbeelding, die onder meer in wallets verschijnt. De afbeelding mag maximaal 2 MB zijn.

### 3. Contactgegevens toevoegen (optioneel)

Wil je de socials van het project tonen, zet dan “`Contactgegevens toevoegen`” aan en vul alleen de velden in die je nodig hebt. De rest mag leeg blijven.

<figure><img src="../../.gitbook/assets/en-soltokb-spl-social.png" alt=""><figcaption><p>Contactgegevens toevoegen</p></figcaption></figure>

**Officiële website**: link naar de website van het project.

**Telegram**: je Telegram-link.

**Twitter**: je Twitter- (X-)link.

**Discord**: je Discord-link.

### 4. Geavanceerde opties instellen (optioneel)

**Vanity-contract**: wil je het contractadres van je token een herkenbare vorm geven, genereer dan met de vanity-functie een adres en maak daarmee je token aan.

<figure><img src="../../.gitbook/assets/en-soltokb-vanity-panel.png" alt=""><figcaption><p>Vanity-contract genereren</p></figcaption></figure>

**Rechten**: hier bepaal je of je bij het aanmaken afstand doet van het update-, bevries- en mintrecht, en of het token naar een ander adres wordt gemint.

* **Afstand doen van updaterecht**: daarna kun je de tokenmetadata (naam, symbool, logo enz.) niet meer wijzigen.
* **Afstand doen van bevriesrecht**: daarna kun je tokens in wallets van houders niet meer bevriezen.
* **Afstand doen van mintrecht**: daarna kun je geen nieuwe tokens meer minten en ligt de totale supply vast. Afstand doen van het mintrecht geeft investeerders meestal meer vertrouwen.
* **Minten naar een opgegeven adres**: het token wordt gemint naar het adres dat je invult, niet naar de wallet waarmee je aanmaakt.

<figure><img src="../../.gitbook/assets/en-soltokb-spl-advanced.png" alt=""><figcaption><p>Geavanceerde instellingen</p></figcaption></figure>

{% hint style="warning" %}
Rechten die je opgeeft, kun je niet terugdraaien. Wil je later liquiditeit toevoegen op Raydium, dan moet je afstand doen van het bevriesrecht en het mintrecht. Over het updaterecht beslis je zelf; doe je er afstand van, dan kun je de metadata niet meer wijzigen.
{% endhint %}

### 5. Op “Confirm” klikken en het token aanmaken

Controleer alle gegevens en klik op “`Confirm`”. Je wallet vraagt om de transactie te bevestigen; klik daar op “`Confirm`” om de kosten te betalen. Daarmee is het token aangemaakt.

<figure><img src="../../.gitbook/assets/en-soltokb-spl-deploy.png" alt=""><figcaption><p>Bevestigen in de wallet</p></figcaption></figure>

### 6. Tokeninfo bekijken

Na het aanmaken verschijnt een venster met het tokenadres. Kopieer en bewaar het. Je kunt het adres ook opzoeken in de Solana-block-explorer [https://solscan.io](https://solscan.io).

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-08-47.png" alt=""><figcaption><p>Tokeninfo in de block explorer</p></figcaption></figure>

## Resultaat en aandachtspunten

* Je ziet een venster met het tokenadres en het token is te vinden op Solscan: dan is het aanmaken gelukt. Daarna kun je een liquiditeitspool aanmaken zodat het token verhandelbaar wordt.
* Dat je wallet het token eerst als “onbekend token” toont of geen logo laat zien, is normaal. Meestal loopt de walletinfo achter; zie de veelgestelde vragen hieronder.
* Het update-, bevries- en mintrecht komen niet terug zodra je ze hebt opgegeven. Wil je later nog kunnen minten, houd dan het mintrecht.

## Veelgestelde vragen (FAQ)

### Q: Moet het contract open source zijn om een token op Solana te maken?

**A:** Nee. Een token op Solana is een account dat met het officiële, al gepubliceerde programma wordt aangemaakt; alle SPL-tokens gebruiken hetzelfde programma.

### Q: Waarom toont mijn wallet na het aanmaken een onbekend token of geen logo?

**A:** De informatie in Phantom loopt soms achter; het duurt even voordat logo en tokennaam verschijnen. Zoek het tokenadres in een Solana-explorer om de gegevens alvast te controleren.

### Q: Wanneer moet ik afstand doen van rechten?

**A:** Tokens waarmee je liquiditeit op Raydium wilt toevoegen, moeten afstand doen van het bevriesrecht en het mintrecht. Of je het updaterecht opgeeft, mag je zelf bepalen; daarna kun je de metadata niet meer wijzigen.

### Q: Kost het uploaden van een logo geld?

**A:** Nee. Het platform slaat afbeeldingen op via IPFS, dus uploaden is gratis.

### Q: Wat als het tokenlogo niet verschijnt?

**A:** Mogelijk voldoet het token niet aan de eisen die de wallet stelt. Wil je dat gebruikers het logo zien, dan moet het token op CoinGecko of Birdeye.so staan. Phantom toont om redenen van snelheid en resources niet van elk token een logo, zeker niet bij nieuwe tokens of tokens met een lage TVL of marktkapitalisatie.

### Q: Wat is een tokensymbool?

**A:** Het symbool is de korte aanduiding van een token, meestal een paar hoofdletters zoals SOL of USDC. Op de aanmaakpagina heet dit veld “Tokensymbool”.

### Q: Wat zijn decimalen en wat vul ik in?

**A:** Decimalen bepalen hoe fijn je een token kunt opdelen. SPL-tokens gaan tot 9 decimalen; gangbaar zijn 6 (voor gebruikerstokens) en 9 (voor toepassingen die precisie nodig hebben), en 0 gebruik je meestal voor NFT's.

### Q: Waarom afstand doen van het recht om metadata te wijzigen?

**A:** Daarna kun je de basiskenmerken van het token (naam, symbool, afbeelding enz.) niet meer aanpassen. Projecten doen dit vaak om transparantie te tonen: het is duidelijk dat de tokeninfo niet meer verandert.

### Q: Wat betekent afstand doen van het bevriesrecht?

**A:** Daarna kan de maker de tokens van geen enkele houder meer bevriezen of deblokkeren, wat het vertrouwen in het token vergroot.

### Q: Wat betekent afstand doen van het mintrecht?

**A:** Daarna kan er na de uitgifte niets meer bijgemint worden en ligt de supply vast, wat inflatie voorkomt.

### Q: Hoe blijft het token dat ik aanmaak veilig?

**A:** De tokenmaker van GTokenTool volgt de gangbare veiligheidspraktijken van het Solana-netwerk. Je privésleutel goed bewaren en nooit delen met onbetrouwbare partijen is de belangrijkste voorwaarde voor een veilig token.

### Q: Hoe lang duurt het aanmaken van een token?

**A:** Meestal een paar minuten. Zodra je alles hebt ingevuld en betaald, staat het token vrijwel direct op Solana.

### Q: Kan ik later extra Solana SPL-tokens minten?

**A:** Ja, mits je bij het aanmaken het mintrecht hebt behouden. Heb je dat recht opgegeven, dan is extra minten niet meer mogelijk.

### Q: Wat als ik te weinig SOL heb voor de netwerkkosten (gas)?

**A:** De servicekosten van het platform zijn 0.05 SOL. Voor het aanmaken van het token en de bijbehorende accounts komen huur van accounts, netwerkkosten en andere bijkomende kosten bij, samen ongeveer 0.13 SOL. Zorg dus voor voldoende saldo. Dit is geen vaste totaalprijs; wat de pagina vlak voor het versturen aangeeft, is bepalend.

### Q: Waarom kan ik mijn token niet versturen?

**A:** De ontvanger moet eerst een bijbehorend Token Account hebben (aan te maken met `spl-token create-account`).

### Q: Ik heb per ongeluk afstand gedaan van een recht. Wat nu?

**A:** Een opgegeven recht komt niet terug. Heb je bijvoorbeeld het mintrecht (mint authority) vernietigd, dan kun je nooit meer bijminten. Denk daarom vooraf na over je keuzes.

### Q: Wat heb ik nodig om mijn logo en info op CoinMarketCap en vergelijkbare platforms te tonen?

**A:** Je moet de tokenmetadata via Metaplex uploaden.

## Verbind met GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram-community**: [Word lid van de officiële groep](https://t.me/gtokentool)
* **Twitter (X)**: [Volg de laatste updates](https://x.com/gtokentool)
* **Officiële documentatie**: [Lees de GitBook-docs](https://docs.gtokentool.com/)
* **Open source**: [Bezoek de GitHub-repository](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Videotutorials**: [Abonneer je op het YouTube-kanaal](https://www.youtube.com/@GTokenTool)

> **Risicowaarschuwing en disclaimer**
>
> GTokenTool behoudt zich het recht voor deze kennisgeving op elk moment, om welke reden dan ook en naar eigen goeddunken te wijzigen, aan te passen of in te trekken, zonder voorafgaande kennisgeving.
>
> Bovenstaande informatie is alleen bedoeld als algemene informatie. GTokenTool doet geen aanbevelingen en geeft geen garanties met betrekking tot virtuele activa, producten of promoties op dit platform. De prijzen van virtuele activa schommelen sterk en beleggen of handelen in virtuele activa brengt grote risico's met zich mee. **Investeer voorzichtig.**
