---
description: "Maak op Flap een token aan en doe meteen de eerste aankoop vanaf meerdere wallets in hetzelfde blok, met alleen de internemarkt of direct naar de externemarkt, standaard- of belastingtoken, kluis en vanity-adres."
---

# Flap: token maken met gebundelde aankoop

**[Tool openen](https://www.gtokentool.com/nl/flap)** <!-- tool-cta -->

De **Flap-internemarkt van GTokenTool** bundelt «een Flap-token aanmaken» en «aankopen op de internemarkt vanaf meerdere wallets» in één bundle, zodat aanmaken en aankopen zo veel mogelijk in hetzelfde blok vallen. De pagina biedt twee uitgiftemodi:

* **Alleen de internemarkt bundelen**: aanmaken en aankopen op de internemarkt in hetzelfde blok, zonder overgang naar de externemarkt;
* **Aanmaken en direct naar de externemarkt**: na het volkopen van de internemarkt volgt meteen de eerste aankoop op PancakeSwap (minimaal 3 wallets nodig).

Je hebt voor dit proces **geen browserwallet nodig**: betalen en aanmaken gebeuren met de wallets die je op de pagina importeert of genereert, en de privésleutel wordt alleen lokaal gebruikt om te ondertekenen.

## Videotutorial

{% embed url="https://youtu.be/_ojrVjQIZ9g" %}

## Vereisten

1. Een computer of een telefoon.
2. Een BSC-wallet ([MetaMask installeren](../fu-zhu-xin-xi/metamask-installation.md)).
3. Meerdere **gloednieuwe** walletadressen: de eerste maakt aan en betaalt; voor alleen de internemarkt heb je er minstens 1 nodig, voor aanmaken en direct naar de externemarkt minstens 3 (1 voor aanmaken, 1 voor de internemarkt, 1 voor de externemarkt).
4. Genoeg BNB op de eerste wallet: servicekosten + aanmaakkosten + gas; de andere wallets houden elk ongeveer 0.001 BNB aan gas vrij.
5. Het aankoopbedrag per wallet.

{% hint style="info" %}
De tokennamen, adressen en saldo's in de schermafbeeldingen zijn alleen bedoeld als voorbeeld. Gebruik bij het uitvoeren je eigen token en wallets.
{% endhint %}

## Stappen

### 1. Open de Flap-internemarkt en kies de uitgiftemodus

Ga naar `https://www.gtokentool.com/flap` en controleer of het netwerk rechtsboven **BNB Chain** is.

Kies bij «Uitgiftemodus»:

* **Alleen de internemarkt bundelen**: alleen aanmaken + aankopen op de internemarkt, zonder overgang naar de externemarkt;
* **Aanmaken en direct naar de externemarkt**: na het volkopen van de internemarkt volgt de eerste aankoop op PancakeSwap; je hebt dan minstens 3 wallets nodig (1 voor aanmaken, 1 voor de internemarkt, 1 voor de externemarkt).

<figure><img src="../.gitbook/assets/en-bz-flap-page-top.png" alt=""><figcaption><p>Flap-internemarkt: controleer eerst het netwerk en kies dan de uitgiftemodus</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bz-flap-launch-mode.png" alt=""><figcaption><p>Uitgiftemodus: alleen de internemarkt bundelen / aanmaken en direct naar de externemarkt</p></figcaption></figure>

### 2. Wallets klaarzetten

Klik bij «Bulkwallets» op «Wallet genereren» of «Wallet importeren»:

* **Wallet genereren**: vul een aantal in en klik op «Genereren»; de wallets worden versleuteld in je browser bewaard. Exporteer meteen daarna de privésleutels als back-up.
* **Wallet importeren**: plak per regel één privésleutel.

De eerste wallet maakt aan en betaalt alle servicekosten; elke wallet houdt ongeveer 0.001 BNB aan gas vrij. Klik op «Volgende» als alles klaarstaat.

<figure><img src="../.gitbook/assets/en-bz-flap-wallets-step.png" alt=""><figcaption><p>01 Wallets klaarzetten: genereren of importeren; de eerste maakt aan en betaalt</p></figcaption></figure>

### 3. Tokeninformatie invullen

Vul bij «Tokeninformatie» in:

* **Logo-/media-URL**: upload een afbeelding of plak een link; JPG / PNG / GIF / SVG enz. worden ondersteund, bij voorkeur niet groter dan 1 MB.
* **Tokennaam / tokensymbool / beschrijving**.
* **Basisvaluta**: standaard BNB (de native coin); je kunt ook een van de gangbare munten of aandelentokens uit de lijst kiezen, of direct een tokencontractadres plakken.
* **Website / X / Telegram**: optioneel.

Als alles is ingevuld, wordt «Volgende» klikbaar; ontbreekt er een afbeelding of naam, dan meldt de wizard bovenaan wat er nog mist.

<figure><img src="../.gitbook/assets/en-bz-flap-token-details.png" alt=""><figcaption><p>02 Token invullen: logo, naam, symbool, beschrijving, basisvaluta en sociale links</p></figcaption></figure>

### 4. Belasting instellen (optioneel)

Is transactiebelasting niet nodig, dan kun je dit overslaan. Wil je belasting heffen, vink dan «Belasting inschakelen» aan en vul in:

* **Aankoopbelasting / verkoopbelasting**: 1%–10%;
* **Beschermingsperiode tegen «mine, withdraw, sell»**: 0–365 dagen, 0 betekent uit;
* **Belastingverdeling**: walletdeel, burnen, dividend en liquiditeit; **de vier samen moeten precies 100% zijn**;
* **Ontvangstadres**: verplicht zodra het walletdeel niet 0 is;
* **Minimale holding voor dividend**: standaard 10000 stuks;
* **Dividendvaluta**: de inzamelvaluta, dit token zelf of een eigen token.

De pagina toont live «Huidig totaal x%»; je kunt pas verder als dat 100% is.

<figure><img src="../.gitbook/assets/en-bz-flap-tax-allocation.png" alt=""><figcaption><p>De vier delen van de belasting moeten samen precies 100% zijn</p></figcaption></figure>

### 5. Kluis inschakelen (optioneel)

Wil je de belasting volgens de regels van een kluis (vault) configureren, vink dan onder «Meer instellingen» de optie «Kluis inschakelen» aan. Een kluis vereist dat de belasting aan staat en dat BNB de basisvaluta is.

Volgorde: kies de kluisfabriek (of plak een adres) → klik op «Kluisparameters uitlezen» → vul de velden in die de kluis vraagt → ga verder met de volgende stap. Heb je geen kluis nodig, laat de optie dan uit.

<figure><img src="../.gitbook/assets/en-bz-flap-vault.png" alt=""><figcaption><p>De kluis (Vault) is optioneel en vereist dat de belasting aan staat en BNB de basisvaluta is</p></figcaption></figure>

### 6. De aankopen instellen

Bij «Aankopen instellen» verdeelt de pagina de wallets in een groep voor de internemarkt en een groep voor de externemarkt (kies je «alleen de internemarkt bundelen», dan is er alleen de eerste groep):

* elke deelnemende wallet krijgt een **aankoopbedrag groter dan 0**;
* zijn de bedragen gelijk, gebruik dan «Gelijk aankoopbedrag» + «Toepassen op alles»;
* wil je met het volledige saldo kopen, klik dan op «Alles maximaal op saldo»;
* standaardtokens hebben een **limiet per wallet (ongeveer 2% van het totaal)**; wil je de internemarkt in één keer volkopen, dan meldt de pagina hoeveel wallets er nog ontbreken en kun je die automatisch laten genereren;
* tokens met belasting hebben geen limiet per wallet; daar koopt de laatste transactie de internemarkt vol.

De eerste wallet maakt aan en betaalt alle servicekosten en kan ook meedoen aan de aankopen; de overige wallets worden verdeeld over de internemarkt en de externemarkt.

<figure><img src="../.gitbook/assets/en-bz-flap-buy-settings.png" alt=""><figcaption><p>03 Aankopen instellen: vul per rij het aankoopbedrag in; de pagina telt de kosten op</p></figcaption></figure>

### 7. Controleren en aanmaken

Bij «Controleren en aanmaken» klik je eerst op **Configuratie controleren**:

* de controle genereert het vanity-adres voor deze aanmaak (achtervoegsel 7777 voor belastingtokens, 8888 voor standaardtokens; de tool graaft dat automatisch);
* elke transactie van de bundle wordt gesimuleerd; **een geslaagde controle verstuurt geen transacties en kost niets**;
* pas na een geslaagde controle wordt «Aanmaken bevestigen» klikbaar.

Na een klik op **Aanmaken bevestigen** ondertekent de pagina lokaal en verstuurt: servicekosten, aanmaken van het token en de aankopen van de wallets gaan samen in de bundle. Na succes zie je «x transacties verstuurd» en het tokencontractadres van deze aanmaak.

<figure><img src="../.gitbook/assets/en-bz-flap-review-create.png" alt=""><figcaption><p>04 Controleren en aanmaken: eerst de configuratie controleren, dan het aanmaken bevestigen</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bz-flap-check-passed.png" alt=""><figcaption><p>Controle geslaagd: er zijn geen transacties verstuurd en er is niets afgeschreven</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bz-flap-created.png" alt=""><figcaption><p>Aangemaakt: het tokenadres en de afgeronde stappen worden getoond</p></figcaption></figure>

## Resultaat en belangrijke opmerkingen

* «Alleen de internemarkt bundelen» doet alleen aanmaken + aankopen op de internemarkt; «aanmaken en direct naar de externemarkt» gaat daarna verder met de eerste aankoop op PancakeSwap en vraagt minstens 3 wallets.
* Een standaardtokens heeft een limiet van ongeveer 2% van het totaal per wallet; om de internemarkt vol te kopen zijn meerdere wallets nodig. Tokens met belasting hebben die limiet niet.
* Het vanity-achtervoegsel genereert de tool zelf: 7777 voor belastingtokens, 8888 voor standaardtokens. De controle berekent en simuleert alleen; er worden geen transacties verstuurd en niets afgeschreven.
* De servicekosten zijn ≤10 adressen 0.03 BNB per adres, >10 adressen 0.005 BNB per adres, betaald door de eerste wallet; gas en de aankoopbedragen per wallet komen daar nog bij.
* De privésleutel wordt alleen lokaal gebruikt om te ondertekenen; gebruik gloednieuwe wallets en wissel die na het aanmaken.

## Veelgestelde vragen (FAQ)

### Q: Welke van de twee uitgiftemodi kies ik?

**A:** Wil je alleen op de internemarkt aanmaken en de eerste aankoop doen, kies dan «alleen de internemarkt bundelen». Wil je dat het token na het volkopen van de internemarkt meteen een eerste aankoop op PancakeSwap krijgt, kies dan «aanmaken en direct naar de externemarkt» en houd minstens 3 wallets klaar.

### Q: Waarom meldt de pagina bij een standaardtokens dat er wallets ontbreken?

**A:** Een standaardtokens heeft per wallet een limiet van ongeveer 2% van het totaal. Om de internemarkt in één keer vol te kopen zijn genoeg wallets nodig om het bedrag te verdelen; de pagina meldt hoeveel er nog ontbreken en kan die automatisch genereren. Tokens met belasting hebben deze limiet per wallet niet.

### Q: Wat kost deze functie?

**A:** Staffelprijs: tot en met 10 adressen **0.03 BNB per adres**, daarboven alles **0.005 BNB per adres**, betaald door de eerste wallet. Aanmaakkosten, aankoopbedragen en de gas per wallet komen daar nog bij.

### Q: Kost «configuratie controleren» geld?

**A:** Nee. De controle berekent alleen het vanity-adres en simuleert de bundle; er worden geen transacties verstuurd en er wordt niets afgeschreven. Pas als je daarna op «Aanmaken bevestigen» klikt, wordt er echt verstuurd.

### Q: Wat is een vanity-adres?

**A:** Flap eist dat het tokenadres een vast achtervoegsel heeft: 7777 voor belastingtokens en 8888 voor standaardtokens. De tool graaft tijdens «configuratie controleren» automatisch een salt; je hoeft zelf niets te doen.

### Q: Moet ik de kluis altijd aanzetten?

**A:** Nee. De kluis is een gevorderde functie om de belasting volgens de gekozen kluisregels in te stellen en vereist dat de belasting aan staat en BNB de basisvaluta is; voor een normale uitgifte laat je de optie uit.

### Q: Is de privésleutel veilig?

**A:** De privésleutel wordt alleen lokaal in de browser gebruikt om te ondertekenen en gaat niet naar de server. Gebruik een aparte, nieuwe wallet en wissel die na het aanmaken.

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
