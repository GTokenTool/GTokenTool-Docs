---
description: "Alle stappen om liquiditeit voor een TON-token toe te voegen op STON.fi en LP-tokens te genereren."
---

# Liquiditeitstokens genereren op STON.fi

**[Tool openen](https://ton.gtokentool.com/fluidity/create)** <!-- tool-cta -->

STON.fi is een van de grootste AMM-decentrale beurzen op TON: je kunt er met TON en elke Jetton een pool aanmaken en liquiditeit toevoegen of verwijderen. Na het toevoegen van liquiditeit krijg je LP-tokens die je aandeel in de pool vertegenwoordigen; de transactiekosten komen tot uiting in de waarde van je LP-tokens.

Deze handleiding volgt de volgorde «wallet verbinden → token kiezen → hoeveelheid invoeren → bevestigen» en laat het hele traject zien om op STON.fi liquiditeit toe te voegen en LP-tokens te genereren.

## Vereisten

1. Een TON-wallet: Tonkeeper ([installatiehandleiding](https://docs.gtokentool.com/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)), OpenMask of MyTonWallet.
2. TON op het mainnet voor de netwerkkosten; reserveer bij voorkeur minstens 5–10 TON.
3. Een tokenpaar waarvoor je liquiditeit wilt leveren, met aan beide kanten ongeveer dezelfde waarde.
4. Controleer het tokencontractadres en de hoeveelheden; een pool aanmaken kost samen met het gas ongeveer 1.7 TON extra, dus je hebt minstens 2.7 TON in je wallet nodig om de transactie te starten.
5. Veiligheid: download de wallet via officiële kanalen, test eerst met een klein bedrag en ga daarna pas met grotere bedragen aan de slag; bewaar je herstelzin offline.

## Stappen

### 1. Wallet verbinden

Open de officiële website van STON.fi: [https://app.ston.fi/pools](https://app.ston.fi/pools) en klik rechtsboven op `Connect Wallet` om je wallet te verbinden.

<figure><img src="../.gitbook/assets/en-ton2-ston-pools.png" alt=""><figcaption></figcaption></figure>

Er verschijnt een lijst met wallets; kies de Tonkeeper-wallet, waarna de walletplugin opent. Klik daar op wallet verbinden.

<figure><img src="../.gitbook/assets/en-ton2-ston-connect.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/en-ton2-ston-tonkeeper.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/4 (24).png" alt=""><figcaption></figcaption></figure>

### 2. Liquiditeit genereren

Klik op `Add liquidity` en kies het token waarvoor je een pool wilt.

<figure><img src="../.gitbook/assets/en-ton3-ston-addliquidity.png" alt=""><figcaption></figcaption></figure>

Vul het tokencontractadres in en bepaal hoeveel van het token je toevoegt.

<figure><img src="../.gitbook/assets/en-ton2-ston-addliquidity.png" alt=""><figcaption></figcaption></figure>

### 3. De transactie bevestigen

Klopt alles, klik dan op `Confirm`; je wallet opent en daar bevestig je de transactie.

## Resultaat en belangrijke opmerkingen

* Na bevestiging in je wallet zie je de bijbehorende LP-tokens op de poolpagina: dan is de liquiditeit toegevoegd.
* Een pool aanmaken kost samen met het gas ongeveer 1.7 TON extra; je hebt minstens 2.7 TON in je wallet nodig om de transactie te starten.
* De waarde van je LP-tokens beweegt mee met de verhouding van de assets in de pool; dat is normaal bij een AMM-pool en omvat impermanent loss. De transactiekosten zitten in de groeiende waarde van je LP-tokens en worden door STON.fi niet apart getoond.
* Wil je niet apart op STON.fi werken, dan heeft de TON-site van GTokenTool ook liquiditeitstools, met 2 TON servicekosten per actie en netwerkkosten apart: [Liquiditeit aanmaken](https://ton.gtokentool.com/fluidity/create) · [Liquiditeit toevoegen](https://ton.gtokentool.com/fluidity/add) · [Liquiditeit verwijderen](https://ton.gtokentool.com/fluidity/remove) · [Liquiditeit burnen](https://ton.gtokentool.com/fluidity/burn)

## Veelgestelde vragen (FAQ)

### Q: Mijn token heeft geen logo op STON; wat nu?

**A:** Je moet een aanvraag bij STON indienen en de pool moet meer dan 10.000 U aan liquiditeit bevatten voordat je token in de standaardlijst van STON komt en een logo krijgt. Aanvraagformulier: [https://docs.google.com/forms/d/e/1FAIpQLScGTZjf5DVRutqykFKF477MHoFS9-qzPhkdbOKmo_hZn66FVA/viewform](https://docs.google.com/forms/d/e/1FAIpQLScGTZjf5DVRutqykFKF477MHoFS9-qzPhkdbOKmo_hZn66FVA/viewform)

### Q: Ik krijg «onvoldoende saldo» bij het aanmaken van liquiditeit?

**A:** Een pool aanmaken op STON kost samen met het gas ongeveer 1.7 TON extra; je hebt minstens 2.7 TON in je wallet nodig om de transactie te starten.

### Q: Moet ik kosten betalen om op STON te handelen?

**A:** Elke transactie kost 0.3%: 0.2% gaat naar de liquiditeitsverschaffers en vergroot de pool, 0.1% gaat naar het STON.fi-protocol.

### Q: Waarom verandert de waarde van mijn LP-tokens?

**A:** Dat is normaal bij een AMM-pool: de waarde beweegt mee met de verhouding van de assets in de pool en omvat impermanent loss.

### Q: Waarom zie ik geen opbrengst na het toevoegen van liquiditeit?

**A:** De opbrengst zit in de groeiende waarde van je LP-tokens zelf; STON.fi toont de transactiekosten niet apart.

### Q: Wat is de minimale hoeveelheid liquiditeit die je kunt toevoegen?

**A:** Theoretisch is er geen minimum, maar bij een te hoog aandeel gaskosten is het niet rendabel; we raden minstens 10 TON aan waarde aan.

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
