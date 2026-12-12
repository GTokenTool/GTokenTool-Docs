---
description: "Vergrendel DEX-liquiditeitsbewijzen (LP-tokens), maak je liquiditeitsbelofte openbaar en haal ze na de termijn weer op."
---

# Liquiditeit vergrendelen (LP Lock)

**[Tool openen](https://www.gtokentool.com/nl/lplock?chainId=56)** <!-- tool-cta -->

Bij het vergrendelen van liquiditeit vergrendel je de LP-tokens van een DEX, het bewijs van je liquiditeit. Zodra die LP-tokens vastzitten, kan niemand de pool voor de ontgrendeling opheffen, en zo kan een project zijn liquiditeitsbelofte openbaar maken aan de community.

Je vergrendelt de LP-tokens zelf, niet de twee assets in de pool; gebruikers kunnen tijdens de vergrendeling gewoon blijven handelen, alleen de liquiditeit kan niet worden weggehaald.



## Vereisten

1. Een EVM-wallet ([MetaMask installeren](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)) met genoeg native coin voor de gas.
2. Een al aangemaakte liquiditeitspool en de bijbehorende LP-tokens.
3. Een moment in de toekomst waarop de vergrendeling afloopt.

{% hint style="warning" %}
Heeft je token overdrachtsbelasting, dividend (ook LP-dividend) of een maximum per adres, voeg het lockcontractadres van het huidige netwerk dan eerst toe aan de whitelist of uitsluitlijst. Anders kan de vergrendelingstransactie belast worden, kan het dividend afwijken of kan de vergrendeling mislukken omdat de limiet per adres wordt overschreden.
{% endhint %}

## Stappen

### 1. Wallet verbinden en netwerk kiezen

Open [https://www.gtokentool.com/lplock?chainId=56](https://www.gtokentool.com/lplock?chainId=56), verbind je wallet en kies het netwerk.

Kom je binnen via de liquiditeitsingang van de tokenconsole, dan vult de pagina het LP-tokenadres van de huidige pool alvast in en kun je direct naar stap 3.

<figure><img src="../.gitbook/assets/en-lock2-connect-2026-12.png" alt=""><figcaption><p>Kies Injected bij het verbinden van je wallet</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-mx-lplock-form.png" alt=""><figcaption><p>Handelspaar kiezen en het LP-tokenadres laten uitlezen</p></figcaption></figure>

### 2. Het LP-tokenadres uitlezen

* **DEX-route**: kies de DEX waarmee je de liquiditeit hebt aangemaakt, bijvoorbeeld PancakeSwap V2.
* **Tokenadres / adressen van het handelspaar**: vul de twee tokens van het paar in. Je kunt een gangbare basisvaluta kiezen of een willekeurig tokenadres plakken.
* Klik op `LP-adres uitlezen`; de pagina leidt het LP-tokenadres af uit de factory van de gekozen DEX en toont naam en decimalen.

Je kunt ook naar de handmatige modus schakelen en direct het LP-tokencontractadres invullen.

### 3. De vergrendelingsparameters invullen

* **Te vergrendelen aantal (LP-tokens)**: het aantal LP-tokens dat je vergrendelt; dat mag niet hoger zijn dan je walletsaldo.
* **Ontgrendeltijd**: moet in de toekomst liggen.
* **Naam van de vergrendeling**: wordt in het contract vastgelegd en mag leeg blijven, bijvoorbeeld «Liquiditeit 2 jaar vergrendeld».

<figure><img src="../.gitbook/assets/en-lock2-lp-form-2026-12.png" alt=""><figcaption><p>Handelspaar kiezen, het LP-adres uitlezen en de vergrendelingsparameters invullen</p></figcaption></figure>

### 4. Versturen

De eerste keer moet je de LP-tokens goedkeuren voor het lockcontract; is de goedgekeurde limiet al hoog genoeg, dan wordt de goedkeuring overgeslagen.

Klik op `Liquiditeit vergrendelen` en rond de goedkeurings- en vergrendelingstransactie af in je wallet. Na succes zie je deze LP-vergrendeling terug in [Mijn lockrecords](https://www.gtokentool.com/lockrecords?chainId=56).

<figure><img src="../.gitbook/assets/en-lock2-lp-submit-2026-12.png" alt=""><figcaption><p>Controleer alles en klik op «Versturen» om in je wallet goed te keuren en te vergrendelen</p></figcaption></figure>

## Resultaat en belangrijke opmerkingen

* In [Mijn lockrecords](https://www.gtokentool.com/lockrecords?chainId=56) staan tokenvergrendelingen en LP-vergrendelingen bij elkaar, met het vergrendelde aantal, het al ontgrendelde aantal, de ontgrendeltijd en de status.
* Na het verstrijken van de termijn klik je op `Ontgrendelen` om je LP-tokens terug te halen.
* Voor die tijd kun je `Vergrendelingsduur verlengen` of `Meer vergrendelen`; minder vergrendelen ondersteunt het contract niet.
* De vergrendeling heeft geen invloed op de handel: gebruikers kunnen gewoon blijven kopen en verkopen, alleen de liquiditeit van de pool kan voor de ontgrendeling niet worden weggehaald.

<figure><img src="../.gitbook/assets/en-lock2-records-2026-12.png" alt=""><figcaption><p>Na het aanmaken zie je de vergrendeling in «Mijn lockrecords»</p></figcaption></figure>

## Veelgestelde vragen (FAQ)

### Q: Vergrendel ik tokens of BNB?

**A:** Je vergrendelt LP-tokens. LP-tokens vertegenwoordigen je aandeel in de pool; zit dat vast, dan zit het bijbehorende deel van de liquiditeit ook vast.

### Q: Heeft het vergrendelen van liquiditeit invloed op de handel van gebruikers?

**A:** Nee. Gebruikers kunnen gewoon blijven kopen en verkopen; alleen het project kan het vergrendelde deel van de liquiditeit voor de ontgrendeling niet weghalen.

### Q: Kan ik eerder ontgrendelen?

**A:** Nee. De ontgrendeltijd staat in het contract en voor die tijd kun je niet eerder opnemen.

### Q: Kan ik de vergrendelingsduur wijzigen?

**A:** Verlengen kan, vervroegen niet. Klik in «Mijn lockrecords» op «Vergrendelingsduur verlengen».

### Q: Waarom wordt het LP-adres niet gevonden?

**A:** Controleer eerst of je de juiste DEX hebt gekozen, of beide tokenadressen kloppen en of voor dit paar inderdaad liquiditeit op die DEX is aangemaakt. Lukt het uitlezen niet, dan kun je het LP-tokenadres ook handmatig invullen.

### Q: Wat als ik de ontgrendeltijd kwijt ben?

**A:** Verbind de wallet waarmee je hebt vergrendeld en open [Mijn lockrecords](https://www.gtokentool.com/lockrecords?chainId=56); elk record toont de ontgrendeltijd en de huidige status.

## Volg GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram-community**: [Word lid van de officiële groep](https://t.me/gtokentool)
* **Twitter (X)**: [Volg ons voor het laatste nieuws](https://x.com/gtokentool)
* **Officiële documentatie**: [Bekijk de GitBook-documentatie](https://docs.gtokentool.com/)
* **Open source**: [Bezoek de GitHub-repository](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Videotutorials**: [Abonneer je op het YouTube-kanaal](https://www.youtube.com/@GTokenTool)

> Risicowaarschuwing en disclaimer
>
> GTokenTool behoudt zich het recht voor deze aankondiging op elk moment, naar eigen goeddunken en om welke reden dan ook te wijzigen of in te trekken, zonder voorafgaande kennisgeving.
>
> Bovenstaande informatie is uitsluitend bedoeld als algemene informatie. GTokenTool doet geen aanbeveling of garantie met betrekking tot virtuele activa, producten of acties op dit platform. De prijzen van virtuele activa schommelen sterk en het verhandelen ervan brengt grote risico's met zich mee. **Investeer verstandig.**
