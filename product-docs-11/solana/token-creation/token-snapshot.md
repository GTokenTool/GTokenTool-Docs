---
description: Esporta gratis indirizzi e saldi dei possessori di un token Solana, filtrando per classifica o saldo minimo, senza collegare il portafoglio.
---

# Snapshot di un token Solana

Lo strumento di snapshot di GTokenTool legge la distribuzione delle posizioni di un token in un dato momento, filtra gli indirizzi secondo i criteri che imposti e li esporta in un file xlsx. È gratuito e non richiede di collegare il portafoglio.

Lo snapshot si usa spesso per distribuire un airdrop, definire il peso dei voti o la lista dei premi, ma anche per valutare la concentrazione delle posizioni e individuare i grandi possessori.

## Video tutorial

{% embed url="https://youtu.be/_0CcJeQTcHs" %}

## Preparativi

1. L'indirizzo del contratto del token da fotografare (mint address).
2. Nessun portafoglio da collegare e nessun costo.

## Procedura

### 1. Apri la pagina dello snapshot e scegli la mainnet

Apri la pagina [Snapshot del token](https://sol.gtokentool.com/zh-CN/Token/Snapshot) e scegli il nodo **Main** (mainnet). Questa funzione non richiede la connessione del portafoglio.

<figure><img src="../../.gitbook/assets/en-soltokb-snapshot-page.png" alt=""><figcaption><p>Apertura della pagina dello snapshot e scelta della mainnet</p></figcaption></figure>

### 2. Inserisci l'indirizzo del token

Incolla in "Indirizzo del token" l'indirizzo del token da fotografare. Quando viene riconosciuto, sotto compaiono nome e icona del token: verifica che sia quello giusto.

<figure><img src="../../.gitbook/assets/en-soltokb-snapshot-token.png" alt=""><figcaption><p>Inserimento dell'indirizzo e visualizzazione dei dati del token</p></figcaption></figure>

### 3. Imposta i filtri e clicca "Snapshot ora"

In "Filtri dei dati dello snapshot" scegli l'intervallo da esportare:

* **Classifica delle posizioni**: scegli TOP100, TOP500, TOP1000, TOP2000 e così via, oppure indica in "Quantità" quanti indirizzi esportare.
* **Quantità minima posseduta**: facoltativa. Se la compili, restano solo gli indirizzi con un saldo pari o superiore a quel valore.

Fatto questo, clicca "Snapshot ora".

### 4. Consulta e scarica il risultato

A snapshot completato puoi vedere i risultati in pagina e scaricare i dati (file xlsx, nome predefinito wallets.xlsx) da usare per airdrop o analisi successive.

<figure><img src="../../.gitbook/assets/image (531).png" alt=""><figcaption><p>Download dei dati dello snapshot</p></figcaption></figure>

## Risultato e cose da sapere

* Se la pagina conferma il download e ottieni il file xlsx, lo snapshot è concluso.
* I dati si riferiscono all'altezza di blocco o al momento in cui è stato generato lo snapshot: le variazioni successive delle posizioni non compaiono nel file già esportato. Per dati aggiornati rifai lo snapshot.

## Domande frequenti

### D: Quali tipi di token supporta lo strumento?

**R:** Tutti i token conformi allo standard SPL, compresi i token standard, i Token-2022 e i token con dividendi ai possessori.

### D: Quali indirizzi posso filtrare?

**R:** Puoi estrarre i primi 100–10000 possessori oppure fissare una quantità minima posseduta, per scegliere il target che ti interessa.

### D: Il risultato si può esportare?

**R:** Sì, in un file xlsx, comodo per distribuire airdrop o per analizzare il mercato.

### D: I dati dello snapshot sono precisi?

**R:** Lo snapshot fotografa una determinata altezza di blocco o un preciso momento: dopo quel momento le posizioni possono cambiare.

### D: Lo strumento di snapshot è a pagamento?

**R:** No, è gratuito.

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
