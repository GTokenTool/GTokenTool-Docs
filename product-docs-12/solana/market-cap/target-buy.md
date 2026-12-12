---
description: "Koop tokens direct in opgegeven walletadressen; de tokens komen niet eerst in de financieringswallet terecht."
---

# Gericht kopen

**[Tool openen](https://sol.gtokentool.com/nl/airdropSection/buyToDesignatedAddress)** <!-- tool-cta -->

Met gericht kopen koop je tokens direct in de walletadressen die je invult, één per regel; de tokens komen niet eerst in de financieringswallet terecht. Je kunt betalen met SOL, USDC of USDT en kiezen zelf de handelslocatie. Per aankoop geldt **0.001 SOL** servicekosten, die in die aankooptansactie worden meegerekend. Nadat elk adres in de lijst één poging heeft gehad, stopt de taak automatisch.

## Vereisten

1. Een computer of telefoon met een Solana-wallet ([Phantom-wallet installeren](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. Het adres van de token die je wilt kopen en de walletadressen die de tokens ontvangen (één per regel).
3. Een financieringswallet. Op deze pagina importeer je die onder «Financieringswallet» met een «privésleutel»; er is geen knop «Lokaal importeren». Stuur je privésleutel nooit naar iemand en laat hem niet zien in chats of screenshots. Dit artikel toont nooit een ingevuld privésleutelveld.
4. Voldoende betaaltoken in de financieringswallet (standaard SOL bij het openen van de pagina, of USDC of USDT) en voldoende SOL voor de servicekosten van 0.001 SOL, de netwerkkosten en de huur voor het aanmaken van een tokenaccount wanneer het ontvangende adres er nog geen heeft.
5. Het oude adres `https://sol.gtokentool.com/zh-CN/airdropSection/buyToDesignatedAddress` verwijst door naar de huidige ingang.

## Stappen

### 1. Open de pagina gericht kopen en controleer het netwerk

Open de pagina gericht kopen: [https://sol.gtokentool.com/zh-CN/market/buyToDesignatedAddress](https://sol.gtokentool.com/zh-CN/market/buyToDesignatedAddress)

Klik rechtsboven op **Connect** om je wallet te verbinden en controleer dat het netwerk **Solana Mainnet** is en de taal Chinees. Alle screenshots in dit artikel tonen de lege staat zonder verbonden wallet.

<figure><img src="../../.gitbook/assets/en-solal-tb-enter.png" alt="Pagina gericht kopen met rechtsboven Connect en Solana Mainnet"><figcaption><p>Open de pagina gericht kopen, verbind je wallet en controleer dat het netwerk Solana Mainnet is</p></figcaption></figure>

### 2. Vul «Te kopen token» in en kies de betaaltoken en de DEX

Vul in «01 Te kopen token» bij het veld «Te kopen token» het tokenadres in; de placeholder is «Voer een tokenadres in».

Als betaaltoken kun je kiezen uit: SOL (native, standaard bij het openen van de pagina), USDC (stablecoin) en USDT (stablecoin).

«DEX-keuze» staat bij het openen van de pagina standaard op Raydium CLMM. Het dropdownmenu heeft 10 opties, in deze volgorde: Raydium AMM, Raydium CPMM, Raydium CLMM, Bonk, Pump-officiële site, PumpFun Swap, BoopFun, Moonit, Meteora (Believe), Orca. De uitleg op de pagina schrijft soms Pump.fun of Boop.fun; in de stappen houden we de menulabels aan. Heb je een DEX gekozen, dan toont «Huidige handelsroute» de route van je betaaltoken naar de «doeltoken», met het bijbehorende locatie-label.

De uitleg op de pagina vermeldt dat de slippage vast op 10% (1000 bps) staat. Er is op deze pagina geen invoerveld om de slippage te wijzigen.

<figure><img src="../../.gitbook/assets/en-solal-tb-pay-dex-top.png" alt="Betaaltoken en DEX-keuze, eerste deel van het dropdownmenu"><figcaption><p>Betaaltoken staat standaard op SOL; DEX-keuze standaard op Raydium CLMM. Het eerste deel van het menu bevat Raydium AMM, Raydium CPMM, Raydium CLMM, Bonk en Pump-officiële site</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solal-tb-pay-dex-bottom.png" alt="Tweede deel van het DEX-dropdownmenu"><figcaption><p>Het tweede deel bevat PumpFun Swap, BoopFun, Moonit, Meteora (Believe) en Orca</p></figcaption></figure>

### 3. Importeer de financieringswallet

In «02 Financieringswallet» heet het veld «Privésleutel»; zolang er niets is geïmporteerd staat het label «Nog niet geïmporteerd» en is de placeholder «Voer een privésleutel in Base58-formaat in». De knop «Wallet lezen» rechts is niet beschikbaar zolang er niets is geïmporteerd. Na een geslaagde import zie je het walletadres, het SOL-saldo en het TOKEN-saldo.

Vul je privésleutel alleen op de officiële pagina in en stuur hem nooit naar iemand. De screenshots in dit artikel blijven in de niet-geïmporteerde staat en tonen nooit een ingevuld privésleutelveld.

Alle kosten komen uit de financieringswallet: de servicekosten van 0.001 SOL per aankoop, de netwerkkosten en de huur wanneer het ontvangende adres nog geen tokenaccount heeft.

<figure><img src="../../.gitbook/assets/en-solal-tb-funding-wallet.png" alt="Financieringswallet: privésleutel, nog niet geïmporteerd, wallet lezen"><figcaption><p>De financieringswallet importeer je met een «privésleutel». Zolang er niets is geïmporteerd, staat er «Nog niet geïmporteerd» en is «Wallet lezen» niet beschikbaar</p></figcaption></figure>

### 4. Vul de walletadressen in die de tokens moeten ontvangen

Vul in «03 Aankoopparameters» bij «Walletadressen die de tokens ontvangen» de ontvangstadressen in; de placeholder is «Eén walletadres per regel». Daaronder staat «Eén walletadres per regel · aantal adressen na ontdubbeling», in de lege staat 0.

<figure><img src="../../.gitbook/assets/en-solal-tb-receivers.png" alt="Walletadressen die de tokens ontvangen, lege staat"><figcaption><p>Vul per regel één ontvangstadres in; daaronder zie je het aantal adressen na ontdubbeling</p></figcaption></figure>

### 5. Stel het aankoopbedrag in

Standaard staat «Aankoopbedrag · willekeurig» uit en is het enige veld «Aankoopbedrag» 0.00001 SOL (een vaste waarde). Pas dat bedrag aan je werkelijke behoefte aan en houd de standaardwaarde niet aan, tenzij je echt zo weinig wilt kopen.

<figure><img src="../../.gitbook/assets/en-solal-tb-amount-default.png" alt="Standaard vast aankoopbedrag 0.00001 SOL"><figcaption><p>«Aankoopbedrag · willekeurig» staat standaard uit; «Aankoopbedrag» is 0.00001 SOL</p></figcaption></figure>

Wil je een willekeurig bedrag, zet dan «Aankoopbedrag · willekeurig» aan en vul «Minimum» en «Maximum» in. De uitleg op de pagina vermeldt dat het willekeurige bedrag maar één keer wordt getrokken: elk adres in deze ronde gebruikt hetzelfde getal. Wil je een exact aantal, gebruik dan een vast bedrag.

<figure><img src="../../.gitbook/assets/en-solal-tb-amount-random.png" alt="Minimum en maximum na het aanzetten van Aankoopbedrag · willekeurig"><figcaption><p>Na het aanzetten van «Aankoopbedrag · willekeurig» vul je minimum en maximum in</p></figcaption></figure>

### 6. Klik op «Start» en bekijk het uitvoeringslog

In «04 Uitvoeringsparameters» staat de knop in rust op «Start», met rechts «Kosten 0.001 SOL». De kolommen van het «Uitvoeringslog» zijn: #, tijd, walletadres, HASH. Is de lijst leeg, dan staat er: «Elke uitvoering verschijnt hier met wallet, tijd en transactiehash.»

Na een klik op «Start» worden de adressen één voor één in volgorde gekocht. Na het laatste adres stopt de taak automatisch; volgens de uitleg op de pagina kun je ook tussentijds stoppen. Mislukt een regel, dan komt dat in het log en gaat de taak verder met het volgende adres. Laat de pagina open staan tot de taak klaar is. Dit artikel bevat geen screenshot van een resultaat.

<figure><img src="../../.gitbook/assets/en-solal-tb-execution.png" alt="Uitvoeringsparameters: Start, kosten 0.001 SOL, leeg uitvoeringslog"><figcaption><p>Klik op «Start». De kosten zijn 0.001 SOL; in de lege staat toont het uitvoeringslog een toelichting</p></figcaption></figure>

## Resultaat en belangrijke opmerkingen

* De tokens worden direct gekocht in de ontvangstadressen die je opgeeft; ze gaan niet eerst naar de financieringswallet en weer terug.
* Per aankoop geldt **0.001 SOL** servicekosten, meegerekend in die aankooptansactie; daarnaast betaal je Solana-netwerkkosten. Heeft het ontvangende adres nog geen tokenaccount, dan betaalt de financieringswallet ook de huur voor het aanmaken daarvan.
* De slippage staat vast op 10% (1000 bps) en is op deze pagina niet aan te passen.
* Stuur de privésleutel van de financieringswallet nooit naar iemand en laat hem niet zien in screenshots.
* Laat de pagina open staan zolang de taak loopt. Elke transactie is een echte on-chain transactie.

## Veelgestelde vragen

### Q: Wat kost gericht kopen?

**A:** Per aankoop geldt **0.001 SOL** servicekosten, meegerekend in die aankooptansactie. Daarnaast betaal je Solana-netwerkkosten; heeft het ontvangende adres nog geen tokenaccount, dan betaalt de financieringswallet de huur voor het aanmaken daarvan.

### Q: Met welke tokens kan ik betalen, en welke DEX'en worden ondersteund?

**A:** De betaaltoken is SOL, USDC of USDT, standaard SOL bij het openen van de pagina. De menulabels van de DEX-keuze zijn: Raydium AMM, Raydium CPMM, Raydium CLMM (standaard), Bonk, Pump-officiële site, PumpFun Swap, BoopFun, Moonit, Meteora (Believe) en Orca. De slippage staat vast op 10%.

### Q: Is er een knop «Lokaal importeren» op de pagina?

**A:** Nee. In het blok financieringswallet zie je «Privésleutel», het label «Nog niet geïmporteerd», de placeholder «Voer een privésleutel in Base58-formaat in» en de knop «Wallet lezen», die niet beschikbaar is zolang er niets is geïmporteerd.

### Q: Krijgt elk adres een ander bedrag als ik willekeurige bedragen aanzet?

**A:** Nee. Het bereik wordt vóór de eerste aankoop één keer getrokken en elk adres in deze ronde gebruikt dat getal. Wil je een exact aantal, gebruik dan een vast bedrag.

### Q: Wat gebeurt er als één adres mislukt?

**A:** Die regel wordt in het log als mislukt gemarkeerd en de taak gaat verder met het volgende adres. De ronde eindigt pas na het laatste adres of wanneer je tussentijds stopt.

### Q: Wordt de privésleutel van de financieringswallet geüpload?

**A:** Vul hem alleen op de officiële pagina in. Stuur je privésleutel nooit naar iemand. Dit artikel toont nooit een ingevuld privésleutelveld.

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
