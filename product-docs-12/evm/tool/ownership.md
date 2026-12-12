---
description: "Leest owner() op de keten en draagt het contracteigendom over aan een nieuw adres of geeft het definitief op."
---

# Eigendomstool: contracteigendom overdragen / opgeven

**[Tool openen](https://www.gtokentool.com/nl/tool/ownership?chainId=56)** <!-- tool-cta -->

De eigendomstool leest eerst `owner()` van het contract en zet de huidige eigenaar voor je neer; daarna bepaal je aan wie je het overdraagt of dat je het helemaal opgeeft. Na het opgeven werken instellingen als tarieven wijzigen, extra minten en blacklist voor niemand meer, ook niet voor jou. Beide schrijfacties worden eerst gesimuleerd voordat je ondertekent.

## Vereisten

1. Open de eigendomstool: [https://www.gtokentool.com/tool/ownership?chainId=56](https://www.gtokentool.com/tool/ownership?chainId=56) en zet de balk bovenin op het netwerk waar je token staat.
2. Regel de **wallet van de contractsigenaar**: zowel overdragen als opgeven kan alleen de huidige eigenaar starten; met een andere wallet laat de pagina je niet door.
3. Bepaal voor het overdragen het adres van de nieuwe eigenaar (een wallet die je langdurig kunt beheren) en controleer voor het opgeven dat marketingwallet en dividenden al correct binnenkomen.

## Stappen

### 1. Vul het tokenadres in en lees de huidige eigenaar

Vul in de kaart «Tokencontract» het tokenadres in en klik op `Eigenaar uitlezen`. Onder het veld verschijnen de naam, het symbool en de decimalen die het contract zelf opgeeft, zodat je zeker weet dat je geen verkeerd adres hebt gekopieerd; de regel eronder toont `Huidige eigenaar: 0x…`. Heeft dit contract geen `owner()`-methode, dan meldt de pagina dat het uitlezen is mislukt.

<figure><img src="../../.gitbook/assets/en-tool-own-read.png" alt=""><figcaption><p>Leest owner() en toont onder het veld de tokeninfo en de huidige eigenaar</p></figcaption></figure>

Is de verbonden wallet niet de eigenaar, dan staat onder de kaart: «De huidige wallet 0x… is niet de eigenaar van dit contract (0x…); schakel over naar de eigendomswallet en probeer opnieuw». Beide actieknoppen blijven dan grijs.

### 2. Eigendom overdragen

Vul in de kaart «Eigendom overdragen» het adres van de nieuwe eigenaar in, klik op `Eigendom overdragen` en bevestig in je wallet. De status van de transactie loopt van simuleren via wachten op handtekening naar bevestigd. In de voorbeeldscreenshot is niet de eigenaar van het contract verbonden, dus de knop is grijs; met de eigendomswallet wordt hij klikbaar.

<figure><img src="../../.gitbook/assets/en-tool-own-transfer.png" alt=""><figcaption><p>Vul het adres van de nieuwe eigenaar in en dien de overdracht in</p></figcaption></figure>

### 3. Eigendom opgeven

De kaart «Eigendom opgeven» legt eerst de gevolgen uit: controleer voor het opgeven dat marketingwallet en dividenden zijn aangekomen, dat transactiekosten pas automatisch worden omgewisseld als ze de drempel uit «Drempel instellen» halen, en dat dat bij weinig handelsvolume, een kleine pool of te veel burns lang kan duren; na het opgeven kun je die drempel niet meer verlagen. Vink `Ik begrijp dat eigendom opgeven onomkeerbaar is en niet kan worden teruggedraaid` aan en klik dan op de rode knop `Eigendom opgeven` (die ook alleen met de eigendomswallet klikbaar is).

<figure><img src="../../.gitbook/assets/en-tool-own-renounce.png" alt=""><figcaption><p>Pas na het aanvinken van de bevestiging kun je het opgeven indienen</p></figcaption></figure>

## Resultaat en belangrijke opmerkingen

* Na een geslaagde overdracht is de nieuwe eigenaar eigenaar; na het opgeven is de eigenaar het nuladres en toont `Eigenaar uitlezen` daarna «(eigendom opgegeven)».
* Opgeven is onomkeerbaar: zonder eigenaar werken beheermethoden als tarieven wijzigen, extra minten, limieten en blacklist voor niemand meer.
* Alleen de eigenaar kan deze twee transacties indienen; andere wallets zien een melding en grijze knoppen. Dat is een bescherming van de pagina, geen fout.
* Beide acties kosten alleen gas op de keten; de pagina rekent geen extra servicekosten.
* Voor het wegschrijven simuleert de pagina de uitvoering eerst, zodat je bij een mislukte simulatie geen gas voor niets betaalt.

## Veelgestelde vragen (FAQ)

### Q: Kan ik het opgeven van eigendom terugdraaien?

**A:** Nee. Zodra het contract geen eigenaar meer heeft, kan niemand de beheermethoden nog aanroepen; kopers zien dat vaak als veiligheidssignaal.

### Q: Wat doe ik bij de melding «is niet de eigenaar van dit contract»?

**A:** De verbonden wallet is niet de owner. Schakel over naar de wallet die het contract heeft gedeployed of overgenomen, lees de eigenaar opnieuw uit en probeer het dan weer.

### Q: Waarom mislukt het uitlezen van de eigenaar?

**A:** Het contract heeft mogelijk geen `owner()`-methode, of gebruikt een ander rechtenmodel (multisig, AccessControl, proxy-beheerder). Zulke contracten kun je met deze tool niet overdragen of opgeven.

### Q: Moet ik eerst overdragen of eerst opgeven?

**A:** Moet er nog iemand kunnen beheren, draag dan eerst over; wil je dat niemand nog iets kan wijzigen, geef het dan direct op. Overdragen en daarna opgeven kan wel, andersom niet.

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
