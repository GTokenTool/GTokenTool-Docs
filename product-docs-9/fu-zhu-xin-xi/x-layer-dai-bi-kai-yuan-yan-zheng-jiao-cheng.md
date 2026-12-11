---
description: "X-Layer-Token im OKLink-Explorer verifizieren und den Quellcode offenlegen."
---

# X-Layer-Token verifizieren

Viele erstellen ihren Token mit GTokenTool und wissen dann nicht, wie sie den Code offenlegen. Diese Anleitung zeigt die Verifizierung für einen X-Layer-Token (OK-Chain).

## **Was heißt hier Open Source?** <a href="#shen-me-shi-kai-yuan" id="shen-me-shi-kai-yuan"></a>

Open Source heißt hier: Der komplette Token-Vertragscode liegt offen, jeder kann ihn im Block-Explorer lesen – so sieht man sofort, ob eine Hintertür drinsteckt. Genau darum geht es: Nutzer sollen sich sicher fühlen.

## **X-Layer-Token verifizieren – Schritt für Schritt** <a href="#ru-he-kai-yuan" id="ru-he-kai-yuan"></a>

### **1. Zur Token-Verwaltung gehen**

Zuerst in die Token-Verwaltung: [https://www.gtokentool.com/managetokens?chainId=196](https://www.gtokentool.com/managetokens?chainId=196)

Dort die X-Layer-Chain wählen und die Wallet verbinden.

<figure><img src="../.gitbook/assets/en-aux-xlayer-manage-tokens.png" alt=""><figcaption><p>Wallet verbinden und die X-Layer-Chain wählen</p></figcaption></figure>

### **2. Token auswählen und das Dashboard öffnen**

### **3. Auf „Block-Explorer öffnen“ klicken**

### **4. Auf „Vertrag“ klicken**

### **5. Auf „Vertrag verifizieren“ klicken**

### 6. Die passenden Parameter eintragen

**Vertragsadresse:** Token-Vertragsadresse eintragen.

**Compiler-Typ:** Solidity (SingleFile)

**Compiler-Version:** v0.8.6+commit.11564f7e

Danach auf „`Weiter`“ klicken.

<figure><img src="../.gitbook/assets/en-aux-xlayer-verify-parameters.png" alt=""><figcaption><p>Die passenden Parameter eintragen</p></figcaption></figure>

### 7. Die passenden Optionen wählen

**Optimierung aktiviert:** Ja

**Runs:** 200

**Auf IR basierend:** Nein

**Lizenz:** MIT License (MIT)

**EVM-Version:** default

<figure><img src="../.gitbook/assets/en-aux-xlayer-verify-compiler-options.png" alt=""><figcaption><p>Die passenden Optionen wählen</p></figcaption></figure>

### 8. Quellcode kopieren

Zurück ins Dashboard und auf „`Quellcode kopieren`“ klicken.

<figure><img src="../.gitbook/assets/Snipaste_2025-09-09_19-43-21.png" alt=""><figcaption><p>Quellcode kopieren</p></figcaption></figure>

Den kopierten Code in die Verifizierungsseite einfügen.

<figure><img src="../.gitbook/assets/en-aux-xlayer-verify-source-code.png" alt=""><figcaption><p>Vertrags-Quellcode einfügen</p></figcaption></figure>

### 9. Auf „Absenden“ klicken

<figure><img src="../.gitbook/assets/en-aux-xlayer-verify-submit.png" alt=""><figcaption><p>Auf „Absenden“ klicken</p></figcaption></figure>

Nach kurzer Wartezeit ist der Code offengelegt.

<figure><img src="../.gitbook/assets/Snipaste_2025-09-09_19-47-41.png" alt=""><figcaption><p>Erfolgreich verifiziert</p></figcaption></figure>

Vertragsadresse anklicken und auf „`Vertrag`“ gehen – dort steht der Quellcode offen.

<figure><img src="../.gitbook/assets/en-aux-xlayer-contract-verified.png" alt=""><figcaption><p>Vertrags-Quellcode verifiziert</p></figcaption></figure>

## Verbinde dich mit GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram**: [offizielle Gruppe beitreten](https://t.me/gtokentool)
* **Twitter (X)**: [Neuigkeiten folgen](https://x.com/gtokentool)
* **Offizielle Doku**: [GitBook-Dokumentation](https://docs.gtokentool.com/)
* **Open Source**: [GitHub-Repository](https://github.com/GTokenTool/GTokenTool-Docs)
* **Videotutorials**: [YouTube-Kanal abonnieren](https://www.youtube.com/@GTokenTool)

> **Risikohinweis und Haftungsausschluss**
>
> GTokenTool behält sich das Recht vor, diese Ankündigung jederzeit und aus beliebigem Grund zu ändern, zu ersetzen oder zu widerrufen, ohne vorherige Ankündigung.
>
> Die Angaben dienen nur zur Information; GTokenTool empfiehlt keine virtuellen Assets, Produkte oder Aktionen dieser Plattform und übernimmt dafür keine Garantie. Virtuelle Assets schwanken stark; Investieren und Handeln birgt hohe Risiken. **Investiere vorsichtig.**
