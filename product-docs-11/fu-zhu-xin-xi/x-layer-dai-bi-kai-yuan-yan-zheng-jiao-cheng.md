---
description: Verificare e pubblicare il codice sorgente del token X Layer su OKLink
---

# Guida alla verifica del codice sorgente aperto dei token X Layer

Molti, dopo aver creato un token su GTokenTool, non sanno come pubblicarne il codice sorgente. Questa guida spiega passo per passo come eseguire la verifica del codice sorgente aperto per i token X Layer (la chain OK).

## **Che cosa significa pubblicare il codice sorgente?** <a href="#shen-me-shi-kai-yuan" id="shen-me-shi-kai-yuan"></a>

Pubblicare il codice significa mostrare per intero il codice del contratto del token: chiunque può leggerlo dal block explorer e capire a colpo d'occhio se ci sono backdoor. Lo scopo è dare fiducia agli utenti.

## **Procedura per pubblicare il codice di un token X Layer** <a href="#ru-he-kai-yuan" id="ru-he-kai-yuan"></a>

### **1. Apri la pagina di gestione dei token**

Per prima cosa apri la pagina di gestione dei token: [https://www.gtokentool.com/managetokens?chainId=196](https://www.gtokentool.com/managetokens?chainId=196)

Una volta aperta, seleziona la chain X Layer e collega il portafoglio.

<figure><img src="../.gitbook/assets/en-aux-xlayer-manage-tokens.png" alt=""><figcaption><p>Collega il portafoglio e seleziona la chain X Layer</p></figcaption></figure>

### **2. Seleziona il token ed entra nella console**

### **3. Clicca «Apri il block explorer»**

### **4. Clicca «Contratto»**

### **5. Clicca «Verifica il contratto»**

### 6. Compila i parametri

**Indirizzo del contratto:** inserisci l'indirizzo del contratto del token.

**Tipo di compilatore:** Solidity(SingleFile)

**Versione del compilatore:** v0.8.6+commit.11564f7e

Fatto questo, clicca «Avanti».

<figure><img src="../.gitbook/assets/en-aux-xlayer-verify-parameters.png" alt=""><figcaption><p>Compila i parametri</p></figcaption></figure>

### 7. Seleziona i parametri

**Ottimizzazione abilitata:** Sì

**Runs:** 200

**Compilazione via IR:** No

**Tipo di licenza:** MIT License (MIT)

**Versione EVM:** default

<figure><img src="../.gitbook/assets/en-aux-xlayer-verify-compiler-options.png" alt=""><figcaption><p>Seleziona i parametri</p></figcaption></figure>

### 8. Copia il codice sorgente

Torna alla console e clicca «Copia il codice sorgente».

<figure><img src="../.gitbook/assets/Snipaste_2025-09-09_19-43-21.png" alt=""><figcaption><p>Copia il codice sorgente</p></figcaption></figure>

Una volta copiato, incollalo nella pagina di verifica.

<figure><img src="../.gitbook/assets/en-aux-xlayer-verify-source-code.png" alt=""><figcaption><p>Incolla il codice sorgente del contratto</p></figcaption></figure>

### 9. Clicca «Invia»

<figure><img src="../.gitbook/assets/en-aux-xlayer-verify-submit.png" alt=""><figcaption><p>Clicca «Invia»</p></figcaption></figure>

Dopo qualche istante la verifica va a buon fine.

<figure><img src="../.gitbook/assets/Snipaste_2025-09-09_19-47-41.png" alt=""><figcaption><p>Codice pubblicato con successo</p></figcaption></figure>

Clicca l'indirizzo del contratto e poi «Contratto»: vedrai che il codice risulta verificato.

<figure><img src="../.gitbook/assets/en-aux-xlayer-contract-verified.png" alt=""><figcaption><p>Codice sorgente del contratto verificato</p></figcaption></figure>

## Connettiti a GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Community Telegram**: [Entra nel gruppo ufficiale](https://t.me/gtokentool)
* **Twitter (X)**: [Segui le novità](https://x.com/gtokentool)
* **Documentazione ufficiale**: [Consulta la documentazione GitBook](https://docs.gtokentool.com/)
* **Codice open source**: [Visita il repository GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video tutorial**: [Iscriviti al canale YouTube](https://www.youtube.com/@GTokenTool)

> **Avviso sui rischi ed esclusione di responsabilità**
>
> GTokenTool si riserva il diritto di modificare, cambiare o annullare questo avviso in qualsiasi momento, a sua esclusiva discrezione e per qualsiasi motivo, senza preavviso.
>
> Le informazioni sopra riportate sono solo di riferimento; GTokenTool non fornisce alcuna raccomandazione o garanzia su asset virtuali, prodotti o promozioni su questa piattaforma. Il prezzo degli asset virtuali è molto volatile e investire o negoziare asset virtuali comporta rischi elevati. **Investi con prudenza.**
