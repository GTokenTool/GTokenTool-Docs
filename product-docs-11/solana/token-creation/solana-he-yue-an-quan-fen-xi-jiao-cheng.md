---
description: Senza collegare il portafoglio, inserisci l'indirizzo del token e vedi autorità, metadati, concentrazione delle posizioni e pool di liquidità.
---

# Analisi di sicurezza di un token Solana

Lo strumento di analisi di sicurezza legge autorità, concentrazione delle posizioni, pool di liquidità e dati di base di un token Solana, segnalando i punti a rischio. Va bene come primo controllo prima di comprare o di avviare una collaborazione, ma le conclusioni importanti vanno sempre verificate on-chain o sulle fonti ufficiali del progetto.

La funzione è gratuita e non richiede di collegare il portafoglio. Il risultato è indicativo e non costituisce un consiglio di investimento.

## Preparativi

1. L'indirizzo del contratto del token da analizzare. Prendilo dai canali ufficiali del progetto e, prima di leggere il risultato, controlla di non averlo copiato male.
2. Nessun portafoglio da collegare e nessun costo.

## Procedura

### 1. Apri la pagina dell'analisi e scegli la rete giusta

Tra gli strumenti Solana di GTokenTool apri "Analisi di sicurezza del contratto" (nel menu di gestione token a destra, "Rischio di sicurezza del contratto"). Verifica che in alto a destra la rete sia **Solana Mainnet** (mainnet). La funzione è utilizzabile anche senza collegare il portafoglio.

<figure><img src="../../.gitbook/assets/en-soltokb-audit-page.png" alt=""><figcaption><p>Scelta della rete corretta</p></figcaption></figure>

### 2. Inserisci l'indirizzo del token e clicca "Analizza"

Incolla l'indirizzo del contratto da controllare nel campo "Indirizzo del token", poi clicca "Analizza".

<figure><img src="../../.gitbook/assets/en-soltokb-audit-analyze.png" alt=""><figcaption><p>Inserimento del token e avvio dell'analisi</p></figcaption></figure>

### 3. Leggi i dati di base e l'analisi dei rischi

A analisi completata la pagina mostra, nell'ordine:

**Dati di base**: nome, simbolo, indirizzo del contratto, supply totale, blockchain di appartenenza, decimali, modalità del token (per esempio SPL Token 2022), indirizzo del creatore e descrizione. Controlla che nome, simbolo, supply, decimali e tipo di programma corrispondano alle informazioni ufficiali. Un'icona identica non basta a dimostrare che il token è lo stesso.

**Analisi dei rischi**: in alto a destra il riepilogo del numero di voci "Sicuro" e "A rischio", sotto il dettaglio di ogni controllo, con l'etichetta "Sicuro" o "A rischio":

* **Contratto open source**: il programma del token è distribuito on-chain e dopo l'emissione non si può modificare.
* **Autorità di mint**: se l'autorità è ancora attiva, il creatore può mintare nuovi token in qualsiasi momento.
* **Autorità di congelamento**: se l'autorità è ancora attiva, il creatore può congelare qualsiasi account che possiede il token.
* **Metadati modificabili**: se i metadati sono ancora modificabili, nome, simbolo o icona possono cambiare in futuro.
* **Quota dei primi 10 possessori**: la percentuale complessiva dei primi 10 indirizzi. Se è alta, la concentrazione è elevata e una vendita consistente può far crollare il prezzo.

<figure><img src="../../.gitbook/assets/en-soltokb-audit-risk.png" alt=""><figcaption><p>Dati di base e analisi dei rischi</p></figcaption></figure>

### 4. Leggi pool di liquidità e distribuzione delle posizioni

Scorri più in basso:

**Pool di liquidità**: elenca i pool del token e la loro liquidità. Se non ci sono pool compare "Nessun dato".

**Distribuzione delle posizioni**: mostra il numero di indirizzi che possiedono il token, la quota dei primi 10, e per ciascuno dei primi 10 la posizione, l'indirizzo, la percentuale e la quantità posseduta.

<figure><img src="../../.gitbook/assets/en-soltokb-audit-holders.png" alt=""><figcaption><p>Pool di liquidità e distribuzione delle posizioni</p></figcaption></figure>

## Come leggere il risultato

* Quando le autorità di mint, congelamento e metadati sono ancora attive, chi possiede il token può ancora cambiarne la supply, congelare account o modificare i metadati. La pagina lo segnala: i token mintabili e con aliquota modificabile sono più rischiosi, perché per esempio un'aliquota di vendita portata al 99% trasforma il token in un "honeypot" impossibile da vendere, e lo stesso vale per il mint.
* Più alta è la quota dei primi 10 possessori, più le posizioni sono concentrate e maggiore è l'effetto sul prezzo delle vendite dei grandi possessori.
* Lo strumento fa solo un primo controllo: il risultato è indicativo e non è un consiglio di investimento. Le conclusioni importanti vanno verificate su un esploratore di blocchi o sulle fonti ufficiali del progetto.

## Domande frequenti

### D: Serve collegare il portafoglio per usare l'analisi di sicurezza?

**R:** No, basta inserire l'indirizzo del token.

### D: L'analisi di sicurezza è a pagamento?

**R:** No, la pagina indica la commissione di servizio come "Gratis".

### D: Se il risultato dice "Sicuro" posso comprare senza pensieri?

**R:** No. L'analisi serve solo come primo controllo dei rischi e non è un consiglio di investimento: le conclusioni importanti vanno verificate on-chain o sulle fonti ufficiali.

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
