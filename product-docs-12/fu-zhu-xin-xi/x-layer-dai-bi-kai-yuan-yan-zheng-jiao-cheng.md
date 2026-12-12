---
description: "Een X Layer-token open source verifiëren in de OKLink-explorer"
---

# X Layer-token open source verifiëren

**[Tool openen](https://www.gtokentool.com/nl/managetokens?chainId=196)** <!-- tool-cta -->

Veel mensen hebben met GTokenTool een token gemaakt en weten dan niet hoe ze het open source moeten publiceren. Deze handleiding laat zien hoe je een token op X Layer (de OK-keten) open source verifieert.

## **Wat is open source?** <a href="#shen-me-shi-kai-yuan" id="shen-me-shi-kai-yuan"></a>

Open source betekent dat je de volledige code van het tokencontract toont, zodat iedereen die in een block explorer kan bekijken. Zo zie je meteen of er een achterdeur in de code zit. Open source publiceren is er dus ook om gebruikers vertrouwen te geven.

## **Een X Layer-token open source publiceren** <a href="#ru-he-kai-yuan" id="ru-he-kai-yuan"></a>

### **1. Ga naar de pagina voor tokenbeheer** Eerst open je de pagina voor tokenbeheer: [https://www.gtokentool.com/managetokens?chainId=196](https://www.gtokentool.com/managetokens?chainId=196)

Kies op die pagina de keten X Layer en verbind je wallet.

<figure><img src="../.gitbook/assets/en-aux-xlayer-manage-tokens.png" alt=""><figcaption><p>Verbind je wallet en kies de keten X Layer</p></figcaption></figure>

### **2. Kies het token en open de console**

### **3. Klik op «Naar block explorer»**

### **4. Klik op «Contract»**

### **5. Klik op «Contract verifiëren»**

### 6. Vul de bijbehorende parameters in

**Contractadres:** voer het contractadres van het token in.

**Compilertype:** Solidity(SingleFile)

**Compilerversie:** v0.8.6+commit.11564f7e

Klik daarna op «`Volgende`».

<figure><img src="../.gitbook/assets/en-aux-xlayer-verify-parameters.png" alt=""><figcaption><p>Vul de bijbehorende parameters in</p></figcaption></figure>

### 7. Kies de juiste parameters

**Optimalisatie:** Ja

**Runs:** 200

**Via IR:** Nee

**Licentietype:** MIT License (MIT)

**VM-versie:** default

<figure><img src="../.gitbook/assets/en-aux-xlayer-verify-compiler-options.png" alt=""><figcaption><p>Kies de juiste parameters</p></figcaption></figure>

### 8. Kopieer de broncode

Ga terug naar de console en klik op «`Broncode kopiëren`».

<figure><img src="../.gitbook/assets/Snipaste_2025-09-09_19-43-21.png" alt=""><figcaption><p>Broncode kopiëren</p></figcaption></figure>

Plak de gekopieerde code op de open source-pagina.

<figure><img src="../.gitbook/assets/en-aux-xlayer-verify-source-code.png" alt=""><figcaption><p>Plak de broncode van het contract</p></figcaption></figure>

### 9. Klik op «Verzenden»

<figure><img src="../.gitbook/assets/en-aux-xlayer-verify-submit.png" alt=""><figcaption><p>Klik op «Verzenden»</p></figcaption></figure>

Na een korte tijd is het token open source.

<figure><img src="../.gitbook/assets/Snipaste_2025-09-09_19-47-41.png" alt=""><figcaption><p>Open source publiceren gelukt</p></figcaption></figure>

Klik op het contractadres en daarna op «`Contract`»; je ziet dan dat het contract open source is.

<figure><img src="../.gitbook/assets/en-aux-xlayer-contract-verified.png" alt=""><figcaption><p>De broncode van het contract is geverifieerd</p></figcaption></figure>

### Verbind met GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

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
