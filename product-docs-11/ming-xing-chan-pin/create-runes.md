---
description: "Emetti una pre-vendita a prezzo fisso: si conia con un semplice trasferimento, oppure solo i portafogli Binance AI possono partecipare."
---

# Creare pre-vendita (rune / inscription)

La pre-vendita (spesso chiamata rune o inscription) è un modo di emettere basato sulla coniazione con un trasferimento: l'utente manda una quantità di moneta nativa all'indirizzo del contratto e il contratto gli invia subito i token calcolati come «prezzo unitario × quote», senza autorizzazione e senza aspettare una seconda transazione.

Lo strumento di pre-vendita di GTokenTool riduce tutto a un modulo: indirizzo del token, prezzo unitario, quantità per quota e indirizzo di incasso, poi il deploy. Si può scegliere tra **pre-vendita standard** e **pre-vendita Binance AI**, e impostare, se serve, un tetto totale di coniazione e un limite per singolo indirizzo.



Ci sono due modi di partecipare: alla **pre-vendita standard** può partecipare qualsiasi portafoglio; la **pre-vendita Binance AI** accetta solo portafogli con un Binance Agent ID, la pagina fornisce solo il comando da copiare a Binance AI e al momento funziona solo su BNB Chain mainnet e testnet.



## Preparativi

1. Un portafoglio EVM ([Come installare il portafoglio MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), con un po' di moneta nativa per la commissione di deploy e il gas.
2. Il token ERC-20 che vuoi emettere, con una quantità sufficiente nel portafoglio del creatore:
   * la pre-vendita invia i token agli utenti in base alle quote coniate: il creatore deve prima autorizzare il token al contratto che sta per essere creato;
   * conviene preparare «tetto totale × quantità per quota»; senza tetto, almeno quanto basta a coprire le vendite effettive.
3. Lo scambio del token deve essere chiuso. Altrimenti l'utente può aggiungere alla pool i token della pre-vendita, arbitraggiare e poi tornare a partecipare.
4. La proprietà del token non deve essere persa, altrimenti il contratto potrebbe non riuscire a distribuire i token.

## Passaggi

### 1. Connetti il portafoglio e scegli la rete

Apri [https://www.gtokentool.com/createInscription?chainId=56](https://www.gtokentool.com/createInscription?chainId=56) e connetti il portafoglio in alto a destra. La rete in cima alla pagina è quella usata per il deploy: cambiando rete cambiano anche la commissione di servizio e le funzioni disponibili.

<figure><img src="../.gitbook/assets/en-mx-runes-form.png" alt=""><figcaption><p>Compila i parametri della pre-vendita</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-mx-runes-ai.png" alt=""><figcaption><p>Scegli la pre-vendita Binance AI</p></figcaption></figure>

### 2. Compila i parametri della pre-vendita

<figure><img src="../.gitbook/assets/en-mx-runes-form.png" alt=""><figcaption><p>Inserisci indirizzo del token, prezzo unitario, quantità per quota e indirizzo di incasso</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-mx-runes-ai.png" alt=""><figcaption><p>Pre-vendita standard o Binance AI</p></figcaption></figure>

Con BNB Chain come esempio, compila:

* **Indirizzo del token (quotato in BNB)**: l'indirizzo del contratto ERC-20 da emettere. Appena lo inserisci, la pagina legge nome, simbolo e decimali.
* **Prezzo unitario**: quanti BNB deve pagare l'utente per coniare una quota.
* **Quantità per quota**: quanti token corrisponde una quota. Si calcola sui decimali del token: con 18 decimali, `10000` significa 10.000 token per quota.
* **Indirizzo di incasso**: i BNB pagati dagli utenti entrano qui in tempo reale.

### 3. Impostazioni avanzate (facoltative)

Attivando «Avanzate: tetto totale di coniazione e limite per indirizzo» puoi imporre:

* **Tetto totale (quote)**: quante quote si possono coniare in tutto.
* **Limite per indirizzo (quote)**: quante quote può coniare al massimo ogni indirizzo, per evitare che uno solo le prenda tutte.

<figure><img src="../.gitbook/assets/en-mx-runes-advanced.png" alt=""><figcaption><p>Imposta tetto totale e limite per indirizzo</p></figcaption></figure>

### 4. Controlla i costi e crea

In fondo alla pagina vedi:

* **Commissione di deploy**: nella moneta della chain corrente, fa fede quanto mostrato in pagina.
* **Commissione di piattaforma**: 2% sul volume di vendita della pre-vendita.
* **Token da preparare**: calcolati su tetto totale e quantità per quota.

Se tutto torna, tocca `Conferma creazione` e paga commissione e gas dal portafoglio. A deploy completato la coniazione è subito aperta.

<figure><img src="../.gitbook/assets/en-mx2-runes-submit.png" alt=""><figcaption><p>Controlla la commissione di deploy, invia e conferma nel portafoglio</p></figcaption></figure>

## Risultati e cose da sapere

* Ogni pre-vendita ha una pagina di dettaglio: puoi inviare il link direttamente agli utenti.
* In [Le mie pre-vendite](https://www.gtokentool.com/createInscription/list?chainId=56) vedi i progressi di vendita e puoi `Chiudere la coniazione` o `Aprire la coniazione` quando vuoi. Da chiusa non accetta nuove quote; i token già distribuiti non cambiano.
* Tutti i progetti compaiono in [Elenco pre-vendite](https://www.gtokentool.com/fwlist), dove si cerca per indirizzo del token.

<figure><img src="../.gitbook/assets/en-mx-runes-mine.png" alt=""><figcaption><p>Gestisci lo stato della coniazione in «Le mie pre-vendite»</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-mx-runes-list.png" alt=""><figcaption><p>Elenco pre-vendite</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-mx-runes-detail.png" alt=""><figcaption><p>La pagina di dettaglio che vede l'utente</p></figcaption></figure>

## Domande frequenti

### D: Pre-vendita, rune e inscription sono la stessa cosa?

**R:** Su questa piattaforma sì: prezzo fisso e coniazione con un trasferimento. La pagina le chiama «pre-vendita», mentre chi è del settore parla spesso di «rune» o «inscription».

### D: I soldi pagati dagli utenti passano dalla piattaforma?

**R:** No. La moneta nativa pagata per coniare entra in tempo reale all'indirizzo di incasso che hai indicato; la piattaforma trattiene solo il 2% sul volume di vendita.

### D: Dopo la creazione posso cambiare prezzo unitario, quantità per quota o tetto?

**R:** No. Sono parametri scritti nel contratto: dopo la creazione puoi solo aprire o chiudere la coniazione. Per cambiarli devi creare un'altra pre-vendita.

### D: Perché devo per forza chiudere lo scambio del token?

**R:** Il contratto di pre-vendita distribuisce a prezzo fisso. Se il token è già scambiabile in pool, l'utente può comprare in pool e poi partecipare, oppure ributtare subito in pool i token coniati e arbitraggiare: il prezzo della pre-vendita perderebbe senso.

### D: Che differenza c'è tra pre-vendita standard e Binance AI?

**R:** Alla standard può partecipare qualsiasi portafoglio con un trasferimento; quella Binance AI, a livello di contratto, accetta solo portafogli con un Binance Agent ID e la pagina mostra solo il comando da copiare a Binance AI, senza pulsante di coniazione diretta.

### D: Perché la creazione fallisce?

**R:** Le cause più comuni: moneta nativa insufficiente per la commissione di deploy, saldo o autorizzazione del token insufficienti, token ancora scambiabile oppure indirizzo inserito che non è un contratto ERC-20. La pagina elenca il motivo prima dell'invio.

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
