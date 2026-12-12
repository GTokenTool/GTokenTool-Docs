# Bulkinzameling op TRON

**[Tool openen](https://tron.gtokentool.com/collect)** <!-- tool-cta -->

Met de bulkinzamelingsfunctie van GTokenTool breng je TRX of TRC-20-assets uit meerdere wallets naar één adres: plak de privésleutels van de bronwallets, stel het doel en het bedrag in en de tool ondertekent en verstuurt elke transactie.

De servicekosten van het platform zijn **2 TRX per geïncasseerd adres**; netwerkenergie komt er bovenop. Heeft een bronadres geen energie, dan huurt de tool eerst **65,000** energie voordat er iets verstuurd wordt. Privésleutels blijven in het geheugen van deze pagina en worden alleen lokaal gebruikt om te ondertekenen.

## Videotutorial

{% embed url="https://youtu.be/yYtEoT5L_wA" %}

## Vereisten

1. Een doeladres dat de assets ontvangt.
2. De privésleutels van de bronwallets, één per regel. Gebruik bij voorkeur alleen tijdelijke wallets die je speciaal voor de inzameling aanmaakt en plak nooit de privésleutel van je hoofdwallet.
3. Elke bronwallet betaalt zijn eigen netwerkkosten; adressen waarvan het saldo niet genoeg is voor de servicekosten, worden als uitzondering gemeld.
4. Voor TRC-20 heb je het contractadres van het token nodig; voor TRX laat je dat veld leeg.

## Stappen

### 1. Open de inzamelingspagina

Open de pagina: [https://tron.gtokentool.com/collect](https://tron.gtokentool.com/collect)

Bij bulkinzameling hoef je geen hoofdwallet te verbinden: de assets komen uit de privésleutels die je hieronder plakt en het doeladres vul je apart in.

### 2. Stel het inzamelingsdoel in

* **Contractadres van het token**: leeg laten betekent TRX inzamelen; vul je een TRC-20-contractadres in, dan incasseer je dat token. Bij TRC-20 blijven de TRX in de wallet staan.
* **Inzamelen naar**: het adres dat de assets ontvangt. Alle bronwallets sturen naar dit adres.
* **Bedrag per wallet**: leeg laten betekent het **volledige saldo** van het gekozen asset; je kunt ook een vast bedrag invullen.

Bij het inzamelen van TRX worden de servicekosten en de bandbreedtekosten van de bronwallet afgeschreven.

<figure><img src="../.gitbook/assets/en-tron2-collect-target.png" alt="Inzamelingsdoel instellen"><figcaption><p>Vul het inzamelingsadres en het bedrag per wallet in</p></figcaption></figure>

### 3. Importeer de bronwallets

Plak de privésleutels in het veld, één per regel; scheiden met komma's of spaties werkt ook.

De privésleutels worden alleen in het geheugen van deze pagina gebruikt om lokaal te ondertekenen: ze worden niet geüpload, niet in de browseropslag gezet en niet naar een server gestuurd. Gebruik alleen tijdelijke wallets voor de inzameling en plak nooit de privésleutel van je hoofdwallet.

<figure><img src="../.gitbook/assets/en-tron2-collect-import.png" alt="Bronwallets importeren"><figcaption><p>Eén privésleutel per regel; ondertekend wordt alleen lokaal</p></figcaption></figure>

### 4. Controleer de kosten en de afwijkende adressen

* **Servicekosten**: 2 TRX per geïncasseerd adres; de pagina telt dit eerst voor je op.
* **Netwerkenergie**: komt er apart bij. Heeft het bronadres geen energie, dan huurt de tool eerst 65,000 energie. Bij het inzamelen van TRX gaat die kosten van de bronwallet af.

Adressen waarvan het saldo niet genoeg is voor de servicekosten, worden eerst als uitzondering getoond en niet meteen ondertekend.

<figure><img src="../.gitbook/assets/en-tron2-collect-fee.png" alt="Kosten controleren"><figcaption><p>Controleer de servicekosten van 2 TRX per adres en klik op «Inzameling starten»</p></figcaption></figure>

### 5. Start de inzameling

Klik op «Inzameling starten» en bevestig de melding. Transacties gaan in batches van 5 de deur uit; bij het ophalen van saldo's worden 4 adressen tegelijk verwerkt.

Laat je «Bedrag per wallet» leeg, dan gaat het volledige saldo mee. Vul je een vast bedrag in, dan stuurt elke bronwallet alleen dat bedrag en blijft de rest in de oorspronkelijke wallet staan.

{% hint style="warning" %}
Vul je geen bedrag in, dan haalt deze tool alles uit de wallets. Test het de eerste keer met een kleine wallet, controleer of het doeladres en het bedrag kloppen en schaal daarna pas op.
{% endhint %}

## Resultaat en belangrijke opmerkingen

* De servicekosten zijn 2 TRX per geïncasseerd adres; netwerkenergie komt er apart bij.
* Bij het inzamelen van TRC-20 blijven de TRX in de wallet staan; bij het inzamelen van TRX worden servicekosten en bandbreedtekosten afgeschreven.
* «Bedrag per wallet» leeg laten betekent het volledige saldo; vul je een vast bedrag in, dan blijft de rest in de oorspronkelijke wallet staan.
* Heeft het bronadres geen energie, dan wordt eerst 65,000 energie gehuurd; bij het inzamelen van TRX gaat die kosten van de bronwallet af.
* Privésleutels worden alleen in het geheugen van deze pagina gebruikt om te ondertekenen. Ze gaan niet naar een server en komen niet in de browseropslag terecht.

## Veelgestelde vragen

### Q: Worden mijn privésleutels geüpload?

**A:** Nee. De privésleutels bestaan alleen in het geheugen van de pagina; transacties worden in de browser opgebouwd en ondertekend, en alleen de ondertekende transactie wordt verstuurd.

### Q: Waarom zou ik eerst met een klein adres testen?

**A:** Bij inzameling worden echte assets verplaatst op basis van de privésleutels die je plakt. Met één kleine wallet zie je of het doeladres en het bedrag kloppen, voordat je de hele lijst laat lopen.

### Q: Waarvoor betaal ik die 2 TRX?

**A:** Dat zijn de servicekosten voor het inzamelen van één adres. De netwerkenergie voor de transfer komt daar apart bij; heeft het bronadres geen energie, dan wordt die tijdelijk gehuurd.

### Q: Kan ik wat saldo laten staan?

**A:** Ja. Vul bij «Bedrag per wallet» een vast bedrag in; de rest blijft in de oorspronkelijke wallet staan.

### Q: Worden bij het inzamelen van TRC-20 ook mijn TRX meegenomen?

**A:** Nee. Bij TRC-20 gaat alleen dat token mee; pas bij het inzamelen van TRX komen de TRX in de wallet in beweging.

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
