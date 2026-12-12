---
description: "Genereer lokaal in de browser TON V4R2-walletadressen en privésleutels in bulk en exporteer ze naar Excel."
---

# TON-wallets in bulk aanmaken

**[Tool openen](https://ton.gtokentool.com/send?tab=2)** <!-- tool-cta -->

De tool voor het in bulk aanmaken van wallets genereert in één keer meerdere TON-walletadressen en privésleutels: vul een aantal in, klik op «Wallets genereren»; de sleutelparen worden lokaal in je browser gemaakt, je ziet de voortgang live, je kunt altijd stoppen en het hele resultaat exporteer je naar Excel. Handig om vooraf kleine wallets klaar te zetten voor bulkverzending of bulkinzameling.

Er is geen limiet van 500 wallets; een nieuwe run vervangt de huidige tabel en telt niet op. Nieuwe wallets hebben 0 TON, dus je moet eerst TON storten voordat je een transactie kunt doen.

## Vereisten

1. Verbreek bij voorkeur eerst de internetverbinding en genereer dan de wallets, zodat de privésleutels zo min mogelijk in een online omgeving staan.
2. Bepaal hoeveel wallets je wilt; er is geen vaste limiet, maar begin klein. Duizenden wallets kun je in meerdere rondes genereren en telkens apart exporteren.
3. Regel een offline opslagplek (USB-stick, offline computer enz.); het geëxporteerde Excel-bestand is leesbare tekst.
4. Bedenk dat het exportbestand gelijk staat aan de controle over de wallets: wie het bestand heeft, kan bij de assets op die adressen.

## Stappen

### 1. De pagina openen

Open de pagina: [https://ton.gtokentool.com/send?tab=2](https://ton.gtokentool.com/send?tab=2)

Je hoeft geen wallet te verbinden; vul een aantal in en genereer.

<figure><img src="../.gitbook/assets/ton-batch-wallets-open-2026-12.png" alt="Walletgenerator"><figcaption><p>De walletgenerator</p></figcaption></figure>

### 2. Het aantal invullen

Vul bij «Aantal» in hoeveel wallets je wilt genereren. Er is geen limiet van 500; hoe hoger het aantal, hoe langer het duurt.

<figure><img src="../.gitbook/assets/ton-batch-wallets-count-2026-12.png" alt="Aantal invoeren"><figcaption><p>Vul het aantal in het invoerveld in (rood kader)</p></figcaption></figure>

### 3. Wallets genereren

Na een klik op «Wallets genereren» toont de pagina «Bezig x / totaal» met een voortgangsbalk; de tabel wordt elke 25 wallets bijgewerkt. Je kunt tijdens het genereren altijd op «Stoppen» klikken; de wallets die al klaar zijn, blijven staan.

<figure><img src="../.gitbook/assets/ton-batch-wallets-progress-2026-12.png" alt="Voortgang"><figcaption><p>Rood kader: voortgang en de knop «Stoppen»; daaronder de gegenereerde wallets</p></figcaption></figure>

Als het genereren klaar is, staan in de tabel het adres en de privésleutel (herstelzin) van elke wallet; de volgende stap is exporteren naar Excel.

### 4. Exporteren naar Excel en offline bewaren

Klik op «Exporteren naar Excel» om alle gegenereerde wallets te exporteren. Het bestand bevat adressen en privésleutels in leesbare tekst, dus bewaar het offline — niet in cloudopslag, chatgeschiedenis of een openbare repository.

Wil je een volgende batch genereren, exporteer dan eerst de huidige; een nieuwe batch vervangt de tabel en telt niet op.

<figure><img src="../.gitbook/assets/ton-batch-wallets-export-2026-12.png" alt="Exporteren naar Excel"><figcaption><p>Rood kader: klik na het genereren op «Exporteren naar Excel»</p></figcaption></figure>

## Resultaat en belangrijke opmerkingen

* Staat er een adres en privésleutel in de tabel en kun je exporteren naar Excel, dan is het genereren gelukt.
* Er is geen vaste limiet; een nieuwe run vervangt de huidige tabel en telt niet op. Bij grote aantallen kun je beter in rondes werken en na elke ronde exporteren.
* Privésleutels worden alleen lokaal gemaakt en bewaard; de pagina uploadt ze niet. Genereer toch bij voorkeur offline en bewaar het exportbestand op een offline apparaat.
* Nieuwe wallets bevatten geen TON en bestaan nog niet on-chain; je moet eerst TON storten voordat je transacties kunt doen of assets kunt inzamelen.

## Veelgestelde vragen (FAQ)

### Q: Zijn de gegenereerde wallets echt van mij?

**A:** Ja. De privésleutels worden lokaal in je browser gemaakt en wie de privésleutel heeft, bestuurt de wallet; het platform bewaart je privésleutels niet.

### Q: Kan ik een verloren exportbestand terughalen?

**A:** Nee. Het exportbestand is het enige bewijs om deze wallets te herstellen; raak je het kwijt, dan zijn ze weg. Maak een offline back-up.

### Q: Hoeveel wallets kan ik in één keer genereren?

**A:** Er is geen limiet van 500; hoeveel er lukt, hangt af van je browser en apparaat. Begin klein; duizenden wallets kun je in meerdere rondes genereren en telkens apart exporteren.

### Q: Hebben de nieuwe wallets saldo?

**A:** Nee. Nieuwe wallets beginnen met 0 TON; je moet eerst TON vanaf een andere wallet storten voordat je een transactie kunt doen.

### Q: Worden de privésleutels naar een server geüpload?

**A:** Nee. Het genereren gebeurt lokaal in je browser en de privésleutels worden niet geüpload. Het exportbestand is wel leesbare tekst, dus bewaar het zorgvuldig.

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
