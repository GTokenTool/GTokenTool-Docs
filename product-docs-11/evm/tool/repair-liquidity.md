---
description: "Inserisci le riserve totali desiderate: il contratto aggiunge solo la differenza e riporta il pool V2 al valore scelto."
---

# Riparare la liquidità: portare un pool V2 alle riserve obiettivo

Nella riparazione della liquidità non scrivi "quanto aggiungere", ma "quanto deve avere il pool alla fine". Il contratto legge le riserve on-chain e aggiunge solo la differenza tra obiettivo e valore attuale, coniando i nuovi LP al portafoglio collegato; se l'obiettivo è inferiore alle riserve attuali la transazione viene annullata.

## Preparativi

1. Apri lo strumento Riparare la liquidità: [https://www.gtokentool.com/tool/liquidity?chainId=56](https://www.gtokentool.com/tool/liquidity?chainId=56) e nella barra in alto scegli la rete del pool.
2. Prepara l'indirizzo del token e verifica la factory del pool e la valuta sull'altro lato: in `Factory V2` puoi scegliere PancakeSwap V2 / FistSwap, in `Valuta` BNB (moneta nativa), USDT, USD1, BUSD, U, DOGE o FIST.
3. Nel portafoglio tieni **i token di entrambi i lati** (la parte della differenza) e il gas; il lato in moneta nativa si paga con `msg.value`, il lato token viene autorizzato automaticamente prima della transazione per l'importo della differenza.

## Passaggi

### 1. Scegli factory e valuta, inserisci indirizzo del token e riserve obiettivo

Scegli prima `Factory V2` e `Valuta (l'altro lato del pool)`, poi inserisci in "Indirizzo del token (ERC-20)" l'indirizzo dell'altro token del pool. Sotto il campo compaiono nome, simbolo e decimali del token: se hai sbagliato indirizzo lo vedi subito.

I due campi `Riserve obiettivo` indicano il **totale finale** del pool, non la quantità da aggiungere; il "Attuale …" sotto ogni campo è la riserva on-chain di oggi. Compilati i campi clicca `Leggi il pool e calcola la differenza`: questo passaggio va ripetuto, il "Dettaglio del calcolo" si aggiorna solo al nuovo clic.

<figure><img src="../../.gitbook/assets/en-tool-fix-form.png" alt=""><figcaption><p>Scegli factory e valuta e inserisci le riserve obiettivo totali</p></figcaption></figure>

### 2. Controlla il dettaglio del calcolo

Il "Dettaglio del calcolo" fissa qui la differenza: indirizzo della coppia, riserve attuali, riserve obiettivo, quanto va aggiunto adesso, LP stimati e prezzo (invariato se il rapporto obiettivo coincide quasi con quello attuale). La differenza arriva da `calculateTokenAmount` on-chain e la pagina la ricalcola anche in locale per confronto: se i due valori non coincidono la pagina chiede di verificare e non proseguire.

<figure><img src="../../.gitbook/assets/en-tool-fix-calc.png" alt=""><figcaption><p>Riserve attuali, riserve obiettivo e quanto va aggiunto in un colpo d'occhio</p></figcaption></figure>

### 3. Esegui la riparazione

La scheda "Esegui" mostra prima i saldi dei due lati e segna in rosso quello insufficiente. Clicca `Esegui la riparazione` e la procedura avanza per passi: prima l'autorizzazione dei token al contratto di riparazione, poi, se anche l'altro lato è un token, l'autorizzazione della valuta, e infine la transazione di riparazione. Il lato in moneta nativa si paga con `msg.value` e non richiede autorizzazione.

<figure><img src="../../.gitbook/assets/en-tool-fix-exec.png" alt=""><figcaption><p>I saldi insufficienti sono in rosso, così non scopri il problema solo al clic</p></figcaption></figure>

## Risultati e cose da sapere

* A riparazione riuscita la pagina mostra "Riparazione completata" e l'hash della transazione e rilegge il pool: le nuove "Riserve attuali" coincidono con l'obiettivo.
* `LP stimati` è una stima: la quantità reale dipende dalla commissione trattenuta, fanno fede la ricevuta e il saldo LP.
* L'obiettivo deve essere maggiore delle riserve attuali, altrimenti il contratto annulla la transazione; per controllare soltanto il pool puoi leggere senza compilare l'obiettivo, in quel caso la differenza non viene calcolata.
* I due lati vanno compilati allo stesso prezzo: un rapporto sbagliato significa spostare il prezzo con le tue mani.
* Sulle chain dove il contratto di riparazione non è deployato compare "Su questa chain non è deployato il contratto di riparazione della liquidità": passa a una chain supportata.

## Domande frequenti

### D: Le riserve obiettivo sono la quantità da aggiungere?

**R:** No. Sono il totale che il pool avrà dopo la riparazione: la pagina calcola da sola la differenza tra obiettivo e valore attuale.

### D: La riparazione cambia il prezzo del pool?

**R:** I due lati vengono aggiunti nello stesso rapporto, quindi il prezzo resta quasi invariato; se il rapporto obiettivo non coincide con il prezzo di mercato, stai di fatto spostando il prezzo.

### D: Devo prima ritirare la liquidità e poi rimetterla?

**R:** No. Il contratto aggiunge solo la differenza e conia subito gli LP corrispondenti a te, risparmiando i due passaggi di ritiro e ricreazione.

### D: Perché il pulsante è in grigio?

**R:** Il pool non è stato letto, la differenza non è stata calcolata oppure le riserve obiettivo sono inferiori a quelle attuali. Correggi l'obiettivo e clicca di nuovo `Leggi il pool e calcola la differenza`.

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
