---
description: "Laat geïmporteerde wallets herhaaldelijk kleine aankooporders op een pump.fun-token plaatsen, met eigen keuze voor bedrag, volgorde en interval."
---

# Pump: microtrading

**[Tool openen](https://sol.gtokentool.com/nl/pump/pumpMicroTrade)** <!-- tool-cta -->

“Microtrading” laat geïmporteerde wallets herhaaldelijk kleine aankooporders op een gekozen token plaatsen. Je stelt zelf het bedrag per aankoop, het interval, de volgorde van de wallets en of het aantal rondes beperkt is. Of je token op de homepage van Pump verschijnt, bepaalt het platform; de tool kan dat niet garanderen. Houd de pagina open zolang het loopt.

## Videotutorial

{% embed url="https://youtu.be/0AH0olcxezI" %}

## Vereisten

1. Een Solana-wallet ([Phantom-wallet installeren](../auxiliary-tutorial/phantom-wallet-installation.md)) op **Solana Mainnet**.
2. Het adres van een token dat nog op het gekozen handelsplatform verhandelbaar is (het platform staat standaard op **Pump**; in de lijst staan ook Raydium, PumpSwap, BonkFun enz.).
3. De geïmporteerde wallets waarmee je werkt; elk heeft eigen geld voor de aankopen en netwerkkosten en betaalt de servicekosten per order.
4. **Kosten (wat de pagina op dat moment toont, is bepalend)**: **0.001 SOL per order**, afgeschreven samen met die aankoop en betaald door de wallet die de order plaatst.

## Stappen

### 1. De microtradingpagina openen

Open: [https://sol.gtokentool.com/zh-CN/pump/pumpMicroTrade](https://sol.gtokentool.com/zh-CN/pump/pumpMicroTrade)

De paginatitel is “Microtrading”. Klik op **Connect** om je wallet te verbinden.

<figure><img src="../../.gitbook/assets/en-solpump-pump-micro-01-full.png" alt="Volledige microtradingpagina zonder walletverbinding"><figcaption><p>De hele pagina zonder verbinding: token, walletlijst, instellingen en een leeg uitvoerlog</p></figcaption></figure>

### 2. Het token en het handelsplatform kiezen

Vul bij “01 Token voor microtrading” het token in volgens “Kies of voer een tokenadres in” en controleer het handelsplatform (in de schermafbeelding **Pump**). In de lijst staan onder meer Raydium, Pump, PumpSwap, BonkFun, BoopFun, Moonit, Meteora en Orca. Zit het token niet meer op de bonding curve, dan kan de pagina mogelijk niet verder en moet je het platform kiezen waar het token nu staat.

<figure><img src="../../.gitbook/assets/en-solpump-pump-micro-02-token.png" alt="Leeg invoerveld voor het token en het platform"><figcaption><p>Vul het tokenadres in en controleer het handelsplatform (in het voorbeeld Pump)</p></figcaption></figure>

### 3. De wallets importeren

Klik in “02 Walletlijst” op “Wallets importeren”. De lege lijst meldt: er zijn nog geen wallets geïmporteerd, klik op “Wallets importeren” om ze toe te voegen. De tabel heeft de kolommen #, adres, SOL-saldo, aantal orders en actie. Het totalenblok toont het aantal adressen, het SOL-saldo en het GTOKENTOOL-saldo.

{% hint style="warning" %}
Plak je privésleutel niet in een chat. Na het importeren kun je met verversen de saldi controleren; is het saldo lager dan het bedrag per order plus de gereserveerde kosten, dan wordt die wallet mogelijk overgeslagen.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-solpump-pump-micro-03-wallets-empty.png" alt="Lege walletlijst voor microtrading"><figcaption><p>Importeer de wallets waarmee je werkt; zonder import is de lijst leeg</p></figcaption></figure>

### 4. De parameters instellen

Stel bij “03 Instellingen” in (de taak is dan nog niet gestart):

* **Aankoopbedrag per keer**: je kunt een bereik opgeven (het voorbeeld op de pagina is ongeveer 0.01–0.02); zijn beide gelijk, dan is het een vast bedrag. Je kunt “Willekeurig” aan- of uitzetten.
* **Interval (seconden)**
* **Volgorde van de wallets**: “Op volgorde” of “Willekeurig”
* **Netwerkkosten (gas) verhogen**: “Standaard”, “Snel” enz.
* **Aantal rondes**: uit betekent doorlopen tot je handmatig stopt; aan betekent dat je een aantal rondes opgeeft en het daarna automatisch stopt

Zonder verbinding is de knop **Connect**; na het verbinden en aanvinken van wallets start je met de knop op de pagina. De kosten staan op **0.001 SOL per order**. Wil je parameters wijzigen, stop dan eerst en start opnieuw.

<figure><img src="../../.gitbook/assets/en-solpump-pump-micro-04-settings.png" alt="Instellingen en kosten voor microtrading"><figcaption><p>Stel het aankoopbedrag per keer, het interval, de volgorde, de gas-instelling en het aantal rondes in; de kosten zijn 0.001 SOL per order</p></figcaption></figure>

### 5. Het uitvoerlog bekijken

Het “Uitvoerlog” staat op 0 zolang er niets loopt. De lege tabel meldt: elke uitvoering verschijnt hier met wallet, tijd en transactiehash. Deze tutorial laat alleen een leeg log zien en toont geen echte hashes.

<figure><img src="../../.gitbook/assets/en-solpump-pump-micro-05-log-empty.png" alt="Leeg uitvoerlog"><figcaption><p>Het uitvoerlog is leeg voordat je start; daarna zie je per order de tijd, de wallet en de hash</p></figcaption></figure>

## Resultaat en aandachtspunten

* Elke order is een echte on-chain transactie; sluit of ververs je de pagina, dan stopt de lus.
* Volgens de pagina maken vooral orders vanaf ongeveer 0.01 SOL kans om op de Pump-homepage te verschijnen, en zelfs dan is dat niet gegarandeerd.
* Mislukt er één order, dan raakt dat meestal alleen die order; de lus gaat na het interval verder. Wallets met te weinig saldo kunnen worden overgeslagen.
* Je financiert deze wallets zelf, maar on-chain kunnen ze als groep worden geanalyseerd.

## Veelgestelde vragen (FAQ)

### Q: Garandeert microtrading dat mijn token op de Pump-homepage komt?

**A:** Nee. Pump bepaalt de volgorde op de homepage. Herhaalde kleine aankopen verhogen alleen de zichtbare handelsactiviteit en zijn geen garantie voor een resultaat.

### Q: Wat kost één order echt?

**A:** 0.001 SOL servicekosten per order plus netwerk- en prioriteitskosten; de SOL die je in de aankoop stopt, wordt token in die wallet. Wat je echt kwijt bent, zijn de kosten en de slippage.

### Q: Wat gebeurt er als een wallet te weinig saldo heeft?

**A:** Volgens de gids op de pagina wordt die wallet overgeslagen als het saldo lager is dan het bedrag per order plus de gereserveerde kosten; de ronde gaat gewoon verder met de volgende.

### Q: Worden mijn privésleutels geüpload?

**A:** Volgens de uitleg op de pagina worden geïmporteerde wallets lokaal in de browser gedecodeerd en ondertekend; alleen de ondertekende transacties gaan on-chain. Maak zelf een back-up en deel je privésleutel met niemand.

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
