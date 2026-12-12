---
description: "Stuur startkapitaal in batches via meerdere tussenwallets met willekeurige bedragen en tussenpozen, zodat directe overboekingen niet aan elkaar te koppelen zijn."
---

# Anoniem overboeken

**[Tool openen](https://www.gtokentool.com/nl/wallet/distribute?chainId=56)** <!-- tool-cta -->

Anoniem overboeken stuurt startkapitaal van één gefinancierd adres naar een reeks nieuwe wallets, maar niet rechtstreeks van dat ene adres naar elke wallet. Het geld gaat via een aantal tussenadressen, met willekeurige bedragen en tijdsintervallen en per adres een eigen transactie, zodat niet meteen zichtbaar is dat alles bij elkaar hoort.

Drie stappen: tussenwallets maken → geld sturen → voortgang volgen.

## Vereisten

1. De pagina met de EVM wallet-tool: [https://www.gtokentool.com/wallet/distribute?chainId=56](https://www.gtokentool.com/wallet/distribute?chainId=56).
2. De privésleutel van de wallet waar het geld vandaan komt, met genoeg BNB voor het over te maken bedrag, de servicekosten en de gas van elke stap.
3. De adressen die het startkapitaal moeten ontvangen.
4. Het aantal tussenstappen: meestal 1–5. Bij grote bedragen of als je het zekerder wilt spelen kun je er meer invullen, maar elke extra stap kost extra gas en wachttijd.

## Stappen

### 1. Maak de tussenwallets aan

Vul in STAP 01 het aantal tussenwallets in en klik op «1 tussenwallet maken» of genereer er meteen het gewenste aantal. De tussenwallets worden lokaal aangemaakt; je hoeft ze niet apart voor te bereiden.

<figure><img src="../../.gitbook/assets/wallet-distribute-step1.png" alt=""><figcaption><p>STAP 01: vul het aantal tussenwallets in en maak ze aan</p></figcaption></figure>

Daarna toont de pagina de herstelzin. Controleer dat je die offline hebt opgeslagen, vink «Ik heb de herstelzin opgeslagen» aan en ga verder.

<figure><img src="../../.gitbook/assets/wallet-distribute-generated.png" alt=""><figcaption><p>Sla de herstelzin op nadat de tussenwallets zijn gemaakt</p></figcaption></figure>

### 2. Stuur het geld

Ga naar STAP 02 en vul in:

* **Privésleutel van de bronwallet**: het adres dat het geld nu aanhoudt.
* **Over te maken bedrag**: hoeveel er uit deze wallet vertrekt; met «Alles overmaken» wordt de wallet leeggemaakt.
* **Ontvangstadres**: de wallet of het stortingsadres van de beurs die het geld uiteindelijk ontvangt.

De pagina toont de gas voor de tussenstappen, de servicekosten, de gas van de bronwallet en het verwachte bedrag dat aankomt.

<figure><img src="../../.gitbook/assets/wallet-distribute-step2.png" alt=""><figcaption><p>STAP 02: vul bronwallet, bedrag en ontvangstadres in</p></figcaption></figure>

### 3. Volg de voortgang

Klik op «Geld versturen» en bevestig elke transactie zoals de pagina aangeeft. In STAP 03 zie je per stap de voortgang en de status van de transacties.

## Resultaat en belangrijke opmerkingen

* Elke extra tussenstap kost 0.0001 BNB; de gas per stap komt daar bovenop. Op andere ketens is dat 0.0001 van de native munt.
* Meer tussenstappen maken het lastiger om alles aan elkaar te koppelen, maar het duurt langer en kost meer; meestal is 1–5 genoeg.
* Het vermindert alleen de link die een directe overboeking oplevert; op de keten bestaat geen absolute anonimiteit. Patronen in timing en bedragen kunnen nog steeds worden geanalyseerd.
* Bewaar de herstelzin van de tussenwallets offline. Raak je hem kwijt, dan kun je een onderbroken proces mogelijk niet afmaken en kan het geld op een tussenadres blijven staan.

## Veelgestelde vragen (FAQ)

### Q: Is het volledig ontraceerbaar?

**A:** Nee. Het haalt de meest voor de hand liggende link tussen directe overboekingen weg, maar on-chain analyse kan nog steeds andere kenmerken gebruiken om transacties te clusteren.

### Q: Hoeveel lagen tussenwallets heb ik nodig?

**A:** Standaard is één laag genoeg: het geld komt eerst bij een tussenwallet en wordt van daaruit verder verdeeld. Meer lagen duren langer en kosten meer.

### Q: Hoe worden de kosten berekend?

**A:** 0.0001 BNB per extra tussenadres, plus de gas per stap. Op andere ketens 0.0001 van de native munt.

### Q: Wat als ik de herstelzin kwijt ben?

**A:** Na een onderbreking kun je mogelijk niet verder en kan het geld op een tussenadres blijven staan. Sla de herstelzin direct op en laat hem niet alleen in je browser staan.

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
