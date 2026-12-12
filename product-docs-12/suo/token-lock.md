---
description: "Vergrendel ERC-20-tokens tot een gekozen moment en neem ze daarna weer op; verlengen en bijvergrendelen is mogelijk."
---

# Tokenvergrendeling aanmaken

**[Tool openen](https://www.gtokentool.com/nl/lockrecords?chainId=56)** <!-- tool-cta -->

Bij een tokenvergrendeling gaat een bepaald aantal tokens in een lockcontract, waar niemand ze voor de ontgrendeltijd kan opnemen. Dat wordt vaak gebruikt voor teamaandelen, een community-kluis, investeerdersallocaties en andere zaken waarbij je een publieke belofte wilt doen.

De vergrendeling wordt on-chain vastgelegd, dus de community kan die in een block explorer controleren. Na het verstrijken van de termijn ga je naar [Mijn lockrecords](https://www.gtokentool.com/lockrecords?chainId=56) om te ontgrendelen en je tokens terug te halen.



## Vereisten

1. Een EVM-wallet ([MetaMask installeren](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)) met genoeg native coin voor de gas.
2. De ERC-20-tokens die je wilt vergrendelen, met genoeg saldo voor het te vergrendelen aantal.
3. Een moment in de toekomst waarop de vergrendeling afloopt.

{% hint style="warning" %}
Heeft je token overdrachtsbelasting, dividend (ook LP-dividend) of een maximum per adres, voeg het lockcontractadres van het huidige netwerk dan eerst toe aan de whitelist of uitsluitlijst. Anders kan de vergrendelingstransactie belast worden, kan het dividend afwijken of kan de vergrendeling mislukken omdat de limiet per adres wordt overschreden.
{% endhint %}

De pagina toont het lockcontractadres van het huidige netwerk; dat adres verschilt per netwerk.

## Stappen

### 1. Wallet verbinden en netwerk kiezen

Open [https://www.gtokentool.com/tokenlock?chainId=56](https://www.gtokentool.com/tokenlock?chainId=56), verbind je wallet en kies het netwerk.

<figure><img src="../.gitbook/assets/en-lock2-connect-2026-12.png" alt=""><figcaption><p>Kies Injected bij het verbinden van je wallet</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-mx-tokenlock-form.png" alt=""><figcaption><p>De parameters van de tokenvergrendeling invullen</p></figcaption></figure>

### 2. De vergrendelingsgegevens invullen

* **Tokenadres**: het contractadres van de ERC-20-token die je wilt vergrendelen. Na het invullen worden naam, symbool, decimalen en je walletsaldo uitgelezen.
* **Te vergrendelen aantal**: het aantal tokens dat je vergrendelt; dat mag niet hoger zijn dan je walletsaldo. Met `Max` ernaast vul je in één klik je hele saldo in.
* **Ontgrendeltijd**: moet in de toekomst liggen; pas daarna kun je ontgrendelen.
* **Naam van de vergrendeling**: wordt in het contract vastgelegd en mag leeg blijven, bijvoorbeeld «Teamvergrendeling»; maximaal 200 tekens.

<figure><img src="../.gitbook/assets/en-lock2-token-form-2026-12.png" alt=""><figcaption><p>Tokenadres, te vergrendelen aantal, ontgrendeltijd en naam invullen</p></figcaption></figure>

### 3. Versturen

De eerste keer moet je de tokens goedkeuren voor het lockcontract; is de goedgekeurde limiet al hoog genoeg, dan wordt de goedkeuring overgeslagen en wordt er direct vergrendeld.

<figure><img src="../.gitbook/assets/en-lock2-token-submit-2026-12.png" alt=""><figcaption><p>Klik op «Vergrendelen bevestigen» en rond goedkeuring en vergrendeling af in je wallet</p></figcaption></figure>

Klik op `Vergrendelen bevestigen` en rond de goedkeurings- en vergrendelingstransactie af in je wallet. Na succes zie je deze vergrendeling terug in [Mijn lockrecords](https://www.gtokentool.com/lockrecords?chainId=56).

## Resultaat en belangrijke opmerkingen

* In [Mijn lockrecords](https://www.gtokentool.com/lockrecords?chainId=56) zie je hoeveel er vergrendeld is, hoeveel ontgrendelbaar is, hoeveel al ontgrendeld is en wanneer de ontgrendeltijd is.
* Na het verstrijken van de termijn klik je op `Ontgrendelen` om je tokens terug te halen.
* Voor die tijd kun je nog:
  * `Vergrendelingsduur verlengen`: de ontgrendeltijd later zetten;
  * `Meer vergrendelen`: extra tokens toevoegen. Het contract ondersteunt alleen meer vergrendelen, niet minder.

Een uitgebreidere uitleg staat in [Mijn lockrecords: ontgrendelen, verlengen en bijvergrendelen](lock-records.md).

<figure><img src="../.gitbook/assets/en-lock2-records-2026-12.png" alt=""><figcaption><p>Na het aanmaken zie je de vergrendeling in «Mijn lockrecords»</p></figcaption></figure>

## Veelgestelde vragen (FAQ)

### Q: Kan ik eerder ontgrendelen?

**A:** Nee. De ontgrendeltijd staat in het lockcontract en voor die tijd kan niemand eerder opnemen; juist daarom is een vergrendeling overtuigend voor de community.

### Q: Kan ik de vergrendelingsduur wijzigen?

**A:** Verlengen kan, vervroegen niet. Klik in «Mijn lockrecords» op «Vergrendelingsduur verlengen» en kies een later moment.

### Q: Kan ik in meerdere keren vergrendelen?

**A:** Ja. Elke vergrendeling levert een eigen record op; je kunt ook op een bestaand record «Meer vergrendelen» klikken om extra tokens toe te voegen.

### Q: Zijn de vergrendelingsgegevens openbaar?

**A:** Ja. Het lockcontractadres, de ontgrendeltijd en het aantal staan on-chain, dus de community kan ze in een block explorer controleren.

### Q: Waarom moet ik bij een token met belasting of dividend eerst de whitelist aanpassen?

**A:** Omdat het lockcontract tokens ontvangt als een gewoon adres. Heft het token belasting bij overdracht, keert het dividend uit of geldt er een limiet per adres, dan kan de vergrendeling belast worden, kan het dividend afwijken of kan die helemaal mislukken. Zet het lockcontract eerst op de whitelist of uitsluitlijst en vergrendel daarna.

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
