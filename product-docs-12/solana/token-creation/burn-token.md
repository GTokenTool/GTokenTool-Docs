---
description: "Verbrand een gekozen aantal tokens uit je huidige wallet en verlaag zo de totale supply. Burnen kun je niet terugdraaien."
---

# Solana-tokens burnen

**[Tool openen](https://sol.gtokentool.com/nl/Token/management/actions/burn-token)** <!-- tool-cta -->

Met de burnfunctie van GTokenTool vernietig je tokens uit je eigen wallet: na het burnen zijn die tokens permanent uit de wallet verdwenen en daalt de totale supply van het token. Je hoeft geen contract te schrijven; kies het token, vul het aantal in en bevestig in je wallet.

Projecten gebruiken het vaak voor een deflatieplan of een burnactie om de community een langetermijncommitment te tonen. Let wel: burnen is op zichzelf geen garantie dat de koers stijgt.

## Vereisten

1. Een Solana-wallet, bijvoorbeeld Phantom ([Phantom-wallet installeren](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. Genoeg SOL in de wallet. Burnen kost 0.01 SOL; de netwerkkosten betaalt de verbonden wallet apart.
3. Het contractadres van het token dat je wilt burnen en het aantal dat je wilt verbranden. De tokens moeten in de verbonden wallet staan.

## Stappen

### 1. Je wallet verbinden

Open de burnpagina van [GTokenTool](https://www.gtokentool.com): [https://sol.gtokentool.com/zh-CN/Token/management/actions/burn-token](https://sol.gtokentool.com/zh-CN/Token/management/actions/burn-token)

Klik rechtsboven op wallet verbinden, kies Phantom en selecteer bij de netwerknode **Main** (mainnet). De schermafbeelding hieronder is gemaakt op testnet; kies bij het echte werk Main.

<figure><img src="../../.gitbook/assets/en-soltokb-burn-connect.png" alt=""><figcaption><p>Wallet verbinden en netwerk kiezen</p></figcaption></figure>

### 2. Het token invoeren dat je wilt burnen

Vul het tokenadres in het invoerveld in. Na het laden toont de pagina de gegevens van het token; controleer of dit het token is dat je wilt aanpakken.

<figure><img src="../../.gitbook/assets/en-solburn-loaded.png" alt=""><figcaption><p>Token invoeren en gegevens laden</p></figcaption></figure>

### 3. Het aantal instellen

Vul bij “Aantal burnen” direct een aantal in, of klik op 25%, 50%, 75% of Alles om het naar verhouding te laten invullen. Onder het invoerveld zie je het saldo in de huidige wallet dat je kunt burnen, zodat je kunt controleren.

{% hint style="warning" %}
Burnen kun je niet terugdraaien: verbrande tokens verlaten definitief de omloop en komen niet terug.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-solburn-amount.png" alt=""><figcaption><p>Aantal invoeren of kiezen</p></figcaption></figure>

### 4. De burn versturen

Controleer het aantal nog een keer en klik op “`Burnen bevestigen`”. Bevestig de transactie in het walletvenster dat verschijnt. Daarna meldt de pagina dat het burnen is gelukt.


<figure><img src="../../.gitbook/assets/en-solburn-confirm.png" alt=""><figcaption><p>Bevestigen in de wallet</p></figcaption></figure>
<figure><img src="../../.gitbook/assets/en-solburn-success.png" alt=""><figcaption><p>Melding dat het burnen is gelukt</p></figcaption></figure>

## Resultaat en aandachtspunten

* Nadat de pagina meldt dat het burnen is gelukt, dalen zowel het tokensaldo in je wallet als de totale supply.
* Controleer vooraf of je precies begrijpt waarom je burnt en wat het betekent voor het economische model van je project.
* Burnen is onomkeerbaar: zodra je het uitvoert, zijn de tokens permanent uit de omloop. Controleer het aantal daarom zorgvuldig; een verkeerd aantal kan onverwacht geld kosten.

## Veelgestelde vragen (FAQ)

### Q: Wat betekent een account sluiten?

**A:** Elke keer dat je een nieuw soort token ontvangt, opent Solana automatisch een bijbehorend tokenaccount onder je adres. “Account sluiten” betekent dat alle tokens in dat account worden verbrand en het account wordt opgeheven. Je wallet zelf blijft gewoon bestaan, daar hoef je je geen zorgen over te maken.

### Q: Kan ik een NFT burnen?

**A:** Hier gaat het om het LP-bewijs dat je krijgt als je liquiditeit toevoegt. Op Orca krijg je daarvoor een NFT, en die kan nog niet worden verbrand (pool burnen). Wat je nu kunt verbranden zijn de LP's van Raydium en Meteora.

### Q: Kan ik na het burnen van een pool nog liquiditeit terugtrekken?

**A:** Nee. Na het burnen van de pool kun je de liquiditeit nooit meer terugtrekken.

### Q: Kan ik een burn ongedaan maken?

**A:** Nee. Na het burnen zijn de tokens permanent weg en komen ze niet terug.

### Q: Laat burnen de koers direct stijgen?

**A:** Burnen is op zichzelf geen garantie voor een hogere koers, maar een kleinere supply kan een schaarste-effect geven.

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
