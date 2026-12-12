# Wallets in bulk genereren op TRON

**[Tool openen](https://tron.gtokentool.com/wallet)** <!-- tool-cta -->

Met de walletgenerator van GTokenTool maak je in één keer meerdere TRON-walletadressen met bijbehorende privésleutels. Je vult een aantal in en klikt op «Genereren»; de sleutelparen worden lokaal in je browser aangemaakt. De tabel toont adres en privésleutel naast elkaar en je exporteert het geheel als XLSX. Handig om vooraf kleine wallets klaar te zetten voor bulkverzending of bulkinzameling.

Het aantal per keer is onbeperkt; hoe groter het aantal, hoe langer het duurt. Nieuwe wallets beginnen met **0 TRX en 0 energie**; er moet eerst TRX naartoe voordat je een transactie kunt doen.

## Vereisten

1. Verbreek bij voorkeur eerst je internetverbinding en genereer daarna de wallets; zo is de kans kleiner dat privésleutels in een online omgeving uitlekken.
2. Bepaal hoeveel wallets je wilt genereren. Er is geen maximum per keer; bij grote aantallen duurt het langer en kun je beter in delen werken als de pagina vastloopt.
3. Zorg voor een offline bewaarplek (usb-stick, een computer zonder internet, enzovoort). Het exportbestand is platte tekst.
4. Realiseer je dat het exportbestand gelijk staat aan de controle over de wallets: wie het bestand heeft, kan de assets op die adressen verplaatsen.

## Stappen

### 1. Open de pagina voor bulkgeneratie

Open de pagina: [https://tron.gtokentool.com/wallet](https://tron.gtokentool.com/wallet)

Je hoeft geen wallet te verbinden; vul een aantal in en genereren maar.

<figure><img src="../.gitbook/assets/en-tron2-wallet-page.png" alt="Wallets in bulk genereren"><figcaption><p>Wallets in bulk genereren</p></figcaption></figure>

### 2. Vul het aantal in

Vul bij «Aantal wallets» in hoeveel wallets je wilt genereren. Er is geen maximum per keer.

### 3. Klik op genereren

Klik op «Genereren». De sleutelparen worden op de pagina zelf aangemaakt met lokale randomgetallen, via hetzelfde secp256k1-pad als TronWeb; ze gaan niet naar een server. Tijdens het genereren zie je «Genereren… x / totaal» met een voortgangsbalk. Bij grote aantallen kun je op elk moment op «Stoppen» klikken; de wallets die al klaar zijn, blijven bewaard. Zodra het klaar is, toont de tabel het adres en de privésleutel van elke wallet.

<figure><img src="../.gitbook/assets/en-tron2-wallet-result.png" alt="Resultaat"><figcaption><p>Resultaat (de privésleutels in de schermafbeelding zijn gemaskeerd)</p></figcaption></figure>

### 4. Exporteren of kopiëren

* **Downloaden**: klik op «Downloaden» om het hele resultaat als XLSX te exporteren, met een kolom voor het adres en een kolom voor de privésleutel.
* **Eén adres kopiëren**: klik op de adrescel van een regel om alleen dat adres te kopiëren.

### 5. Offline bewaren

De export is platte tekst; bewaar hem alsof het contant geld is. Zet het bestand op een offline apparaat en stuur het niet via chat of cloudopslag. Importeer alleen de wallets die je meteen nodig hebt in de tools.

{% hint style="warning" %}
De server bewaart niets over deze wallets. Raakt het exportbestand kwijt of lekt het uit, dan is dat niet terug te halen of ongedaan te maken. Maak dus altijd eerst een back-up voordat je de wallets gaat gebruiken.
{% endhint %}

## Resultaat en belangrijke opmerkingen

* Zowel de walletadressen als de privésleutels worden in jouw browser gegenereerd; het platform krijgt de privésleutels niet te zien.
* De geëxporteerde XLSX is platte tekst met een kolom voor het adres en een kolom voor de privésleutel; met het bestand heb je controle over de assets op die adressen.
* Nieuwe wallets beginnen met 0 TRX en 0 energie; er moet eerst TRX naartoe voordat je kunt overdragen of servicekosten kunt betalen.
* Er is geen maximum per keer; bij grotere aantallen gaat het langzamer en kost het meer geheugen, dus werk in delen als de pagina vastloopt.
* Tijdens het genereren zie je de voortgang en je kunt op elk moment stoppen; de wallets die al klaar zijn, blijven bewaard en kun je alsnog exporteren.
* Verbreek tijdens het genereren bij voorkeur je internetverbinding en bewaar het resultaat daarna meteen offline.

## Veelgestelde vragen

### Q: Zijn de gegenereerde wallets echt van mij?

**A:** Ja. De sleutelparen worden in jouw browser aangemaakt en verlaten die nooit; wie het exportbestand in handen krijgt, beschikt wel over de assets op die adressen.

### Q: Kan ik een kwijtgeraakt exportbestand terughalen?

**A:** Nee. De server bewaart niets over deze wallets; ben je het bestand kwijt, dan ben je de wallets kwijt.

### Q: Staat er al saldo op een nieuwe wallet?

**A:** Nee. Een nieuwe wallet heeft 0 TRX en 0 energie; er moet eerst TRX naartoe voordat je iets kunt versturen.

### Q: Hoeveel wallets kan ik per keer genereren?

**A:** Er is geen maximum per keer. Bij grotere aantallen gaat het langzamer en kost het meer geheugen; werk in delen als de pagina vastloopt.

### Q: Worden mijn privésleutels naar een server geüpload?

**A:** Nee. De sleutelparen worden lokaal op de pagina aangemaakt; de servers van het platform doen niet mee en bewaren geen privésleutels.

## Verbind met GTokenTool

* **Telegram-community**: [Word lid van de officiële groep](https://t.me/gtokentool)
* **Twitter (X)**: [Volg ons voor de laatste updates](https://x.com/gtokentool)
* **Officiële documentatie**: [Bekijk de GitBook-docs](https://docs.gtokentool.com/)
* **Open source**: [Ga naar de GitHub-repository](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Videotutorials**: [Abonneer je op het YouTube-kanaal](https://www.youtube.com/@GTokenTool)

> Risicowaarschuwing en disclaimer
>
> GTokenTool behoudt zich het recht voor deze aankondiging op elk moment en om welke reden dan ook te wijzigen, aan te passen of in te trekken, zonder voorafgaande kennisgeving.
>
> Bovenstaande informatie is uitsluitend bedoeld als referentie. GTokenTool doet geen aanbeveling en geeft geen garantie met betrekking tot virtuele assets, producten of promoties op dit platform. De prijzen van virtuele assets schommelen sterk; beleggen en handelen in virtuele assets brengt grote risico's met zich mee. **Beleg voorzichtig.**
