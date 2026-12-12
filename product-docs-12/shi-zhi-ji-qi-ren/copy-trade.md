---
description: "Copy trading: volg alle V2/V3-pools van één token en kopieer on-chain trades automatisch op basis van whitelist, bedragsbereik, ratio en richting."
---

# Copy trading

**[Tool openen](https://www.gtokentool.com/nl/bot/follow?chainId=56)** <!-- tool-cta -->

Copy trading volgt niet het account van een of andere KOL, maar **alle V2/V3-pools** van één token bij de verschillende beurzen (PancakeSwap, Uniswap en hun deployments op elke keten). Verschijnt er in een pool een trade die aan je regels voldoet, dan wordt die hier in verhouding gekopieerd. Omgekeerd kan ook: koopt iemand anders, dan verkoop jij; verkoopt hij, dan koop jij.

Een paar belangrijke instellingen: de whitelist bepaalt «wie je volgt», het bedragsbereik bepaalt «welke orders groot genoeg zijn», de ratio bepaalt «hoeveel je meedoet» en de richting bepaalt «koop je mee of verkoop je mee». Bij een match gaat de transactie er direct uit, zonder tweede bevestiging; de standaardwaarden zijn daarom voorzichtig. Test eerst met kleine bedragen en schaal daarna op.

De uitvoeringswallets zijn dezelfde als die je in de [marktkapitalisatie-bot](market-cap-robot.md) hebt geïmporteerd; je onderhoudt ze niet apart. Copy trading is een eigen pagina: naar een andere pagina binnen de site gaan stopt het niet.

## Vereisten

1. Een wallet in je browser, met het netwerk op een keten die copy trading ondersteunt. Nu ondersteund: BNB Chain, BSC-testnet, Ethereum, Arbitrum, Polygon, Base, X Layer, Robinhood, Arc; bij andere ketens meldt de pagina direct «Copy trading wordt op deze keten nog niet ondersteund». De installatiestappen staan in de [handleiding voor het installeren van MetaMask](../fu-zhu-xin-xi/metamask-installation.md).
2. Uitvoeringswallets: genereer of importeer ze in het walletpaneel van de [marktkapitalisatie-bot](market-cap-robot.md) of via «Wallets beheren» op deze pagina. Elke wallet heeft drie bedragen nodig: het bedrag van deze copy-trade, 5% servicekosten en minimaal 0.001 native munt als gasreserve.
3. De token heeft al een pool: de token heeft een pool op een V2- of V3-beurs als PancakeSwap of Uniswap. Na het invullen van het contractadres zoekt de pagina de pools automatisch op; je hoeft niet eerst handmatig een pooladres te zoeken.
4. Kosten: **5%** van de transactiewaarde per trade, in de quote-munt (bij een native pool dus BNB, bij een USDT-pool USDT); bij een kooporder gaat het van je wallet af, bij een verkooporder van de opbrengst. Er is geen vast tarief per keten en je hebt geen abonnement nodig.

## Stappen

### 1. Open de copy-tradingpagina en verbind je wallet

Open [Copy trading](https://www.gtokentool.com/bot/follow?chainId=56), controleer in het netwerkmenu bovenin dat je op BNB Chain zit en klik rechtsboven op «Wallet verbinden»; kies **Injected** (een browserextensie als MetaMask). Pas na het verbinden zie je de uitvoeringswallets en kun je transacties versturen.

<figure><img src="../.gitbook/assets/en-ct-01-connect-injected.png" alt=""><figcaption><p>Kies Injected bij het verbinden van je wallet</p></figcaption></figure>

### 2. Kies de DEX, vul het tokenadres in en kies de kostenstaffel

Kies in «Copy-instellingen» eerst de DEX (op BNB Chain zijn dat PancakeSwap V2/V3 en Uniswap V2/V3) en plak dan het contractadres van de token die je wilt volgen. Na het invullen zoekt het paneel de pools automatisch op en toont het in de samenvattingsbalk het handelspaar, de referentieprijs en de pools die worden gevolgd.

Kies je een V3-DEX, dan moet je ook het kostenniveau kiezen: bij PancakeSwap V3 is dat 0.01% / 0.05% / 0.25% / 1%, bij Uniswap V3 0.01% / 0.05% / 0.3% / 1%; staffels zonder pool bij die DEX worden grijs. De prijs verschilt per staffel en jij bepaalt welke je volgt. Laat je «Quote-munt (pool)» leeg, dan is het een native pool (BNB); je kunt ook USDT of een andere quote-munt kiezen.

<figure><img src="../.gitbook/assets/en-ct-02-dex-token-pool.png" alt=""><figcaption><p>Kies de DEX en vul het tokenadres in; het paneel zoekt handelspaar en pools automatisch op</p></figcaption></figure>

### 3. Stel de whitelist, het bedragsbereik en de richting in

De **whitelist** bevat één adres per regel en bepaalt wier trades je volgt; laat je hem leeg, dan volg je iedereen en tellen alle trades in de hele pool mee (de pagina waarschuwt daar in rood voor). **Uitgesloten adressen** zijn adressen die je niet volgt; de uitvoeringswallets worden hier automatisch aan toegevoegd, zodat je niet tegen jezelf handelt.

Het **bedragsbereik om te volgen** vul je in de quote-munt in (bij een native pool dus BNB); bronorders onder de ondergrens of boven de bovengrens worden niet gevolgd. Laat je de bovengrens leeg, dan is er geen maximum. De **copy-ratio** is een percentage van de bronorder, van 1 tot 500: bij meekopen rekent de tool met de BNB die de bronorder uitgeeft, dus een bronorder van 1 BNB met 100% is 1 BNB en met 10% is 0.1 BNB; bij meeverkopen rekent hij met het aantal tokens dat de bronorder verkoopt. De **slippage-bescherming** bepaalt de minimale opbrengst van deze transactie en staat standaard op 10%.

Vink tot slot de richting aan: bij kooporders kies je «Meekopen» of «Tegengesteld verkopen», bij verkooporders «Meeverkopen» of «Tegengesteld kopen»; je kunt ook maar één van beide aanzetten. Let op het cruciale feit dat eronder staat: bij een match gaat de transactie direct de deur uit, zonder tweede bevestiging, en elke trade kost 5% servicekosten over de transactiewaarde.

<figure><img src="../.gitbook/assets/en-ct-03-rules-whitelist-ratio.png" alt=""><figcaption><p>Whitelist, bedragsbereik, ratio, slippage en koop- of verkooprichting</p></figcaption></figure>

### 4. Zet de uitvoeringswallets klaar

Klap de kaart «Uitvoeringswallets» open; hier staat dezelfde walletpool als die van de marktkapitalisatie-bot, in een tabel met adres / saldo native munt / tokensaldo / volgorde. Copy trading gebruikt deze wallets om de beurt; elke wallet moet «dit bedrag + 5% servicekosten» kunnen betalen en daarnaast wat native munt voor gas overhouden.

Heb je te weinig wallets of wil je een andere set, klik dan rechts op de kaart op «Wallets beheren» om «Botwallets» te openen en daar privésleutels te importeren of nieuwe wallets te genereren. Tijdens een lopende copy-trade kun je de walletpool niet wijzigen; stop eerst.

<figure><img src="../.gitbook/assets/en-ct-04-execution-wallets.png" alt=""><figcaption><p>Uitvoeringswallets: adres, saldo en volgorde</p></figcaption></figure>

### 5. Start het copy trading

Klik op «Copy trading starten» om te gaan volgen. Tijdens het draaien verschijnt boven in het paneel een rode balk «Copy trading actief», met daarachter vier tellers: gescand / gematcht / uitgevoerd / overgeslagen. De instellingen zijn dan vergrendeld; wil je iets wijzigen, klik dan eerst op «Copy trading stoppen». Naar een andere pagina binnen de site gaan stopt het niet; sluiten, verversen of van keten wisselen wel.

<figure><img src="../.gitbook/assets/en-ct-05-start-run.png" alt=""><figcaption><p>Klik op «Copy trading starten» om trades in de pools te volgen</p></figcaption></figure>

## Resultaat en belangrijke opmerkingen

Na het starten schrijft het logboek regel voor regel: de handelsparen en het aantal pools dat wordt gevolgd, de instellingen die echt actief zijn, en per trade of overslaan de reden.

<figure><img src="../.gitbook/assets/en-ct-06-running-log.png" alt=""><figcaption><p>Logboek: gevolgde pools, actieve instellingen en weggefilterde trades</p></figcaption></figure>

* De hash met het label «bronorder» is de transactie van iemand anders die het kopiëren activeerde; alleen de regel met «transactie» is je eigen verzonden transactie. Je kunt een hash direct openen in de block explorer.
* Overslaan wordt op twee manieren getoond: filters als niet op de whitelist, een uitgesloten adres of de richting staat niet aan worden samengevat in één regel «gefilterd in de laatste minuut» met een aantal; bedrag buiten het bereik, te weinig saldo of te weinig gasreserve worden direct als aparte regel geschreven. Met «Overgeslagen regels verbergen» klap je ze weg.
* De 5% servicekosten zijn maar één kostenpost; tel daar de poolkosten bij (bij V2 ongeveer 0.25%–0.3%, bij V3 de gekozen staffel), plus slippage en gas. Copy trading neemt andermans trades volgens regels over en garandeert niet dat je met meekopen winst maakt.
* Laat je de whitelist leeg, dan activeert elke kooporder in de pool die binnen het bedragsbereik valt een kopie; vul liever eerst één of twee adressen in, zet de ratio op ongeveer 10% en draai één keer met een klein bedrag voordat je opschaalt.
* Tegengesteld kopiëren is ook echt met geld handelen: als iemand koopt en jij verkoopt, short je in een stijgende markt. Test dat eerst met kleine bedragen.
* Van keten wisselen in de balk bovenin stopt het copy trading direct (je volgde de pools van de oude keten); wijzig je de token of de kostenstaffel, controleer dan opnieuw de «gevolgde pools» in de samenvattingsbalk.
* De privésleutels van de uitvoeringswallets ondertekenen alleen lokaal in je browser; copy trading bewaart of uploadt zelf geen privésleutels. De walletpool is dezelfde als die van de marktkapitalisatie-bot.

## Veelgestelde vragen (FAQ)

### Q: Gebruikt copy trading mijn privésleutels?

**A:** De uitvoeringswallets worden in het paneel van de marktkapitalisatie-bot gegenereerd of geïmporteerd en ondertekenen lokaal in je browser; copy trading bewaart en uploadt zelf geen privésleutels.

### Q: Welke ketens worden ondersteund?

**A:** BNB Chain, BSC-testnet, Ethereum, Arbitrum, Polygon, Base, X Layer, Robinhood en Arc. Bij andere ketens meldt de pagina na het verbinden: «Copy trading wordt op deze keten nog niet ondersteund: er zijn nog geen V2/V3-beurzen geconfigureerd om te volgen».

### Q: Mag de whitelist leeg blijven?

**A:** Ja, maar dan volg je alle trades in de pool en activeert elke kooporder binnen het bedragsbereik een kopie. Wil je alleen bepaalde personen volgen, vul dan één adres per regel in de whitelist in.

### Q: Waarom zijn sommige trades niet gevolgd?

**A:** Bedragsbereik, whitelist, uitgesloten adressen en richting filteren al een deel weg; ook na een match kan een trade worden overgeslagen door te weinig saldo, te weinig gasreserve of vertraging van de node. Het logboek vermeldt de exacte reden; redenen uit de groep «niet gevolgd» worden samengevat en geteld.

### Q: Hoe worden de servicekosten berekend?

**A:** 5% van de transactiewaarde per trade, in de quote-munt. Bij een native pool en een ratio van 100% op een kooporder van 1 BNB kost die trade 1 BNB plus 0.05 BNB servicekosten (gas apart); bij een verkooporder gaat 5% van de opbrengst af.

### Q: Hoe verhoudt copy trading zich tot de marktkapitalisatie-bot?

**A:** Ze delen dezelfde uitvoeringswallets en dezelfde nodelijst, maar copy trading is een eigen pagina op /bot/follow en volgt echte trades in de pools in plaats van met intervallen volume te maken; bij een ketenwissel stopt copy trading.

### Q: Wat is tegengesteld kopiëren?

**A:** Je draait de richting om: koopt de bronorder, dan verkoop jij; verkoopt de bronorder, dan koop jij. Handig als hedge of om een bounce op te vangen, maar het is net zo goed echt handelen en je kunt er net zo goed verlies op lijden. Test het eerst met kleine bedragen.

## Verbind met GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram-community**: [Word lid van de officiële groep](https://t.me/gtokentool)
* **Twitter (X)**: [Volg ons voor de laatste updates](https://x.com/gtokentool)
* **Officiële documentatie**: [Bekijk de GitBook-docs](https://docs.gtokentool.com/)
* **Open source**: [Ga naar de GitHub-repository](https://github.com/GTokenTool/GTokenTool-Docs/)
* **Videotutorials**: [Abonneer je op het YouTube-kanaal](https://www.youtube.com/@GTokenTool)

> Risicowaarschuwing en disclaimer
>
> GTokenTool behoudt zich het recht voor deze aankondiging op elk moment en om welke reden dan ook te wijzigen, aan te passen of in te trekken, zonder voorafgaande kennisgeving.
>
> Bovenstaande informatie is uitsluitend bedoeld als referentie. GTokenTool doet geen aanbeveling en geeft geen garantie met betrekking tot virtuele assets, producten of promoties op dit platform. De prijzen van virtuele assets schommelen sterk; beleggen en handelen in virtuele assets brengt grote risico's met zich mee. **Beleg voorzichtig.**
