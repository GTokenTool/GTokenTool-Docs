---
description: Incolla l'indirizzo del contratto e l'ABI per leggere e scrivere su qualsiasi metodo, una volta sola o in ripetizione.
---

# Chiamate ai contratti: incolla l'ABI e leggi o scrivi su qualsiasi contratto

Incolla indirizzo del contratto e ABI: la pagina elenca da sola tutti i metodi leggibili e scrivibili. Per i metodi di lettura basta inserire i parametri e leggere, senza firma; per quelli di scrittura puoi impostare numero di esecuzioni e intervallo: 1 è una chiamata singola, N ripete la chiamata N volte in ordine.

## Preparativi

1. Apri lo strumento Chiamate ai contratti: [https://www.gtokentool.com/tool/call?chainId=56](https://www.gtokentool.com/tool/call?chainId=56) e nella barra in alto seleziona la rete del contratto.
2. Prepara l'indirizzo del contratto e **l'ABI in formato JSON**: nella scheda Contract del block explorer puoi copiarla intera, senza modificarne la formattazione.
3. I metodi di sola lettura non richiedono il portafoglio; per scrivere devi connettere il portafoglio (una conferma per transazione) oppure inserire la chiave privata in locale (senza conferma per transazione), con moneta nativa sufficiente per il gas.

## Passaggi

### 1. Inserisci indirizzo e ABI e clicca analizza

Nella scheda "Contratto e ABI" inserisci l'indirizzo, incolla l'ABI e clicca `Analizza l'ABI`. A analisi riuscita compare `Metodi leggibili X · metodi scrivibili Y`; i contratti già analizzati finiscono nel menu "Contratti salvati" del browser, così la volta dopo basta sceglierli.

<figure><img src="../../.gitbook/assets/en-tool-call-abi.png" alt=""><figcaption><p>Incolla l'ABI e ottieni il numero di metodi leggibili e scrivibili</p></figcaption></figure>

### 2. Scegli il metodo da chiamare

La scheda "Scegli il metodo" divide i metodi in due gruppi, lettura e scrittura, e sui pulsanti c'è la firma completa, per esempio `balanceOf(address)`, `transfer(address,uint256)`.

<figure><img src="../../.gitbook/assets/en-tool-call-methods.png" alt=""><figcaption><p>Metodi di lettura e di scrittura in due gruppi</p></figcaption></figure>

### 3. Inserisci i parametri e leggi

Scelto un metodo di lettura, compila i parametri seguendo i campi (gli array si separano con la virgola) e clicca `Leggi`. Il risultato compare nella scheda "Risultato": `1 chiamata: 1 riuscita · 0 fallite`, con numero della chiamata, stato e valore restituito.

<figure><img src="../../.gitbook/assets/en-tool-call-read.png" alt=""><figcaption><p>Dopo la lettura di balanceOf torna il valore uint256 originale</p></figcaption></figure>

Il valore restituito è quello grezzo on-chain, senza conversione per i decimali: un saldo ERC-20 va diviso per `10^decimals`, quindi il numero dell'immagine va diviso per 10^18 per ottenere la quantità di token.

### 4. Metodi di scrittura: imposta numero e intervallo

Scelto un metodo di scrittura compare in più la scheda "Modalità di chiamata": in `Numero di chiamate` 1 è una singola chiamata, il massimo è 50; in `Intervallo tra i cicli (ms)` 0 significa partire subito dopo la fine del ciclo precedente, il massimo è 60000 ms. La firma è una delle due: `Portafoglio connesso (una conferma per transazione)` oppure `Chiave privata locale (nessuna conferma per transazione)`.

<figure><img src="../../.gitbook/assets/en-tool-call-loop.png" alt=""><figcaption><p>Per i metodi di scrittura puoi impostare numero, intervallo e tipo di firma</p></figcaption></figure>

Prima di scrivere puoi cliccare `Chiamata statica (senza gas)` per fare una prova e ottenere il valore restituito o il motivo preciso del fallimento; se è tutto a posto clicca `Invia la transazione` oppure `Ripeti la transazione N volte`. Se clicchi `Stop` a metà ciclo si fermano solo i cicli successivi: le transazioni già inviate non si annullano.

## Risultati e cose da sapere

* Ogni ciclo attende la ricevuta del precedente prima di partire, quindi l'ordine è quello on-chain; se un ciclo fallisce di solito si ferma subito, per completarli tutti spunta "Continua dopo un ciclo fallito".
* Il numero di chiamate arriva a 50 e l'intervallo a 60000 ms; i valori fuori range vengono bloccati al clic.
* Le chiavi private firmano solo nella memoria della pagina, non vengono caricate né scritte nella memoria locale, e si azzerano aggiornando la pagina. Per i cicli usa solo portafogli temporanei dedicati a quell'operazione.
* Con metodi `payable`, `Importo in moneta nativa per ciclo` viene inviato a ogni transazione: numero di cicli × importo va coperto dal saldo.
* I metodi di lettura fanno sempre una lettura singola: nessuna impostazione di numero e intervallo e nessun consumo di gas.

## Domande frequenti

### D: Posso chiamare un contratto non open source e non verificato?

**R:** Sì. Lo strumento lavora solo con l'ABI e non richiede la verifica del contratto; se l'ABI non corrisponde ai metodi reali la chiamata fallisce.

### D: Perché il risultato della lettura è una lunga sequenza di cifre?

**R:** È il valore `uint256` originale. Saldi e offerta totale vanno convertiti con i decimali del token (di solito 18) per ottenere una quantità leggibile.

### D: I 50 cicli partono tutti insieme?

**R:** No. Ogni ciclo attende la ricevuta del precedente e si procede in ordine di nonce; l'intervallo regola l'attesa tra un ciclo e l'altro.

### D: La chiave privata viene caricata da qualche parte?

**R:** No. Firma solo nel browser, in locale, non viene caricata né salvata su disco e sparisce aggiornando o chiudendo la pagina; non usare portafogli con importi importanti.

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
