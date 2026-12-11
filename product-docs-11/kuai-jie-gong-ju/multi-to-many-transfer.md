---
description: "Un portafoglio mittente per ogni indirizzo di destinazione, con firma locale e invio transazione per transazione: lo strumento di invio in blocco EVM molti-a-molti."
---

# Trasferimento molti-a-molti

Il trasferimento molti-a-molti non fa partire un solo portafoglio verso tutta la lista: il primo portafoglio mittente paga il primo indirizzo, il secondo il secondo, in coppie riga per riga. Ogni coppia è firmata e inviata dal portafoglio di origine, con importo uguale per tutti oppure importi e ritmi impostati coppia per coppia. È la scelta giusta per distribuire secondo una lista i saldi presenti su più portafogli.

## Preparativi

1. La pagina del trasferimento molti-a-molti: [https://www.gtokentool.com/sendertoken/many-to?chainId=56-many?chainId=56](https://www.gtokentool.com/sendertoken/many-to?chainId=56-many?chainId=56).
2. La chiave privata dei portafogli mittenti, una per riga. In ogni portafoglio lascia "importo da inviare + commissione di servizio + gas".
3. Gli indirizzi di destinazione, uno per riga, in numero pari alle chiavi private: la prima riga di chiave corrisponde alla prima riga di indirizzo.
4. Se invii un token, l'indirizzo del contratto ERC-20 / BEP-20; con il campo vuoto invii la moneta principale della chain attuale.
5. Questo strumento non richiede la connessione di un portafoglio browser: la firma usa le chiavi private che inserisci.
6. La commissione di servizio si paga "per coppia di portafogli": su BNB Chain la pagina mostra 0,0005 BNB per coppia; cambiando chain si calcola nella moneta principale della chain attuale, come indicato nella riga delle commissioni in fondo alla pagina.

## Passaggi

### 1. Inserisci chiavi private di invio e indirizzi di destinazione

Apri la pagina e verifica che in alto a destra la rete sia BNB Chain (puoi anche entrare direttamente con `?chainId=56`). Il campo dell'indirizzo del token lasciato vuoto significa BNB; con un indirizzo di contratto si invia quel token.

A sinistra, in "Indirizzi di invio (chiavi private)", una chiave privata per riga; a destra, in "Indirizzi di destinazione", un indirizzo per riga: le due colonne si accoppiano per riga. Con molti portafogli clicca "Carica file di coppie": un CSV con una coppia "chiave privata, indirizzo di destinazione" per riga, con importo facoltativo; se non conosci il formato clicca "Scarica il modello".

Uscendo dai campi i duplicati vengono rimossi automaticamente e in basso compare "Portafogli di invio: N / Indirizzi di destinazione: N": si prosegue solo se i due numeri coincidono.

<figure><img src="../.gitbook/assets/en-mm-step1-pairs.png" alt=""><figcaption><p>Compilate chiavi private e indirizzi riga per riga, clicca "Avanti" (nell'immagine le chiavi sono oscurate)</p></figcaption></figure>

### 2. Scegli la modalità di importo e l'intervallo tra invii

Clicca "Avanti" per passare alla pagina di conferma. I quattro numeri in alto danno subito il quadro: asset, numero di coppie, totale dei trasferimenti e gas stimato.

* **Importo da trasferire**: importo fisso, tutto il saldo, saldo meno una riserva fissa, valore casuale in un intervallo, personalizzato riga per riga. Con "Tutto il saldo" la moneta nativa viene inviata al netto di commissione e gas; con "Personalizzato riga per riga" compili la colonna "Quantità" nella tabella sotto.
* **Intervallo tra invii**: nessun intervallo, intervallo fisso, intervallo casuale. Senza intervallo si inviano al massimo 5 portafogli di origine in parallelo per batch; con un intervallo si attende la conferma della transazione precedente prima della successiva.

La tabella elenca per ogni coppia "portafoglio di invio / saldo / indirizzo di destinazione / quantità": le coppie in cui il saldo non copre trasferimento, commissione e gas hanno la quantità in rosso, con il motivo sotto; l'icona di aggiornamento accanto a "Saldo" rilegge i dati.

<figure><img src="../.gitbook/assets/en-mm-step2-confirm.png" alt=""><figcaption><p>Pagina di conferma: modalità di importo, intervallo tra invii e tabella di controllo coppia per coppia</p></figcaption></figure>

### 3. Controlla la commissione e invia

In fondo alla pagina c'è la commissione della chain attuale: su BNB Chain, per esempio, "Commissione: 0,0005 BNB per coppia di portafogli", quindi 3 coppie fanno 0,0015 BNB. Se è tutto corretto clicca "Invia transazioni".

All'invio la chiave privata del portafoglio di origine firma in locale e trasmette subito, senza dover confermare una per una nel portafoglio browser. Durante l'operazione puoi cliccare "Stop": ferma solo le coppie successive; le coppie fallite si possono riprovare singolarmente e il risultato si esporta in CSV per la riconciliazione.

<figure><img src="../.gitbook/assets/en-mm-fee.png" alt=""><figcaption><p>La commissione per coppia di portafogli è in fondo alla pagina: ricontrollala prima di inviare</p></figcaption></figure>

## Risultati e cose da sapere

* Ogni coppia trasferisce prima gli asset al destinatario e poi paga a parte la commissione di servizio (se la chain non ha commissione, resta solo il trasferimento); il gas di entrambe le transazioni è a carico del portafoglio di origine.
* Se la commissione non va a buon fine i token sono già partiti. La tabella dei risultati segnala a parte "commissione non inviata": basta pagare quella, senza ripetere tutta la coppia.
* Lo stesso portafoglio di invio non può comparire due volte, altrimenti in parallelo si scontrano i nonce. Se un portafoglio deve pagare più indirizzi, usa il normale invio in blocco.
* Per inviare ERC-20 non serve l'approve: il token va dal portafoglio di origine direttamente al destinatario.
* Le chiavi private restano solo nella memoria della scheda aperta, per la firma locale: non vengono caricate e non finiscono nella bozza del modulo.
* Con la moneta nativa e "Tutto il saldo" viene lasciato spazio a commissione e gas, così il portafoglio non resta a secco e non blocca le transazioni.

## Domande frequenti

### D: In cosa è diverso dal normale invio in blocco?

**R:** Nel normale invio in blocco un solo portafoglio paga molti indirizzi; nel molti-a-molti ogni portafoglio di invio ha il proprio unico indirizzo di destinazione, e l'origine di ogni trasferimento è diversa.

### D: Le chiavi private vengono caricate o salvate?

**R:** No. Restano solo nella memoria della scheda aperta, servono per la firma locale e non vengono caricate su nessun server né salvate nella bozza del modulo.

### D: Per inviare token come USDT serve prima l'autorizzazione?

**R:** No. Il token va dal portafoglio di origine direttamente al destinatario, senza richiesta di autorizzazione; basta che ogni portafoglio di origine abbia la moneta principale della chain per commissione e gas.

### D: Se una coppia fallisce a metà, le altre ne risentono?

**R:** No. Le altre coppie continuano e la tabella dei risultati mostra separatamente riuscite, fallite e non elaborate; con riprova si reinviano solo le coppie non completate, senza duplicare quelle riuscite.

### D: Come si calcola la commissione di servizio?

**R:** Si paga per coppia, senza sconti di volume per indirizzo: su BNB Chain 0,0005 BNB per coppia di portafogli, più il gas delle due transazioni di ogni coppia, a carico del portafoglio di origine.

### D: Quali chain sono supportate?

**R:** Tutte le chain EVM selezionabili dal menu della rete in alto a destra: BNB Chain, Ethereum, Base, Arbitrum, Polygon, opBNB, X Layer e altre. La commissione di ogni chain è espressa nella sua moneta principale: dopo il cambio fai riferimento alla riga delle commissioni in fondo alla pagina.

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
