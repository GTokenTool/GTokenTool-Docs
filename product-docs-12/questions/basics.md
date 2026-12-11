---
description: "Wat een token maken precies is, welke keten je kiest en of je code nodig hebt: de begrippen die je voor je eerste token op een rij moet hebben"
---

# Basiskennis

Wat een token maken precies is, welke keten je kiest en of je code nodig hebt: de begrippen die je voor je eerste token op een rij moet hebben. De stappen zelf staan in de tutorials per functie.

## Gerelateerde tutorials

- [Functie-overzicht](../functions.md)
- [Meerdere ketens](../evm/start/duo-lian-zhi-chi.md)
- [Tokentypes vergelijken](../chuang-jian-dai-bi/dai-bi-lei-xing.md)

Dit onderdeel gaat over de kernbegrippen en de onderliggende logica van een tokenuitgifte, zodat je als beginner een goed beeld krijgt en niet vastloopt door verwarring over begrippen. De belangrijkste vragen:

### 1. Wat bedoelen we precies met «een token maken»?

* **Een token maken:** je maakt een Token aan op een blockchain. Naam en aantal bepaal je zelf; jij bent de oprichter van die munt.

### 2. Op welke keten kun je als beginner het beste een token maken?

* **Technische drempel:** qua techniek en kosten zijn **BNB Smart Chain (BSC) en Solana** het makkelijkst om mee te beginnen. GTokenTool ondersteunt meerdere grote ketens.

### 3. Hoe maak je een token?

* Normaal gesproken schrijft een programmeur code en zet die on-chain. Kun je niet programmeren, dan gebruik je een platform zoals GTokenTool dat het in één klik doet. Je betaalt alleen wat servicekosten en je token staat er.

### 4. Heeft een uitgifteplatform een achterdeur?

* Het platform verdient aan servicekosten, dus aan het maken zelf: bij elke creatie rekent GTokenTool een bedrag. De contracten van GTokenTool zijn open source en te verifiëren in een block explorer. Twijfel je, dan kun je de code zelf laten auditen.

### 5. Hoeveel servicekosten betaal je voor een token?

* Dat verschilt per blockchain en wordt meestal betaald in de native munt van die keten. Op BNB Chain rekenen we BNB, op Solana SOL. De tarieven per keten staan in de [kostenpagina](https://docs.gtokentool.com/fu-wu-fei-yong).

### 6. Kan het token na de uitgifte verhandeld worden?

* Zodra je voor het token een liquiditeitspool (Liquidity Pool) hebt aangemaakt, kan het verhandeld worden.

### 7. Komt mijn token op Binance of OKX?

Theoretisch niet; daarvoor is steun van de exchange nodig.

### 8. Krijgt mijn token een prijs te zien?

* Sommige platforms wel (zoals Ave, GMGN en Dextool), andere niet. Vraag het na bij de support van het betreffende platform.

### 9. Zijn het logo en de beschrijving van mijn token zichtbaar?

* Dat verschilt per platform en per wallet: soms direct, soms alleen tegen betaling, soms helemaal niet.

### 10. Komt mijn token op GMGN of DexScreener?

* Natuurlijk. Zodra je liquiditeit hebt aangemaakt en er wordt gehandeld, is je token te vinden op GMGN, Ave, Dextools, DexScreener en vergelijkbare platforms.

### 11. Is de risicocheck van mijn token helemaal groen, of juist hoog?

* Het risico verschilt per blockchain en per tokenfunctie. Maak je je daar veel zorgen over, kies dan een token zonder extra functies: een standaardtoken, waarbij de risicocheck helemaal groen is. Zodra er functionaliteit in zit, kan er een risicoflag bijkomen.

### 12. Wat is een internemarkt en hoe verschilt die van token maken in één klik?

<table><thead><tr><th width="101.99996948242188">Type</th><th>Liquiditeitspool nodig</th><th>Waar de tokens komen</th><th>Mechanisme</th><th>Controle voor het project</th></tr></thead><tbody><tr><td>Internemarkt-uitgifte</td><td>Geen pool nodig</td><td>Zelf kopen, geen startvoorraad</td><td>Geen enkele functie</td><td>Vrijwel geen controle</td></tr><tr><td>Token maken in één klik</td><td>Pool handmatig aanmaken</td><td>Alles komt in je eigen wallet</td><td>Meerdere functies mogelijk</td><td>Meer controle</td></tr></tbody></table>

* Internemarkt: na de uitgifte is er geen pool nodig, maar je hebt zelf geen tokens en moet bijkopen. Er zitten geen mechanismen in, dus het project heeft vrijwel geen controle.
* Token maken in één klik: alle tokens komen in je eigen adres, maar je moet zelf een pool aanmaken. Het project houdt meer controle en kan tokens met verschillende functies maken.

Naast [token maken in één klik](https://sol.gtokentool.com/zh-CN/Token/createToken) ondersteunt GTokenTool ook [Pump-internemarkt](https://sol.gtokentool.com/zh-CN/pump/bundle) en [LetsBonk-uitgifte](https://sol.gtokentool.com/zh-CN/LetsBonk/createToken), met meerdere bundeltools om sneller te handelen.

### 13. Wie heeft de autoriteit over mijn token, en hoe pas je functies aan?

* Sommige tokens hebben autoriteiten, andere niet (een standaardtoken bijvoorbeeld). Heeft je token autoriteiten, dan liggen die standaard bij het walletadres dat de uitgifte heeft betaald. Via onze console of de autoriteitentools kun je ze gebruiken of er afstand van doen.
* [Solana-tokenbeheer](https://sol.gtokentool.com/), [BSC multichain-tokenconsole](https://www.gtokentool.com/managetokens).

<figure><img src=".gitbook/assets/Snipaste_2026-12-01_14-17-34.png" alt=""><figcaption></figcaption></figure>

<figure><img src=".gitbook/assets/Snipaste_2026-12-01_14-20-46.png" alt=""><figcaption></figcaption></figure>

### 14. Welke wallet heb je nodig?

* **Wallet (software/plugin):** op de computer installeer je Chrome plus een walletplugin; wij raden de MetaMask-plugin en de OKX Web3-walletplugin aan. Op de telefoon raden we de OKX-wallet, de TP-wallet en MetaMask aan.
* **Assets (tokens):** de walletsoftware maakt een walletadres aan, en op dat adres moet het benodigde bedrag staan om de uitgifte te betalen. Wil je op BSC een token maken, dan heb je minstens 0.05 BNB nodig.
