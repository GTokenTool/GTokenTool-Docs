---
description: Con l'autorità di congelamento puoi congelare o scongelare singoli account di possessori oppure interi elenchi in blocco.
---

# Congelare un account Solana

Lo strumento di congelamento permette al team che detiene l'autorità di congelamento (freeze authority) di bloccare gli account del token di determinati utenti. Un account congelato non può ricevere né inviare quel token: è l'equivalente on-chain di una blacklist. In qualsiasi momento puoi anche scongelarlo. Funziona con i token SPL e Token-2022.

Usi tipici: bloccare asset rubati in caso di hack o furto, per impedirne l'ulteriore trasferimento; limitare le azioni di utenti malevoli e bot sul token del progetto. Lo strumento gestisce un singolo indirizzo oppure, dopo aver filtrato i possessori, esegue l'operazione in blocco.

## Preparativi

1. L'autorità di congelamento deve essere stata mantenuta in creazione e il portafoglio collegato deve essere quello che la detiene. Se l'autorità è già stata rinunciata, la funzione non è disponibile.
2. L'indirizzo di destinazione da congelare (o scongelare): può essere un indirizzo di portafoglio che possiede il token o un token account.
3. Abbastanza SOL nel portafoglio per commissioni e costi di rete. Il riepilogo operazioni a destra mostra il costo dell'operazione (negli screenshot: 0.05 SOL per un congelamento singolo, 0.0001 SOL per indirizzo in blocco; fa fede quanto mostra la pagina).

## Procedura

### 1. Apri la pagina di congelamento e collega il portafoglio

Apri la pagina di congelamento account: [https://sol.gtokentool.com/zh-CN/Token/management/actions/freeze](https://sol.gtokentool.com/zh-CN/Token/management/actions/freeze)

Collega il portafoglio e scegli il nodo **Main** (mainnet).

<figure><img src="../../.gitbook/assets/en-soltok-freeze-connect-modal.png" alt=""><figcaption><p>Connessione del portafoglio e scelta della rete</p></figcaption></figure>

### 2. Scegli il tipo di operazione: singola o in blocco

In alto ci sono due modalità: "Congela / scongela" per un solo indirizzo e "Congela / scongela in blocco" per filtrare i possessori e operare su più account insieme (vedi il passo 4).

Per l'operazione singola clicca "Congela / scongela": serve a congelare o scongelare un portafoglio o un token account. Un account congelato non può ricevere né inviare quel token.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-single.png" alt=""><figcaption><p>Congelamento singolo</p></figcaption></figure>

### 3. Inserisci l'indirizzo ed esegui "Congela" o "Scongela"

Inserisci prima l'indirizzo del token in "Indirizzo del token". Dopo il caricamento, il riepilogo a destra mostra l'indirizzo dell'autorità di congelamento e se il portafoglio collegato la possiede (si può proseguire solo se compare "Il portafoglio attuale possiede l'autorità").

<figure><img src="../../.gitbook/assets/en-soltok-freeze-token.png" alt=""><figcaption><p>Inserimento dell'indirizzo del token</p></figcaption></figure>

Poi, in "Indirizzo dell'operazione", completa in ordine:

1. **Tipo di indirizzo**: scegli "Indirizzo del portafoglio che possiede il token" o "Indirizzo del token account".
2. **Indirizzo**: inserisci l'indirizzo su cui operare.
3. **Azione**: scegli "Congela" o "Scongela".

Fatto questo, il riepilogo a destra mostra simbolo del token, saldo dell'indirizzo di destinazione e stato di congelamento. Controllato che sia tutto corretto, clicca il pulsante a destra e conferma la transazione nel portafoglio.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-target.png" alt=""><figcaption><p>Scelta del tipo di indirizzo, inserimento dell'indirizzo e scelta dell'azione</p></figcaption></figure>

### 4. Congelamento e scongelamento in blocco

Se devi gestire più indirizzi in una volta, clicca "Congela / scongela in blocco": prima filtra gli indirizzi che possiedono il token, poi congela o scongela insieme gli account selezionati.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-bulk.png" alt=""><figcaption><p>Congelamento in blocco</p></figcaption></figure>

**① Inserisci l'indirizzo del token**: come nell'operazione singola, inserisci prima l'indirizzo del token.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-bulk-token.png" alt=""><figcaption><p>Inserimento dell'indirizzo del token</p></figcaption></figure>

**② Scegli tipo di indirizzo e azione**: come tipo puoi scegliere "Indirizzo del portafoglio che possiede il token" o "Indirizzo del token account"; come azione "Congela" o "Scongela".

<figure><img src="../../.gitbook/assets/en-soltok-freeze-bulk-type.png" alt=""><figcaption><p>Scelta del tipo di indirizzo e dell'azione</p></figcaption></figure>

**③ Imposta i filtri (facoltativo)**: puoi indicare il "Valore della posizione" (≥ quanti SOL) e il "Saldo del token" (≥ quanto). Il valore della posizione viene convertito in quantità di token al prezzo corrente; se compili entrambi i campi, restano gli indirizzi che soddisfano almeno uno dei due.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-bulk-filters.png" alt=""><figcaption><p>Valore della posizione e saldo del token, facoltativi</p></figcaption></figure>

**④ Compila la whitelist (facoltativo)**: un indirizzo di portafoglio per riga. Gli indirizzi in whitelist non vengono congelati.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-bulk-allowlist.png" alt=""><figcaption><p>Whitelist (esclusioni)</p></figcaption></figure>

**⑤ Genera l'elenco da congelare**: clicca "Cerca gli indirizzi che possiedono il token": gli indirizzi che rispettano i criteri finiscono nella "blacklist" e la pagina mostra quanti sono. Controllali uno per uno, poi invia l'operazione in blocco e conferma la transazione nel portafoglio.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-bulk-query.png" alt=""><figcaption><p>Ricerca degli indirizzi e generazione dell'elenco da congelare</p></figcaption></figure>

## Risultato e cose da sapere

* A operazione conclusa, reinserisci l'indirizzo nell'operazione singola e controlla lo "Stato di congelamento" a destra per verificare l'esito.
* Il congelamento riguarda solo gli account coinvolti e non tocca la circolazione complessiva del token.
* Prima di un congelamento in blocco controlla con attenzione blacklist e whitelist, per non bloccare utenti normali. Un account congelato per errore si ripristina con "Scongela".

## Domande frequenti

### D: Cos'è la funzione di blacklist (congelamento)?

**R:** Congelare un account significa limitarne temporaneamente l'invio e la ricezione di quel token. Un account congelato non può ricevere il token né trasferirlo o scambiarlo, finché non viene scongelato.

### D: Chi può congelare gli account?

**R:** Solo il portafoglio che detiene l'autorità di congelamento (freeze) del token.

### D: Un account congelato può ancora ricevere il token?

**R:** No. Un account congelato non può né ricevere né inviare quel token.

### D: Come si scongela un account?

**R:** Il portafoglio che detiene l'autorità di congelamento può avviare lo scongelamento in qualsiasi momento da questa pagina: basta scegliere "Scongela" come azione.

### D: Il congelamento influisce sulla circolazione normale del token?

**R:** Riguarda solo gli account congelati e non tocca la circolazione complessiva del token.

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
