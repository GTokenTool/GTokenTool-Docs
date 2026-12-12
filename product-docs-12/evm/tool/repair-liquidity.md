---
description: "Vul de gewenste totale reserve in; het contract vult alleen het verschil aan en brengt zo een V2-pool terug naar de doelwaarde."
---

# Liquiditeit repareren: een V2-pool naar de doelreserve brengen

**[Tool openen](https://www.gtokentool.com/nl/tool/liquidity?chainId=56)** <!-- tool-cta -->

Bij liquiditeit repareren vul je niet in «hoeveel erbij», maar «hoeveel de pool uiteindelijk moet hebben». Het contract leest de reserves op de keten, vult alleen het verschil «doel − huidig» aan en mint de extra LP voor de huidige wallet; is het doel kleiner dan de huidige reserve, dan draait het contract de transactie terug.

## Vereisten

1. Open de tool Liquiditeit repareren: [https://www.gtokentool.com/tool/liquidity?chainId=56](https://www.gtokentool.com/tool/liquidity?chainId=56) en zet de balk bovenin op het netwerk waar de pool staat.
2. Regel het tokenadres en controleer in welke factory de pool zit en wat de munt aan de andere kant is: bij `V2-factory` kies je PancakeSwap V2 of FistSwap, bij `Munt` kies je BNB (native munt), USDT, USD1, BUSD, U, DOGE of FIST.
3. Zorg dat je **beide kanten** van de pool (het aan te vullen deel) en gas in je wallet hebt; de native kant betaal je met `msg.value`, de tokenkant wordt vóór de transactie automatisch goedgekeurd, met een limiet die gelijk is aan dit verschil.

## Stappen

### 1. Kies factory en munt, vul het tokenadres en de doelreserve in

Kies eerst `V2-factory` en `Munt (de andere kant van de pool)` en vul dan bij «Tokenadres (ERC-20)» het adres van de andere token in de pool in. Na het invullen verschijnen onder het veld de naam, het symbool en de decimalen van de token, zodat je meteen ziet of je een verkeerd adres hebt gekopieerd.

De twee velden `Doelreserve` zijn het **uiteindelijke totaal** van de pool, niet wat je deze keer toevoegt; de regel «Huidig …» eronder toont de reserve die nu op de keten staat. Klik daarna op `Pool uitlezen en verschil berekenen`: die stap moet je opnieuw doen voordat «Berekening» met het nieuwe doel wordt bijgewerkt.

<figure><img src="../../.gitbook/assets/en-tool-fix-form.png" alt=""><figcaption><p>Kies factory en munt en vul de totale doelreserve in</p></figcaption></figure>

### 2. Controleer de berekening

«Berekening» legt het verschil vast: het adres van het handelspaar, de huidige reserve, de doelreserve, wat er deze keer moet worden aangevuld, de verwachte LP en de prijs (die verandert niet als de verhouding van het doel ongeveer gelijk is aan de huidige). Het verschil komt uit `calculateTokenAmount` op de keten; de pagina rekent het ook lokaal na en waarschuwt je om eerst te controleren en niet door te gaan als beide uitkomsten verschillen.

<figure><img src="../../.gitbook/assets/en-tool-fix-calc.png" alt=""><figcaption><p>Overzicht van huidige reserve, doelreserve en wat er deze keer bij moet</p></figcaption></figure>

### 3. Voer de reparatie uit

De kaart «Uitvoeren» toont eerst de saldo's aan beide kanten; een regel met te weinig saldo wordt rood gemarkeerd. Klik op `Liquiditeit repareren` en doorloop de stappen: eerst wordt de token aan het reparatiecontract goedgekeurd, is de andere kant ook een token dan volgt de goedkeuring van de munt, en tot slot wordt de reparatietransactie verstuurd. De native kant betaal je met `msg.value` en hoeft niet te worden goedgekeurd.

<figure><img src="../../.gitbook/assets/en-tool-fix-exec.png" alt=""><figcaption><p>Te weinig saldo wordt rood gemarkeerd, zodat je er niet pas na het klikken achter komt</p></figcaption></figure>

## Resultaat en belangrijke opmerkingen

* Na een geslaagde reparatie toont de pagina «Reparatie geslaagd» met de transactiehash en leest ze de pool automatisch opnieuw; de «Huidige reserve» is dan de nieuwe doelwaarde.
* `Verwachte LP` is een schatting; het werkelijke aantal hangt af van de afgedragen kosten, dus de transactiereceipt en je LP-saldo zijn bepalend.
* Het doel moet groter zijn dan de huidige reserve, anders draait het contract terug. Wil je alleen de pool controleren, laat het doel dan leeg en lees de pool uit; er wordt dan geen verschil berekend.
* Vul de verhouding aan beide kanten tegen dezelfde prijs in; een scheve verhouding betekent dat je zelf de prijs verschuift.
* Op ketens waar geen reparatiecontract is gedeployed, meldt de pagina «Op deze keten is geen contract voor liquiditeit repareren gedeployed»; ga naar een ondersteunde keten om verder te gaan.

## Veelgestelde vragen (FAQ)

### Q: Is de doelreserve het bedrag dat ik toevoeg?

**A:** Nee. Je vult het totaal in dat de pool na de reparatie moet hebben; de pagina berekent zelf het verschil «doel − huidig».

### Q: Verandert de reparatie de prijs in de pool?

**A:** Beide kanten worden in dezelfde verhouding aangevuld, dus de prijs blijft vrijwel gelijk; wijkt de gekozen verhouding af van de marktprijs, dan verschuif je de prijs juist zelf.

### Q: Moet ik eerst liquiditeit verwijderen en daarna opnieuw toevoegen?

**A:** Nee. Het contract vult alleen het verschil aan en mint de bijbehorende LP direct voor je, zodat de twee stappen van verwijderen en opnieuw opbouwen vervallen.

### Q: Waarom is de knop grijs?

**A:** De knop is niet klikbaar als de pool niet is uitgelezen, er geen verschil is berekend of de doelreserve kleiner is dan de huidige. Pas het doel aan en klik opnieuw op `Pool uitlezen en verschil berekenen`.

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
