---
description: "Maak een token op Pump.fun en stop de eerste aankoop van de aanmaakwallet en de aankopen van geïmporteerde wallets in hetzelfde Jito-bundle."
---

# Pump: token lanceren en gebundeld kopen (bundled buy)

**[Tool openen](https://sol.gtokentool.com/nl/pump/bundle)** <!-- tool-cta -->

Open je “Pump: lanceren en kopen”, dan vul je de tokeninfo in en upload je een logo, terwijl de eerste aankoop van de aanmaakwallet en (optioneel) de aankopen van meerdere geïmporteerde wallets in hetzelfde Jito-bundle worden uitgevoerd als waarmee je het pump.fun-token aanmaakt. Het hele bundle wordt atomair uitgevoerd: alles slaagt of alles mislukt. Zonder walletverbinding staat onderaan de pagina **Connect**; pas na het verbinden verschijnen “Nu aanmaken” en de keuzes voor de Jito-tip.

## Videotutorial

{% embed url="https://youtu.be/RXyiSEgt90o" %}

## Vereisten

1. Een Solana-wallet ([Phantom-wallet installeren](../auxiliary-tutorial/phantom-wallet-installation.md)). Controleer of het netwerk in de bovenbalk **Solana Mainnet** is.
2. Genoeg SOL in de aanmaakwallet voor: de eerste aankoop volgens “Aankoopbedrag” van de aanmaakwallet, de servicekosten van het platform, de Jito-tip (stel je in na het verbinden), netwerkkosten en eventueel “Tokencontract vooraf genereren” (0.08 SOL).
3. Tokennaam, symbool, beschrijving en een logo (aanbevolen 256×256, png / jpg / jpeg / gif).
4. Zet je “Geïmporteerde wallets laten voorkopen” aan, dan heb je ook de geïmporteerde wallets en hun aankoopbedragen nodig. Plak privésleutels nooit in chats of documenten.
5. **Kosten (wat de pagina op dat moment toont, is bepalend)**: het uitgiftegedeelte noemt **0.02 SOL** per adres, betaald door de aanmaakwallet. De gids op dezelfde pagina vermeldt daarnaast: VIP 0.001; met “Lanceren en na migratie kopen” aan wordt het 0.1 SOL als vaste prijs. Het “maximum per keer” in die gids zegt Pump maximaal 16 geïmporteerde adressen en LetsBonk 12, terwijl het uitgiftegedeelte van het formulier “maximaal 12 adressen” zegt. Wijkt dat af, ga dan uit van wat de pagina toont op het moment dat je werkt.

## Stappen

### 1. De pagina “Pump: lanceren en kopen” openen

Open: [https://sol.gtokentool.com/zh-CN/pump/bundle](https://sol.gtokentool.com/zh-CN/pump/bundle)

De paginatitel is “Pump: lanceren en kopen”. Klik rechtsboven op **Connect** om je wallet te verbinden en controleer of het netwerk **Solana Mainnet** is. De taalkeuze staat op Chinees.

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-01-full-unconnected.png" alt="Volledige pagina Pump: lanceren en kopen zonder walletverbinding"><figcaption><p>De hele pagina zonder verbinding: tokeninfo, tokenlogo, functieopties, aankoopparameters voor andere wallets, tokencontract en uitgiftegedeelte; de knop is Connect</p></figcaption></figure>

### 2. De tokeninfo invullen en de quote-valuta kiezen

Vul bij “Tokeninfo” in:

* **Volledige tokennaam**
* **Tokensymbool**
* **Aankoopbedrag (SOL)**: het bedrag van de eerste aankoop door de aanmaakwallet bij de lancering. De pagina licht toe: bij pump gaat elk token de liquiditeit in en mag je als eerste een klein deel kopen, dus zorg dat de aanmaakwallet genoeg saldo heeft.
* **Beschrijving**
* **Quote-valuta**: SOL of USDC

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-02-token-fields.png" alt="Velden voor tokeninfo"><figcaption><p>Vul de volledige naam, het symbool en het aankoopbedrag in en kies SOL of USDC als quote-valuta</p></figcaption></figure>

### 3. Het tokenlogo uploaden

Sleep een logo naar “Tokenlogo” of klik om te uploaden. Aanbevolen formaat 256×256 pixels; png, jpg, jpeg en gif worden ondersteund. Lukt uploaden niet, probeer dan van netwerk te wisselen.

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-03-logo-upload.png" alt="Leeg uploadgebied voor het tokenlogo"><figcaption><p>Uploadgebied voor het tokenlogo: slepen of klikken, bij voorkeur 256×256</p></figcaption></figure>

### 4. Naar wens functieopties aanzetten

Bij “Functieopties” kun je schakelen (standaard uit):

* **Contactgegevens toevoegen (optioneel)**
* **Chaos-modus**
* **Beloningen voor houders**
* **Lanceren en na migratie kopen**

Gebruik je het voor het eerst, laat de laatste drie dan uit tot je de kosten en de eisen voor de eerste aankoop begrijpt. Zet je “Contactgegevens toevoegen” aan, dan kun je website, Telegram, Twitter en vergelijkbare velden invullen.

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-04-options.png" alt="Alle functieopties staan uit"><figcaption><p>Functieopties: contactgegevens toevoegen, chaos-modus, beloningen voor houders, lanceren en na migratie kopen</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-07-contacts-empty.png" alt="Lege velden na het openen van contactgegevens toevoegen"><figcaption><p>Na het aanzetten van “Contactgegevens toevoegen” kun je website, Telegram en Twitter invullen (optioneel)</p></figcaption></figure>

### 5. (Optioneel) geïmporteerde wallets laten voorkopen

Zet bij “Aankoopinstellingen voor andere wallets” de optie “Geïmporteerde wallets laten voorkopen” aan en voeg volgens de aanwijzingen op de pagina geïmporteerde wallets met hun eigen aankoopbedrag toe. De servicekosten betaalt de aanmaakwallet.

{% hint style="warning" %}
Geïmporteerde privésleutels worden alleen lokaal in de browser gebruikt om te ondertekenen. Deel je privésleutel met niemand en laat hem niet zien in schermafbeeldingen van tutorials of in chats. Laat het aankoopbedrag van elke geïmporteerde wallet niet het hele saldo opslokken; er moet ruimte blijven voor netwerkkosten.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-05-import-wallets-off.png" alt="De optie om geïmporteerde wallets te laten voorkopen staat uit"><figcaption><p>Het parameterblok terwijl “Geïmporteerde wallets laten voorkopen” uit staat; zet het pas aan als je het nodig hebt en volg dan de aanwijzingen op de pagina</p></figcaption></figure>

### 6. Kosten en tokencontract controleren en na het verbinden aanmaken

Bij “Tokencontract” kun je “Tokencontract vooraf genereren (0.08 SOL)” kiezen. Het uitgiftegedeelte vermeldt: maximaal 12 adressen, alle servicekosten betaald door de aanmaakwallet, 0.02 SOL per adres.

Zonder verbinding is de knop **Connect**. Na het verbinden kies je volgens “Hoe het werkt” op de pagina een Jito-tip (in de gids als voorbeeld 0.0001 / 0.0003 / 0.0008 of een eigen bedrag), controleer je alle instellingen en klik je op “Nu aanmaken”; bevestig daarna de handtekening in je wallet. Het venster met het resultaat toont onder meer het contractadres (in deze tutorial zie je geen schermafbeelding van een ondertekend resultaat).

Het maximumaantal adressen in de gids op dezelfde pagina kan afwijken van “maximaal 12 adressen” in het formulier; ga uit van de tekst die de pagina toont vlak voordat je verstuurt.

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-06-tip-and-fee.png" alt="Kosten in het uitgiftegedeelte en de gids op de pagina"><figcaption><p>Toelichting op de kosten in het uitgiftegedeelte en het maximumaantal adressen en de servicekosten uit de gids “Hoe je op pump.fun gebundeld koopt” op dezelfde pagina</p></figcaption></figure>

## Resultaat en aandachtspunten

* Het aanmaken en de aankopen worden als één Jito-bundle verstuurd: het hele pakket slaagt of faalt. Volgens de gids worden er geen kosten gemaakt voor aanmaken, aankopen, servicekosten en tip zolang het bundle niet on-chain komt.
* Bewaar het tokencontractadres uit het resultaat; je kunt het controleren op Solscan of Pump.fun.
* Opgegeven of vastgezette metadata (naam, symbool enz.) is na het aanmaken nauwelijks nog te wijzigen. Controleer alles voordat je verstuurt.
* “Chaos-modus”, “Beloningen voor houders” en “Lanceren en na migratie kopen” veranderen de kosten en de eisen voor de eerste aankoop. Lees de uitleg op de pagina voordat je ze aanzet.

## Veelgestelde vragen (FAQ)

### Q: Kopen de andere wallets op hetzelfde moment?

**A:** Ja. Het aanmaken van het token, de eerste aankoop van de aanmaakwallet, de servicekosten en de tip zitten in hetzelfde bundle; de aankopen van de geïmporteerde wallets volgen direct daarna als gegroepeerde orders. Volgens de pagina wordt het bundle gelijktijdig naar meerdere Jito block engines gestuurd.

### Q: Hoeveel adressen kunnen er maximaal mee bij één lancering?

**A:** Het uitgiftegedeelte van het formulier zegt “maximaal 12 adressen”. De gids op dezelfde pagina noemt Pump maximaal 16 geïmporteerde adressen en LetsBonk 12. Ga uit van wat de pagina toont op het moment dat je werkt en blijf onder het maximum dat je ziet.

### Q: Hoe worden de servicekosten berekend en wie betaalt ze?

**A:** Het uitgiftegedeelte toont 0.02 SOL per adres, betaald door de aanmaakwallet. De FAQ op dezelfde pagina noemt daarnaast VIP 0.001; met “Lanceren en na migratie kopen” aan wordt het 0.1 SOL als vaste prijs; een contract vooraf genereren kost 0.08 SOL extra.

### Q: Wat is het “Aankoopbedrag” bij het aanmaken?

**A:** Dat is het bedrag van de eerste aankoop door de aanmaakwallet. Het saldo van die wallet moet de eerste aankoop, de servicekosten, de Jito-tip en de netwerkkosten dekken.

### Q: Worden er kosten gerekend als het hele pakket mislukt?

**A:** Volgens de gids op de pagina wordt een bundle atomair uitgevoerd: komt het niet on-chain, dan zijn er geen kosten voor aanmaken, aankopen, servicekosten en tip.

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
