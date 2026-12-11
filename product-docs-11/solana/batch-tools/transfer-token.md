---
description: "Invio in blocco su Solana: con una sola firma mandi SOL o token SPL a più indirizzi diversi."
---

# Inviare token in blocco su Solana

Lo strumento di invio in blocco di GTokenTool serve a mandare SOL o token SPL da **un solo portafoglio** a più indirizzi: scegli il token, incolli o carichi gli indirizzi con le quantità, confermi e firmi un invio dopo l'altro. È la strada più rapida per airdrop, distribuzione di premi e spostamenti tra più indirizzi.

La commissione di servizio è di **0.004 SOL per invio**. Ogni invio può contenere al massimo **19** indirizzi se mandi SOL e **8** se mandi token SPL: con liste più lunghe la transazione viene spezzata in più invii e devi firmare più volte.

## Video tutorial

{% embed url="https://youtu.be/ohBvBowS-yQ" %}

## Preparativi

1. Un portafoglio Solana ([come installare Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. I SOL o i token SPL da inviare e l'elenco degli indirizzi di destinazione.
3. Abbastanza SOL nel portafoglio: oltre alla commissione di servizio servono le commissioni di rete e, se l'indirizzo di destinazione è nuovo, circa **0.001 SOL** di rent per l'account che riceve SOL.
4. Rete **Mainnet (Main)**. Negli screenshot dimostrativi il pulsante può apparire come "Connect" senza portafoglio collegato: nell'uso reale collega il portafoglio e scegli la mainnet.

## Procedura

### 1. Apri l'invio in blocco e collega il portafoglio

Apri la pagina: [https://sol.gtokentool.com/zh-CN/batchTool/batchTransfer](https://sol.gtokentool.com/zh-CN/batchTool/batchTransfer)

In alto a destra scegli **Solana Mainnet** e clicca "Connect" per collegare il portafoglio. Una volta collegato, nella sezione di riepilogo vedi anche il saldo.

<figure><img src="../../.gitbook/assets/en-solliq-batch-transfer-form.png" alt="Modulo di invio in blocco"><figcaption><p>Modulo di invio in blocco (asset da inviare / indirizzi / conferma)</p></figcaption></figure>

### 2. Scegli l'asset da inviare

Nel campo dell'asset inserisci l'indirizzo mint del token; **se lo lasci vuoto invii SOL**. Appena inserito vedi il saldo corrispondente. Sono supportati anche i token SPL Token-2022 con commissione.

La pagina ricorda due cose: un indirizzo nuovo che riceve SOL per la prima volta occupa circa **0.001 SOL** di rent, e conviene mandare almeno **0.002 SOL**, altrimenti il saldo può essere troppo basso per usare l'indirizzo.

### 3. Inserisci indirizzi e quantità

Nell'area degli indirizzi scrivi una riga per destinatario, in questo formato:

```
indirizzo,quantità
```

Puoi anche inserire solo gli indirizzi e poi cliccare "Compila quantità" per aggiungere gli importi in un colpo solo. Le opzioni disponibili:

* **Carica file**: importa un elenco di indirizzi oppure righe "indirizzo,quantità"
* **Svuota**: cancella quello che hai scritto
* **+ Indirizzo casuale**: genera indirizzi di esempio (per un invio reale sostituiscili con quelli veri)

Il sistema elimina i duplicati e mostra quanti indirizzi restano. Il riepilogo a destra somma il totale necessario, il saldo e il numero di indirizzi.

### 4. Compila le quantità (facoltativo)

Cliccando "Compila quantità" puoi scegliere:

* **Importo fisso**: la stessa quantità per tutti gli indirizzi
* **Casuale in un intervallo**: un importo casuale tra minimo e massimo per ogni indirizzo

<figure><img src="../../.gitbook/assets/en-solliq-batch-transfer-fill-same.png" alt="Compilazione automatica a importo fisso"><figcaption><p>Compilazione automatica: importo fisso</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solliq-batch-transfer-fill-range.png" alt="Compilazione automatica casuale per intervallo"><figcaption><p>Compilazione automatica: casuale in un intervallo</p></figcaption></figure>

### 5. Controlla e invia

Quando il riepilogo a destra torna, usa il pulsante di invio accanto a "Connect" (a portafoglio collegato diventa l'invio della transazione). Il portafoglio chiede la conferma: firma un invio alla volta.

* SOL: massimo 19 indirizzi per invio
* SPL: massimo 8 indirizzi per invio

Se gli indirizzi superano il limite di un singolo invio, devi firmare più transazioni. Al termine la pagina mostra l'esito.

{% hint style="info" %}
Chiavi private e firme restano nel browser: la piattaforma non le memorizza. Se vuoi stare più tranquillo, usa un portafoglio nuovo con pochi fondi.
{% endhint %}

## Risultato e cose da sapere

* Se la pagina segnala l'esito positivo e su [Solscan](https://solscan.io) trovi la transazione tramite hash o indirizzo di destinazione, quel gruppo è andato on-chain.
* Commissioni e limiti fanno fede come indicato in fondo alla pagina (ora 0.004 SOL per invio; 19 indirizzi con SOL, 8 con SPL).
* Un indirizzo nuovo che riceve SOL occupa rent: con importi troppo bassi rischia di non poter più inviare transazioni.

## Domande frequenti

### D: Posso mandare importi diversi a ogni indirizzo?

**R:** Sì. Scrivi una riga `indirizzo,quantità` per ciascuno, oppure usa "Casuale in un intervallo" per generare importi diversi.

### D: Come importo gli indirizzi?

**R:** Puoi incollarli a mano oppure cliccare "Carica file". Vanno bene sia un elenco di soli indirizzi sia righe "indirizzo,quantità".

### D: Indirizzi e saldo sono giusti, perché l'invio fallisce?

**R:** Nella maggior parte dei casi dipende dal nodo o da un calo di rete. Cambia nodo, aggiorna la pagina e riprova; controlla anche che i SOL bastino per commissione di servizio e commissioni di rete.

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
