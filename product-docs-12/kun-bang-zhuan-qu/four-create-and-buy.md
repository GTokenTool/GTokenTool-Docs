---
description: "Maak op Four.meme een token aan en doe meteen de eerste aankoop vanaf meerdere wallets in hetzelfde blok, met logo-upload, eigen belasting en een aankoopbedrag per wallet."
---

# FOUR: token maken met gebundelde aankoop

**[Tool openen](https://www.gtokentool.com/nl/bundle)** <!-- tool-cta -->

De **Four-zone van GTokenTool** bundelt «een Four.meme-token aanmaken» en «de eerste aankoop vanaf meerdere wallets» in één bundle: het aanmaken en de aankopen van de wallets vallen zo veel mogelijk in hetzelfde blok, waardoor er minder tijd is voor frontrunning tussen aanmaken en eerste aankoop.

Je hebt voor dit proces **geen browserwallet nodig**: betalen en aanmaken gebeurt met de wallets die je op de pagina importeert of genereert, en de privésleutel wordt alleen lokaal gebruikt om te ondertekenen.

## Videotutorial

{% embed url="https://youtu.be/Z6dwlMSAwb0?si=6PkKVAq0GoyS4xI9" %}

## Vereisten

1. Een computer of een telefoon.
2. Een BSC-wallet ([MetaMask installeren](../fu-zhu-xin-xi/metamask-installation.md)).
3. Meerdere **gloednieuwe** walletadressen: minstens 1 (die maakt aan en betaalt); wil je met meer wallets aan de eerste aankoop meedoen, houd dan meer wallets klaar.
4. Genoeg BNB op de eerste wallet: servicekosten + aanmaakkosten + gas; de andere wallets houden elk ongeveer 0.001 BNB aan gas vrij.
5. Het aankoopbedrag per wallet (BNB of de gekozen basisvaluta).

{% hint style="info" %}
De tokennamen, adressen en saldo's in de schermafbeeldingen zijn alleen bedoeld als voorbeeld. Gebruik bij het uitvoeren je eigen token en wallets.
{% endhint %}

## Stappen

### 1. Open de Four-zone en controleer het netwerk

Ga naar `https://www.gtokentool.com/bundle` en controleer of het netwerk rechtsboven **BNB Chain** is.

De Four-zone werkt alleen op het BNB Chain-mainnet; zie je boven aan de pagina de melding «alleen BNB Chain», schakel dan eerst van netwerk.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-01.png" alt=""><figcaption><p>Four-zone: een Four.meme-token aanmaken en met meerdere wallets in hetzelfde blok de eerste aankoop doen</p></figcaption></figure>

### 2. Tokeninformatie invullen en logo uploaden

Vul bij «Tokeninformatie» in:

* **Logo-URL**: plak de link naar de afbeelding op `static.four.meme` die je na het uploaden op Four.meme hebt gekregen, zie [Logo uploaden voor FOUR.MEME](fourmeme-upload-logo.md). JPG / PNG / GIF / SVG worden ondersteund; houd de afbeelding bij voorkeur onder 1 MB.
* **Tokennaam**: bijvoorbeeld `Four-zone demotoken`.
* **Tokensymbool**: bijvoorbeeld `FOURDEMO`.
* **Beschrijving**: één zin die het token omschrijft.
* **Website / X / Telegram**: optioneel; wat je invult, gaat mee in de aanmaakparameters.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-02.png" alt=""><figcaption><p>Tokeninformatie invullen, logo uploaden; sociale links zijn optioneel</p></figcaption></figure>

### 3. Basisvaluta kiezen

«Basisvaluta» staat standaard op **BNB**, dus je koopt direct met BNB. Je kunt ook USDT, USD1, BUSD, U, DOGE of FIST uit de lijst kiezen, of direct een tokencontractadres plakken.

Rechts zie je het totale inzamelbedrag, het bedrag van de eerste staffel en de prijstrap van deze pool; die parameters verschillen per basisvaluta, dus de pagina is leidend.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-03.png" alt=""><figcaption><p>Basisvaluta kiezen; rechts staan het totale inzamelbedrag en de prijstrap</p></figcaption></figure>

### 4. Belasting instellen (optioneel)

Zonder belasting is het een standaardtokens en worden aankoop en verkoop niet belast. Wil je belasting heffen, vink dan «Belasting inschakelen» aan en vul in:

* **Aankoopbelasting / verkoopbelasting**: 1%–10%.
* **Bestemming van de belasting**: wallet (marketing/donatie), burnen, dividend en terugvloeien (liquiditeit toevoegen); **de vier samen moeten precies 100% zijn**.
* **Ontvangstadres voor het walletdeel**: verplicht zodra het walletdeel niet 0 is.
* **Minimale holding voor dividend**: alleen boven dit aantal ontvang je dividend, minimaal 10000 stuks.

De pagina toont live «Huidig totaal x%»; je kunt pas versturen als dat 100% is.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-04.png" alt=""><figcaption><p>Met belasting moeten de vier delen samen precies 100% zijn</p></figcaption></figure>

### 5. Wallets importeren of genereren

Klik bij «Bulkwallets» op «Wallet genereren» of «Wallet importeren»:

* **Wallet genereren**: vul een aantal in en klik op «Genereren»; de wallets worden versleuteld in je browser bewaard. Exporteer meteen daarna de privésleutels als back-up.
* **Wallet importeren**: plak per regel één privésleutel.

Let op:

* gebruik voor alle wallets **gloednieuwe adressen**;
* de eerste wallet maakt aan en betaalt alle servicekosten, dus daar moet genoeg op staan;
* houd per wallet ongeveer 0.001 BNB aan gas voor de aankoop vrij;
* de privésleutel wordt alleen lokaal gebruikt om te ondertekenen; die wordt niet geüpload en niet opgeslagen. Wissel de wallets na gebruik.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-05a.png" alt=""><figcaption><p>Walletbeheer: privésleutels importeren of direct nieuwe wallets genereren</p></figcaption></figure>

### 6. Het aankoopbedrag per wallet instellen

Vul rij voor rij in de kolom «Aankoopbedrag (BNB)». Zijn de bedragen gelijk, gebruik dan «Gelijk aankoopbedrag» + «Toepassen op alles»; wil je met het volledige saldo kopen, klik dan in die regel op «Max».

De pagina telt het «Totale aankoopbedrag» en de servicekosten op. Met drie wallets worden er **5 transacties** verstuurd: aanmaken + servicekosten + 3 aankopen.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-05.png" alt=""><figcaption><p>Drie wallets genereren en per rij het aankoopbedrag invullen</p></figcaption></figure>

### 7. Op «Aanmaken en eerste aankoop» klikken

Controleer de servicekosten en het totale aankoopbedrag en klik op «Aanmaken en eerste aankoop». De pagina doet achtereenvolgens:

1. inloggen met een handtekening bij de Four-API;
2. het logo uploaden (als je een lokaal bestand hebt gekozen);
3. de aanmaakparameters voorbereiden;
4. het tokenadres berekenen dat deze aanmaak oplevert;
5. de hele bundle simuleren: zakt er één transactie, dan stopt het en kost het niets;
6. lokaal ondertekenen en de transacties versturen.

Na succes zie je hieronder het **tokencontractadres** van deze aanmaak. Je kunt het kopiëren of op «Naar de marktkapitalisatie-bot» klikken om met dit adres verder te werken.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-06.png" alt=""><figcaption><p>Controleer servicekosten en totale aankoop en klik op aanmaken en eerste aankoop</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bz-four-create-created.png" alt=""><figcaption><p>Aangemaakt: het tokenadres en de afgeronde stappen worden getoond</p></figcaption></figure>

## Resultaat en belangrijke opmerkingen

* Aanmaken, servicekosten en de eerste aankopen van de wallets vallen zo veel mogelijk in hetzelfde blok; meestal is de bevestiging binnen 1–2 minuten rond, maar een bodemprijs wordt niet gegarandeerd.
* De servicekosten lopen in staffels per adres: ≤10 adressen 0.03 BNB per adres, >10 adressen 0.005 BNB per adres, betaald door de eerste wallet; aanmaakkosten, aankoopbedragen en de gas per wallet komen daar nog bij.
* Zakt er één transactie in de simulatie, dan stopt het en kost het niets; bewaar na succes het tokencontractadres dat de pagina toont.
* Bij een token met belasting moeten de vier delen samen precies 100% zijn; dat is na het aanmaken moeilijk te wijzigen, dus controleer het voor je verstuurt.
* De privésleutel wordt alleen lokaal gebruikt om te ondertekenen; gebruik gloednieuwe wallets en wissel die na het aanmaken.

## Veelgestelde vragen (FAQ)

### Q: Wat kost deze functie?

**A:** Staffelprijs: tot en met 10 adressen **0.03 BNB per adres**, daarboven alles **0.005 BNB per adres**, betaald door de eerste wallet. Aanmaakkosten, aankoopbedragen en de gas per wallet komen daar nog bij.

### Q: Hoeveel BNB heb ik nodig?

**A:** De eerste wallet moet «alle servicekosten + aanmaakkosten + het eigen aankoopbedrag + gas» dekken; elke andere wallet heeft «aankoopbedrag + ongeveer 0.001 BNB gas» nodig. Op de pagina kun je «Totale servicekosten» en «Totale aankoop» direct controleren.

### Q: Waarom krijg ik «simulatie mislukt»?

**A:** Meestal heeft een wallet te weinig BNB, is het saldo van de basisvaluta te laag of is de belastingverdeling niet precies 100%. De pagina geeft aan welke transactie niet doorkwam; vul aan en probeer opnieuw, tijdens de simulatie kost het niets.

### Q: Waar zie ik het token na het aanmaken?

**A:** De pagina toont het tokencontractadres; dat kun je op Four.meme of in een block explorer openen. Zodra de bonding curve op Four.meme 100% bereikt, verhuist het token naar PancakeSwap; de exacte regels staan bij Four.meme zelf.

### Q: Standaardtokens of token met belasting?

**A:** Is transactiebelasting niet nodig, laat «Belasting inschakelen» dan uit; zet het pas aan als je marketing, dividend, burnen of terugvloeien wilt. De vier delen van de belasting moeten samen 100% zijn.

### Q: Is de privésleutel veilig?

**A:** De privésleutel wordt alleen lokaal in de browser gebruikt om te ondertekenen en gaat niet naar de server. Gebruik een aparte, nieuwe wallet, wissel die na het aanmaken en werk niet met een wallet waar je langdurig bezittingen bewaart.

## Volg GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram-community**: [Word lid van de officiële groep](https://t.me/gtokentool)
* **Twitter (X)**: [Volg ons voor het laatste nieuws](https://x.com/gtokentool)
* **Officiële documentatie**: [Bekijk de Gitbook-documentatie](https://docs.gtokentool.com/)
* **Open source**: [Bezoek de GitHub-repository](https://github.com/GTokenTool/GTokenTool-Docs)
* **Videotutorials**: [Abonneer je op het YouTube-kanaal](https://www.youtube.com/@GTokenTool)

> Risicowaarschuwing en disclaimer
>
> GTokenTool behoudt zich het recht voor deze aankondiging op elk moment, naar eigen goeddunken en om welke reden dan ook te wijzigen of in te trekken, zonder voorafgaande kennisgeving.
>
> Bovenstaande informatie is uitsluitend bedoeld als algemene informatie. GTokenTool doet geen aanbeveling of garantie met betrekking tot virtuele activa, producten of acties op dit platform. De prijzen van virtuele activa schommelen sterk en het verhandelen ervan brengt grote risico's met zich mee. **Investeer verstandig.**
