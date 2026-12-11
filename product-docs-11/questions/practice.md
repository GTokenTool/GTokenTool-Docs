---
description: "Dall'apertura della pagina di creazione al deploy riuscito: collegamento del portafoglio, parametri e conferma delle commissioni, con tutte le domande tipiche."
---

# Pratica di emissione

Dall'apertura della pagina di creazione al deploy riuscito: collegamento del portafoglio, compilazione dei parametri e conferma delle commissioni. Per i passaggi operativi, vedi i tutorial delle singole funzioni.

## Tutorial correlati

- [Token standard](../chuang-jian-dai-bi/standard-token.md)
- [Confrontare i tipi di token](../chuang-jian-dai-bi/dai-bi-lei-xing.md)
- [Commissioni di servizio](../fu-wu-fei-yong.md)

Questa sezione si concentra sul processo tecnico dell'emissione, dalla scelta della chain al deploy del token, spiegando i passaggi tecnici in linguaggio semplice. Le domande principali sono:

### 1. Parametri di base

* **Nome completo:** è il nome del token, del tipo Bitcoin; può essere in inglese, in italiano o una combinazione.
* **Simbolo:** è il ticker del token, del tipo BTC, ETH; anche qui puoi usare lettere, numeri o una combinazione.
* **Offerta totale:** la quantità massima di token; consigliamo di restare nell'intervallo tra 1 e 10 miliardi. (La quantità viene accreditata in un'unica soluzione: non si può distribuire a lotti né generare con il mining.)
* **Decimali:** l'unità minima di suddivisione del token; lascia il valore predefinito.
* **Logo:** alcune blockchain accettano un'immagine, come Solana; altre no, come la BSC. E anche caricandola, non è detto che venga mostrata.

### 2. Le funzioni avanzate, una per una

* **Mint aggiuntivo:** permette di coniare nuovi token a piacere, senza un tetto massimo all'offerta.
* **Blacklist:** quando un indirizzo finisce in blacklist, non può più trasferire né vendere token.
* **Whitelist:** quando un indirizzo finisce in whitelist, gode di esenzioni, per esempio dall'imposta o dai limiti di detenzione.
* **Imposta di burn:** una quota fissa dei token scambiati viene inviata all'indirizzo black hole, creando di fatto un meccanismo deflazionistico.
* **Imposta marketing:** una quota fissa dei token scambiati viene trasferita automaticamente al portafoglio marketing, per le altre attività promozionali del progetto.
* **Imposta di ritorno in liquidità:** una quota fissa dei token scambiati viene aggiunta automaticamente al pool, così la liquidità non si esaurisce mai.
* **Imposta per dividendi ai possessori:** una quota fissa dei token scambiati serve ad acquistare il token dei dividendi, che viene distribuito ai possessori.
* **Imposta per dividendi LP:** una quota fissa dei token scambiati serve ad acquistare il token dei dividendi, che viene distribuito ai possessori di LP.
* **Quantità massima detenibile:** quanti token può detenere al massimo un singolo indirizzo, per evitare che una "balena" controlli il mercato.
* **Commissione di referral:** gli utenti possono collegarsi tra livelli superiori e inferiori tramite airdrop; quando il livello inferiore fa trading, quello superiore riceve un premio. Il referral può essere aggiunto solo fino al 3° livello; l'unità dell'imposta di referral è la percentuale (%).
* **Avvio manuale delle negoziazioni:** dopo aver creato il pool, devi attivare questa funzione a mano perché il token possa essere scambiato; altrimenti resta bloccato.
* **Aumento dei possessori:** a ogni scambio viene inviata all'indirizzo casuale la quantità minima di token, così il numero di possessori cresce; massimo 10 indirizzi.
* **Anti-bot:** all'avvio delle negoziazioni, gli indirizzi che comprano in un lasso di tempo molto breve vengono identificati come "bot" e messi in blacklist, per evitare le spazzolate dei bot.
* **Token standard:** nessuna funzione, nessuna imposta, nessuna autorità: è un token puro, con tutti i controlli di rischio al verde.
* **Dividendi ai possessori:** chi detiene il token riceve dividendi in un altro token (per esempio USDT o BNB).
* **Token con ritorno marketing:** il modello permette di impostare un'imposta che aggiunge liquidità automaticamente, così il pool non si svuota mai; si può anche impostare un'imposta marketing per generare ricavi extra al progetto.
* **Token con dividendi LP:** chi aggiunge liquidità e diventa LP riceve ricompense extra in token (di solito USDT o BNB).
* **Token con interessi composti:** chi detiene il token vede il saldo crescere automaticamente grazie ai mint composti (nei modelli precedenti i dividendi arrivano dalle negoziazioni; qui il rendimento arriva dal mint aggiuntivo).
* **Dividendi NFT + dividendi LP:** il token da distribuire deve avere un pool corrispondente alla coppia scelta, oppure essere lo stesso token del pool di base: un pool in USDT paga in USDT, un pool in BNB paga in WBNB.
* **Dividendi black hole:** chi invia i token all'indirizzo di burn ottenendo la distruzione diventa idoneo ai dividendi.
* **Protocollo 314:** un contratto di token che permette lo scambio anche senza passare da uno swap.
* **Rune:** l'utente invia BNB o ETH all'indirizzo della pre-vendita e fa mint, ricevendo i token (un modo per raccogliere fondi prima del lancio del progetto).
* **Burn del pool di base:** a intervalli regolari una parte dei token nel pool viene bruciata; poiché l'altro asset del pool (per esempio USDT o BNB) resta invariato, il prezzo del token sale automaticamente.
* **Mining LP:** chi aggiunge liquidità e diventa LP riceve ricompense di mining.

### 3. Differenze tra le blockchain

* **Chain EVM (BSC, ETH, Base, X Layer e altre)**
  * Vantaggi: il set di funzioni più ricco, adatto a logiche di contratto complesse;
  * Svantaggi: costi e complessità operativa più alti;
  * Regole particolari: di norma non mostrano il logo del token.
* **Chain Solana**
  * Vantaggi: molto popolare, supporta il logo e permette di creare token dal prezzo stabile;
  * Svantaggi: funzioni semplici, solo token standard, token con imposta (Token2022) e dividendi ai possessori;
  * Regole particolari: prevede blacklist, mint aggiuntivo e aggiornamento dei dati del token.
* **Chain Sui**
  * Vantaggi: si può impostare il logo e creare token dal prezzo stabile;
  * Svantaggi: un solo tipo di token, nessuna imposta configurabile;
  * Regole particolari: prevede blacklist, mint aggiuntivo e aggiornamento dei dati del token.
* **Chain TRON**
  * Vantaggi: si possono impostare e modificare logo e descrizione;
  * Svantaggi: creare un token costa tanto e le funzioni sono limitate: oggi solo token standard e token con sola imposta;
  * Regole particolari: nomi che sono URL, token clone o token con caratteri cinesi rischiano di essere bloccati.
* **Chain TON**
  * Vantaggi: supporta il logo;
  * Svantaggi: funzioni limitate, un solo tipo di token;
  * Regole particolari: permette mint aggiuntivo e aggiornamento dei dati del token.
