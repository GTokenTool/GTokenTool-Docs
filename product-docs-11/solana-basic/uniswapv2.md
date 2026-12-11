---
description: "Come creare o aggiungere liquidità su Uniswap V2: quantità dei due lati, autorizzazioni e conferma."
---

# Aggiungere / rimuovere liquidità su Uniswap V2

Uniswap V2 funziona con il modello di automated market maker (AMM): depositi due token in proporzione nel pool, ricevi i token LP e guadagni sulle commissioni di scambio. I token con dividendi, imposta sul trasferimento o meccanismi simili di solito vanno su pool V2.

## Preparativi

1. Un portafoglio EVM ([come installare MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), impostato su Ethereum.
2. ETH nel portafoglio per il gas e le due valute da mettere nel pool.
3. L'indirizzo del contratto del token e la moneta di base (ETH o una stablecoin come USDT).
4. Quantità dei due lati e prezzo iniziale già decisi.

## Passaggi

### 1. Apri la pagina dei pool di Uniswap e connetti il portafoglio

Apri [https://app.uniswap.org/pool](https://app.uniswap.org/pool).

Clicca "Pool" e poi connetti il portafoglio.

<figure><img src="../.gitbook/assets/en-solb-uniswap-pools-page.png" alt=""><figcaption><p>Apri la pagina dei pool</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-solb-uniswap-choose-wallet.png" alt=""><figcaption><p>Connetti il portafoglio</p></figcaption></figure>

### 2. Seleziona i pool V2

<figure><img src="../.gitbook/assets/en-solb-uniswap-select-v2.png" alt=""><figcaption><p>Scegli V2</p></figcaption></figure>

### 3. Crea il pool o aggiungi liquidità V2

Aperta la pagina V2 vedi le liquidità già aggiunte; se non ce ne sono compare "Nessuna liquidità trovata".

<figure><img src="../.gitbook/assets/en-solb-uniswap-v2-add.png" alt=""><figcaption><p>Crea la coppia o aggiungi liquidità V2</p></figcaption></figure>

* **Crea coppia**: crea una nuova coppia di scambio, da scegliere quando metti liquidità per la prima volta.
* **Importa pool**: importa un pool già esistente.
* **Aggiungi liquidità V2**: aggiunge liquidità a un pool che esiste già.

### 4. Scegli i token e imposta il rapporto di prezzo

Cerca il token tramite l'indirizzo del contratto e abbinalo a ETH (o a un'altra moneta di base).

<figure><img src="../.gitbook/assets/en-solb-uniswap-token-address.png" alt=""><figcaption><p>Scegli il token per indirizzo del contratto</p></figcaption></figure>

Inserisci le quantità dei due lati. Il rapporto tra le due determina il prezzo iniziale.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v2-amounts.png" alt=""><figcaption><p>Inserisci le quantità dei due lati</p></figcaption></figure>

### 5. Autorizza e conferma

Clicca "Approva" e conferma nel portafoglio; poi clicca "Fornisci" e conferma di nuovo. Fatto entrambi i passaggi, i token LP arrivano nel tuo portafoglio.

## Risultati e cose da sapere

* Aggiunta la liquidità ricevi i token LP e guadagni le commissioni della coppia in proporzione alla tua quota.
* La prima volta che metti liquidità su un token serve l'autorizzazione; i depositi successivi sullo stesso token di solito non la richiedono più.
* Ritirando la liquidità riprendi i due token secondo il rapporto del momento: le quantità possono essere diverse da quelle depositate e può esserci perdita impermanente.
* Se il pool non esiste, il primo deposito crea la coppia: controlla rapporto e prezzo iniziale prima di inviare.
* Ogni passaggio costa gas: verifica importo e indirizzo del contratto nel portafoglio prima di confermare.

## Domande frequenti

### D: Cos'è un pool di liquidità?

**R:** Sono due token bloccati in uno smart contract; i trader li usano per comprare e vendere, e chi fornisce liquidità guadagna le commissioni in proporzione alla propria quota.

### D: Che differenza c'è tra Uniswap V2 e V3?

**R:** V2 copre l'intero intervallo di prezzo e accetta qualsiasi token standard; V3 usa la liquidità concentrata ed è adatto solo ai token standard, mentre quelli con meccanismi particolari vanno su V2.

### D: Cosa succede ai miei asset dopo il deposito?

**R:** I due token entrano nel pool e tu ricevi i token LP. Il valore segue il prezzo: al riscatto riprendi i due asset in proporzione e può esserci perdita impermanente.

### D: Come si calcola la liquidità di un pool?

**R:** V2 usa `x × y = k`: il prodotto delle riserve dei due lati resta costante e ogni scambio cambia rapporto e prezzo.

### D: Posso uscire quando voglio?

**R:** Sì. Ritirare la liquidità non ha commissioni di piattaforma, paghi solo il gas, e riprendi i due token secondo il rapporto attuale.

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
