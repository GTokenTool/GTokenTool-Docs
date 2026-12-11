---
description: Standard innovativo adottato in tutto il mondo, si scambia senza swap e il raffreddamento tra le operazioni blocca i bot di front-running.
---

# Token ERC-314

## Video tutorial

{% embed url="https://youtu.be/EJruZv9vP_w" %}

## 1. Introduzione

Il protocollo 314 è un nuovo standard di token sperimentale: nasce per abbattere le commissioni elevate e il giro di approvazioni che di solito accompagna ogni scambio. A differenza degli swap tradizionali, con il 314 vale la regola "trasferire è scambiare".

* Comprare: mandi BNB all'indirizzo del contratto e ricevi i token
* Vendere: mandi i token all'indirizzo del contratto e ricevi BNB
* Raffreddamento: ogni utente può fare una sola operazione ogni 30 secondi
* Pool bloccata: nell'intervallo di blocchi impostato il team non può ritirare la liquidità

## 2. Passaggi

Nota: prima installa l'estensione MetaMask, la guida è qui: [https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)

### (1) Connetti il portafoglio

Entra nella pagina di creazione: [https://token.gtokentool.com/#/](https://token.gtokentool.com/#/), clicca in alto a destra, connetti MetaMask e passa alla rete principale (qui l'esempio usa la testnet di BSC).

Nota: la chain predefinita è quella su cui si trova il portafoglio.

Fatto questo vedrai il tuo "indirizzo del portafoglio", come nell'immagine:

<figure><img src="https://lh7-us.googleusercontent.com/2gNL5Tmk66SC-5n-yP0q19PqA9mMByVVBFVPL06RtlpuPGp4dEzc1c7pNFsAV9SFE-9jfi-XGST3CXL4XZ524Jd2rHHPLsjaObZ-2doNmmVO4DZvMmjZDrlrcwKdYdLDnH4a9hUHSpjFIUreeHG3dF4" alt=""><figcaption><p>Connetti il portafoglio</p></figcaption></figure>

### (2) Scegli la modalità del token

Clicca il menu a tendina e scegli "ERC314".

<figure><img src="https://lh7-us.googleusercontent.com/qvc8KnVqywG9WzZDdcABeWpjHI5qO6CEHBQbDGj4r3lxOMc7HRcIUpQeqBqp-OecfoB6W6m2fbnxEX1OuJfHmIPE1PKqx_9oI9DZGUrUTJfRWHC-2dmQi6oOytQRWcorwnctEYmX3mEAlXYV5Pd4PlI" alt=""><figcaption><p>Scegli ERC314</p></figcaption></figure>

### (3) Compila i dati del token

Compila i campi uno dopo l'altro: immaginiamo di creare un token chiamato "G TOKEN", i valori sono questi:

* **Nome completo del token:** &#x47; TOKEN
* **Simbolo del token:** &#x47; T
* **Decimali:** &#x31;8 (cifre dopo la virgola)
* **Offerta totale:** &#x31;0000 (quantità di token)
* **Commissione marketing (%):** &#x32; (numero intero)
* **Commissione di burn (%):** &#x32; (numero intero)
* **Indirizzo del portafoglio marketing:** &#x30;x89ed16F6BCb78d05d38E4765C10CF89e2a782D77
* **Saldo di token per la liquidità:** &#x32;000 (quanti token mettere nella pool, senza superare l'offerta totale)
* **Blocco per N ore:** &#x33;7025
* **Commissione per i dividendi ai possessori (%):** &#x33; (numero intero)
* **Quantità minima per ricevere i dividendi:** &#x31;000
* **Burn della pool per ora (‰):** &#x35;

<figure><img src="https://lh7-us.googleusercontent.com/8b8YwuccKdRGR7aP1j0k-ae-xjdyBDw7Ylspd1UZQxkG86WRUVu49i5MNrK_ELZVMN3nT9rgsuXcSGAar794UxHt2rLLULRwZ9ovb1BLUmQFREvBTo2qtaAOWrej4rQOCxFalzf9LgOJfAACh_KEaHk" alt="" width="563"><figcaption><p>Compila i dati del token</p></figcaption></figure>

Quando hai finito clicca "`Crea token`", paga il gas e il token è pronto.

## Domande frequenti

### D: Perché si può trasferire ma non scambiare?

**R:** Il token appena creato si può solo trasferire, non scambiare. Perché sia scambiabile devi creare una pool di liquidità su PancakeSwap. Guida: [https://docs.gtokentool.com/qu-zhong-xin-hua-jiao-yi/create-liquidity](https://docs.gtokentool.com/qu-zhong-xin-hua-jiao-yi/create-liquidity)

### D: In che token paga i dividendi il portafoglio marketing?

**R:** Portafoglio marketing e dividendi ai possessori pagano nella moneta usata per il gas sulla chain: BNB sulla BNB Chain.

### D: Se rinuncio ai permessi, le funzioni del portafoglio marketing restano?

**R:** Se portafoglio marketing e portafoglio dei permessi sono lo stesso, rinunciare ai permessi non toglie le funzioni marketing: puoi comunque aggiungere e togliere liquidità e gestire la pool.

### D: Come si calcola il prezzo iniziale del token?

**R:** Prezzo iniziale = "saldo di token per la liquidità" : "quantità di BNB del primo invio".

### D: Con il protocollo 314 posso scambiare o accoppiare USDT o WBNB?

**R:** No: con il protocollo 314 si scambia solo in BNB.

### D: Perché Ave non mostra il grafico a candele?

**R:** Ave ha un ritardo: dopo aver aggiunto la pool servono alcune transazioni prima che il grafico compaia.

### Connettiti a GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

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
