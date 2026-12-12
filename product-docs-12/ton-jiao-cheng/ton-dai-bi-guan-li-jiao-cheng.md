---
description: "Tokeninfo bekijken, tokens versturen en extra minten, burnen, metadata bijwerken en afstand doen van het beheerderschap."
---

# TON-tokens beheren (bekijken, versturen, extra minten, burnen, afstand doen)

**[Tool openen](https://ton.gtokentool.com/management)** <!-- tool-cta -->

Op de pagina voor tokenbeheer zie je de Jetton-tokens die je wallet houdt of beheert; klik je door naar de detailpagina, dan zie je saldo, totale voorraad, beheerder en metadata. Op die detailpagina kun je ook versturen, extra minten, burnen, metadata bijwerken en afstand doen van het beheerderschap; extra minten en afstand doen kosten elk 2 TON servicekosten, gas apart.

## Vereisten

1. Een Tonkeeper-wallet ([Tonkeeper installeren](https://docs.gtokentool.com/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)).
2. Een wallet die het token houdt of beheert; alleen tokeninfo bekijken kan ook zonder verbonden wallet.
3. De naam, de afkorting of het hoofdcontractadres van de Jetton.
4. Extra minten en afstand doen kosten elk 2 TON servicekosten; versturen, burnen en metadata bijwerken kosten alleen netwerkkosten, in het bedrag dat je wallet toont.

## Stappen

### 1. Tokenbeheer openen en wallet verbinden

Open de pagina: [https://ton.gtokentool.com/management](https://ton.gtokentool.com/management)

Klik rechtsboven op «Wallet verbinden», kies Tonkeeper en bevestig. Daarna zie je de Jetton-tokens die je wallet houdt of beheert.

<figure><img src="../.gitbook/assets/ton-manage-list-2026-12.png" alt="Tokenbeheer"><figcaption><p>Tokenbeheer: lijst, zoeken en een token openen</p></figcaption></figure>

### 2. Het token vinden

* **Via de lijst:** zoek na het verbinden in de «Tokenlijst» op naam, afkorting of saldo en klik door naar de details.
* **Via het adres:** plak het hoofdcontractadres van de Jetton in het zoekveld en klik op «Openen»; bekijken kan ook zonder wallet.

### 3. Tokeninfo bekijken

De detailpagina toont de naam, afkorting, totale voorraad, het aantal houders, de decimalen, het beheerdersadres en de status van de metadata. Als beheerder zie je ook «Extra minten», «Token bewerken» en «Afstand doen»; rechts kun je via «Mijn wallet» direct versturen.

<figure><img src="../.gitbook/assets/ton-manage-token-2026-12.png" alt="Tokendetailpagina"><figcaption><p>Rood kader: extra minten, token bewerken, afstand doen</p></figcaption></figure>

### 4. Versturen

Vul in de kaart «Mijn wallet» rechts in:

* **Walletadres van de ontvanger**: TON kent meerdere adresvormen, controleer het volledige adres;
* **Bedrag**: in de decimalen van het token; de pagina toont je beschikbare saldo.

Klik op «Versturen» en bevestig in Tonkeeper. Versturen kost alleen netwerkkosten; het platform rekent niets extra.

<figure><img src="../.gitbook/assets/ton-manage-transfer-2026-12.png" alt="Tokens versturen"><figcaption><p>Rood kader: ontvangstadres en bedrag; klik daarna op «Versturen»</p></figcaption></figure>

### 5. Beheerdersacties

De detailpagina toont alleen de acties die bij je huidige wallet passen. Ben je geen beheerder, dan zie je extra minten, token bewerken en afstand doen niet.

#### Extra minten

Klik bovenin op «Extra minten» en vul het aantal in; de pagina meldt 2 TON servicekosten plus gas. Na «Verzenden» en bevestigen in je wallet stijgt de totale voorraad.

<figure><img src="../.gitbook/assets/ton-manage-mint-2026-12.png" alt="Extra minten"><figcaption><p>Extra minten: aantal invullen, 2 TON servicekosten</p></figcaption></figure>

#### Metadata bijwerken

Klik op «Token bewerken» om het logo te vervangen en de volledige naam, afkorting en beschrijving aan te passen. Klopt alles, klik dan op «Opslaan» en bevestig de transactie in je wallet.

<figure><img src="../.gitbook/assets/ton-manage-edit-2026-12.png" alt="Token bewerken"><figcaption><p>Token bewerken: logo vervangen, naam/afkorting/beschrijving aanpassen</p></figcaption></figure>

#### Afstand doen van het beheerderschap

Klik naast het beheerdersadres op «Afstand doen». In het venster staat wat daarna niet meer kan: het logo wijzigen, extra minten, de naam en de beschrijving aanpassen. Bevestig met «Afstand doen»: 2 TON servicekosten plus gas, onomkeerbaar.

<figure><img src="../.gitbook/assets/ton-manage-revoke-2026-12.png" alt="Afstand doen"><figcaption><p>Afstand doen: na bevestiging niet meer terug te draaien</p></figcaption></figure>

#### Burnen

Burnen verlaagt de voorraad en kost alleen netwerkkosten; controleer het aantal en het tokencontract voordat je ondertekent.

## Resultaat en belangrijke opmerkingen

* Na een geslaagde actie worden saldo, totale voorraad en beheerdersstatus op de detailpagina bijgewerkt; je kunt de transactie ook in een TON-block explorer controleren.
* Extra minten en afstand doen kosten elk 2 TON servicekosten; andere acties kosten alleen netwerkkosten, in het bedrag dat je wallet toont.
* Na afstand doen staat bij de beheerder «Eigendom opgegeven» en kun je niet meer minten, gegevens aanpassen of de rechten terugkrijgen.
* Versturen, burnen en afstand doen zijn onomkeerbaar; controleer adres, aantal en tokencontract voordat je ondertekent.

## Veelgestelde vragen (FAQ)

### Q: Ik zie mijn token niet op de beheerpagina?

**A:** Controleer of je de wallet hebt verbonden waarmee je het token hebt gemaakt of die het houdt; je kunt ook het hoofdcontractadres van de Jetton plakken en op «Openen» klikken.

### Q: Wat kosten extra minten en afstand doen?

**A:** Elk 2 TON servicekosten, netwerkkosten apart, in het bedrag dat je wallet toont.

### Q: Kan ik de tokeninfo na afstand doen nog aanpassen?

**A:** Nee. Afstand doen is onomkeerbaar; daarna kun je niet meer minten of de naam, afkorting, beschrijving en het logo wijzigen.

### Q: Kost versturen servicekosten?

**A:** Nee, het platform rekent alleen netwerkkosten. Controleer het ontvangstadres en het aantal en bevestig in je wallet.

## GTokenTool volgen <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram-community**: [Word lid van de officiële groep](https://t.me/gtokentool)
* **Twitter (X)**: [Volg ons voor het laatste nieuws](https://x.com/gtokentool)
* **Officiële documentatie**: [Bekijk de Gitbook-documentatie](https://docs.gtokentool.com/)
* **Open source**: [Ga naar de GitHub-repo](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Videotutorials**: [Abonneer je op het YouTube-kanaal](https://www.youtube.com/@GTokenTool)

> Risicowaarschuwing en disclaimer
>
> GTokenTool behoudt zich het recht voor deze aankondiging op elk moment en naar eigen goeddunken, om welke reden dan ook, te wijzigen of in te trekken, zonder voorafgaande kennisgeving.
>
> De bovenstaande informatie is uitsluitend algemeen van aard. GTokenTool doet geen aanbeveling of garantie met betrekking tot virtuele assets, producten of promoties op dit platform. De prijzen van virtuele assets schommelen sterk en handelen in virtuele assets brengt grote risico's met zich mee. **Investeer voorzichtig.**
