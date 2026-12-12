---
description: "Genereer lokaal in je browser meerdere gloednieuwe EVM-wallets (adres + privésleutel) en kopieer of download ze als CSV."
---

# Wallets in bulk genereren

**[Tool openen](https://www.gtokentool.com/nl/wallet/generate?chainId=56)** <!-- tool-cta -->

Met deze tool krijg je in één keer een reeks gloednieuwe adressen, elk met een eigen privésleutel en adres. Je kunt de hele lijst kopiëren of als spreadsheet downloaden en rustig verwerken. Alles gebeurt in je browser: je hoeft geen wallet te verbinden, er gaat geen transactie de keten op en het kost niets. Let wel: de privésleutels ontstaan alleen op dit apparaat, de pagina heeft geen wachtwoord- of versleutelingsoptie, dus je moet ze meteen exporteren en opslaan.

## Vereisten

1. De pagina met de wallet-tool: [https://www.gtokentool.com/wallet/generate?chainId=56](https://www.gtokentool.com/wallet/generate?chainId=56).
2. Bepaal hoeveel je er wilt: alleen hele getallen vanaf 1, de pagina heeft geen maximum. Vul je er te veel in één keer in, dan wordt de tabel erg lang; genereer liever per batch.
3. Regel een plek om ze offline te bewaren: een map op je computer of een wachtwoordmanager. Stuur privésleutels nooit via een chat-app.
4. Dit zijn nieuwe hot wallets: zet er alleen geld op dat je nu nodig hebt. Genereren is gratis, netwerkkosten (gas) betaal je pas als je er iets naartoe stuurt.

## Stappen

### 1. Vul het aantal in

Open de pagina en vul in de kaart «Wallets in bulk genereren» het veld «Aantal» in. Het veld accepteert alleen hele getallen, minimaal 1; laat je het leeg of vul je 0 in, dan verschijnt er een rode melding en wordt «Genereren» geweigerd.

<figure><img src="../../.gitbook/assets/en-ft-walletgen-form.png" alt=""><figcaption><p>Vul het aantal in; zolang er niets is gegenereerd, zijn «Alles kopiëren» en «Privésleuteltabel downloaden» grijs</p></figcaption></figure>

### 2. Klik op genereren en pak adressen en privésleutels

Klik op «Genereren». Je browser maakt het gekozen aantal wallets lokaal aan, met per regel een adres en een privésleutel en rechts de knop «Privésleutel kopiëren». De privésleutels gaan niet via een server, dus de snelheid hangt alleen van dit apparaat af.

<figure><img src="../../.gitbook/assets/en-ft-walletgen-result.png" alt=""><figcaption><p>Resultaat: één wallet per regel, adres boven en privésleutel eronder (in de afbeelding afgeschermd)</p></figcaption></figure>

### 3. Exporteer een back-up

Exporteer direct na het genereren. Dat kan op twee manieren:

* **Alles kopiëren**: zet alle wallets regel voor regel als «privésleutel,adres» op je klembord.
* **Privésleuteltabel downloaden**: downloadt `wallets-N.csv` met de kopregel «privésleutel,adres»; Excel of WPS opent dat direct als twee kolommen.

Na het klikken bevestigt een melding dat het kopiëren of downloaden is gelukt. Het resultaat bestaat alleen op deze pagina: bij verversen of sluiten is de lijst leeg, dus exporteer eerst en ga daarna verder.

<figure><img src="../../.gitbook/assets/en-ft-walletgen-toast.png" alt=""><figcaption><p>Melding na «Alles kopiëren»</p></figcaption></figure>

Onderaan de pagina staat nog een beveiligingsmelding over precies dit punt: privésleutels worden alleen lokaal gemaakt en nooit geüpload, maar staan ze op dit apparaat, dan staan ze op dit apparaat.

<figure><img src="../../.gitbook/assets/en-ft-walletgen-security.png" alt=""><figcaption><p>Beveiligingsmelding onderaan de pagina</p></figcaption></figure>

## Resultaat en belangrijke opmerkingen

* Je krijgt de privésleutels meteen en het platform bewaart ze niet; na verversen of sluiten is de lijst weg en niet terug te halen, dus exporteer ze ter plekke.
* Er is geen wachtwoord of versleuteling: de gekopieerde tekst en de gedownloade CSV zijn platte tekst. Zet ze niet in een gesynchroniseerde map en stuur ze niet via chat.
* Je verbindt geen wallet, betaalt niets en er gaat geen transactie de keten op; netwerkkosten (gas) heb je pas nodig als je er iets naartoe stuurt.
* Het zijn gewone EVM-wallets: dezelfde privésleutel werkt op BNB Chain, Ethereum, Base, Arbitrum en andere EVM-ketens, en je kunt hem direct in MetaMask importeren.
* Het aantal is onbeperkt, maar te veel in één keer maakt de tabel onoverzichtelijk; in batches werken is verstandiger.
* Wil je de nieuwe adressen gebruiken voor een airdrop of een bot, test dan eerst met een klein bedrag of importeren en back-uppen goed werken voordat je grotere bedragen overmaakt.

## Veelgestelde vragen (FAQ)

### Q: Kost het genereren van wallets geld?

**A:** Nee. Het gebeurt lokaal in je browser, zonder transactie en zonder servicekosten.

### Q: Worden privésleutels naar een server geüpload?

**A:** Nee. Ze worden alleen lokaal gemaakt en getoond; ook het exportbestand slaat je browser rechtstreeks op je apparaat op.

### Q: Zijn de wallets er nog na het verversen van de pagina?

**A:** Nee. Het resultaat staat alleen op de huidige pagina en verdwijnt bij verversen of sluiten van het tabblad. Klik dus meteen op «Alles kopiëren» of «Privésleuteltabel downloaden».

### Q: Kan ik de gegenereerde wallets in MetaMask importeren?

**A:** Ja. Het is een gewone EVM-wallet; importeer hem met de privésleutel. Er is geen verschil met een handmatig aangemaakte wallet.

### Q: Welke ketens worden ondersteund?

**A:** Dezelfde privésleutel werkt op alle EVM-ketens: BNB Chain, Ethereum, Base, Arbitrum, Polygon enzovoort. Je hoeft niet per keten apart te genereren.

### Q: Hoeveel kan ik er in één keer genereren?

**A:** Het veld stelt alleen een ondergrens van 1; er is geen maximum. In de praktijk wordt een lange tabel lastig te controleren, dus houd het op tientallen tot een paar honderd per batch en exporteer steeds voordat je de volgende maakt.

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
