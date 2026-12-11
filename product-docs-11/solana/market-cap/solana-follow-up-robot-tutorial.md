---
description: Monitora gli acquisti su un token scelto e vendi automaticamente in base alle regole impostate.
---

# Bot di vendita follow-up Solana

Il bot di vendita follow-up monitora gli acquisti sui token Solana che scegli e vende applicando le tue regole. Puoi far seguire tutti i token selezionati da un unico portafoglio, oppure far corrispondere portafogli e token uno a uno nell'ordine. Una volta avviato, lascia la pagina aperta.

## Preparativi

1. Un computer o un telefono con un portafoglio Solana installato ([come installare Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. Gli indirizzi dei token da monitorare. Nelle regole di vendita di questa pagina il routing del pool è RAYDIUM CLMM (attualmente supportato) e il token di base è USDC.
3. Il portafoglio che eseguirà le vendite: va importato in "Portafoglio di esecuzione". La pagina riporta "Sessione locale · nessuna custodia delle chiavi private". Non mandare la chiave privata a nessuno e non mostrarla in chat o screenshot.
4. Abbastanza SOL sul portafoglio di esecuzione (per commissioni di rete e prioritarie), i token da vendere e un po' di USDC.
5. Se vuoi ricevere l'esito delle vendite su Telegram, prepara prima l'ID del gruppo come spiegato in [Impostare avvisi di vendita follow-up](set-up-follow-up-selling-broadcasts-tutorial.md).
6. In pagina la commissione di vendita è del 5%.

## Procedura

### 1. Apri la pagina del bot e collega il portafoglio

Apri: [https://sol.gtokentool.com/zh-CN/market/followUpSell](https://sol.gtokentool.com/zh-CN/market/followUpSell)

Clicca **Connect** in alto a destra e verifica che la rete sia **Solana Mainnet**.

<figure><img src="../../.gitbook/assets/followupsell-enter.png" alt="Pagina del bot di vendita follow-up con Connect e Solana Mainnet in alto a destra"><figcaption><p>Entra nella pagina, collega il portafoglio e verifica la rete Solana Mainnet</p></figcaption></figure>

### 2. Scegli la modalità di monitoraggio e aggiungi i token

In "Token monitorati" scegli la modalità. La pagina seleziona di default "Monitoraggio molti-a-molti": i portafogli seguono i token nello stesso ordine, il primo portafoglio il primo token e così via. Con "Monitoraggio uno-a-molti" basta un portafoglio per seguire tutti i token selezionati.

Se non ci sono ancora token, l'elenco mostra "Nessun token. Aggiungi un indirizzo per creare il primo monitoraggio."

<figure><img src="../../.gitbook/assets/a2-followupsell-token-list-empty.png" alt="Token monitorati: uno-a-molti e molti-a-molti, elenco vuoto"><figcaption><p>Scegli "uno-a-molti" o "molti-a-molti" e poi aggiungi i token</p></figcaption></figure>

Clicca "+ Aggiungi token" e nella finestra "Aggiungi token al monitoraggio" compila il campo con un indirizzo per riga. In fondo alla finestra vedi il numero di indirizzi dopo la rimozione dei duplicati. Puoi cliccare "Svuota" e riscrivere, oppure "Conferma" per aggiungere.

<figure><img src="../../.gitbook/assets/a3-add-token-modal.png" alt="Finestra Aggiungi token al monitoraggio"><figcaption><p>Un indirizzo per riga, poi conferma per aggiungere</p></figcaption></figure>

### 3. Imposta le regole di vendita

Nelle regole di vendita il routing del pool è attualmente RAYDIUM CLMM, contrassegnato come "attualmente supportato", e il token di base è USDC.

"Filtra per dimensione dell'acquisto" e "Svuota tutto e passa al follow-up" si attivano se servono. Attivando il filtro puoi indicare "Importo USDC minimo" e "Quantità di token minima"; se lasci vuoto non c'è limite. Attivando lo svuotamento puoi indicare una "Soglia USDC": quando viene raggiunta, il bot vende subito tutto una volta e poi continua a seguire gli acquisti successivi. Senza filtri, segue ogni acquisto intercettato.

<figure><img src="../../.gitbook/assets/a4-followupsell-sell-rules.png" alt="Regole di vendita: RAYDIUM CLMM, token di base USDC"><figcaption><p>Regole di vendita: routing RAYDIUM CLMM, token di base USDC</p></figcaption></figure>

### 4. Imposta la notifica Telegram (facoltativo)

"Notifiche e infrastruttura" è una sezione facoltativa: il monitoraggio funziona anche senza compilarla. Nella pagina della vendita follow-up "Notifica Telegram" è attiva di default. Nel campo "ID del gruppo" inserisci l'ID del tuo gruppo Telegram (il segnaposto dice "Inserisci l'ID del tuo gruppo Telegram"). Per recuperare l'ID e invitare il bot degli avvisi vedi [Impostare avvisi di vendita follow-up](set-up-follow-up-selling-broadcasts-tutorial.md).

<figure><img src="../../.gitbook/assets/a5-followupsell-telegram.png" alt="Notifica Telegram e ID del gruppo"><figcaption><p>La notifica Telegram è attiva di default: inserisci l'ID del gruppo nel campo apposito</p></figcaption></figure>

### 5. Importa il portafoglio di esecuzione

In "Portafoglio di esecuzione" clicca "Importa portafoglio". Puoi usare anche "Aggiorna portafogli", "Elimina tutto" e le funzioni "Trasferisci" e "Raccogli". Le colonne sono: #, indirizzo, saldo SOL, saldo USDC, azioni. Lo stato vuoto avvisa che non ci sono portafogli importati e invita a cliccare "Importa portafoglio". La pagina precisa: "Importa secondo necessità, anche portafogli duplicati."

Prima di ogni utilizzo conviene cliccare "Aggiorna portafogli" per vedere i saldi aggiornati. Non incollare chiavi private in tutorial o chat.

Con "uno-a-molti" un portafoglio segue tutti i token selezionati. Con "molti-a-molti" il primo portafoglio segue il primo token; le FAQ in pagina richiedono che il numero di portafogli spuntati coincida con quello dei token selezionati, e le note d'uso aggiungono che non può superarlo.

<figure><img src="../../.gitbook/assets/a6-followupsell-wallets-empty.png" alt="Portafoglio di esecuzione vuoto"><figcaption><p>Importa i portafogli di esecuzione; finché non lo fai l'elenco resta vuoto</p></figcaption></figure>

### 6. Controlla il preavvio e clicca "Avvia i token non monitorati"

In "Avvia monitoraggio" trovi il "Controllo prima dell'avvio". Se qualcosa manca, la pagina lo segnala voce per voce: per i token "selezionane almeno uno", per i portafogli "importa un portafoglio", e sul lato regole compare "ogni acquisto intercettato". Superato il controllo, clicca "Avvia i token non monitorati". Per fermare, clicca "Ferma selezionati".

Finché token e portafogli non sono pronti, "Avvia i token non monitorati" resta disabilitato.

<figure><img src="../../.gitbook/assets/a7-followupsell-start-buttons.png" alt="Controllo prima dell'avvio, avvia i token non monitorati, ferma selezionati"><figcaption><p>Dopo il controllo del preavvio, clicca "Avvia i token non monitorati"</p></figcaption></figure>

### 7. Lascia la pagina aperta e controlla il registro

Dopo l'avvio la pagina deve restare aperta. Senza eventi il registro mostra: "Nessun evento. Dopo l'avvio qui compariranno gli acquisti intercettati, l'esito delle vendite e i link alle transazioni." Puoi cancellare la cronologia con "Svuota il registro". Sotto il registro compaiono "Commissione di vendita · 5%" e "Sessione locale · nessuna custodia delle chiavi private".

<figure><img src="../../.gitbook/assets/a8-followupsell-logs-empty.png" alt="Registro vuoto con la commissione di vendita del 5% in fondo"><figcaption><p>Registro di esecuzione: in fondo la commissione del 5% e la nota su sessione locale e chiavi non custodite</p></figcaption></figure>

Se hai configurato gli avvisi Telegram, nel gruppo arrivano anche i messaggi sulle vendite. L'immagine sotto serve solo a mostrare il formato, non è il risultato di questa operazione.

<figure><img src="../../.gitbook/assets/photo_2025-07-18_11-28-52.jpg" alt="Esempio di messaggio di vendita su Telegram"><figcaption><p>Esempio di formato degli avvisi Telegram (non è il risultato di questa procedura)</p></figcaption></figure>

## Risultato e cose da sapere

* Ogni vendita è una vera transazione on-chain. Prima di avviare controlla modalità di monitoraggio, regole, soglie e abbinamento dei portafogli.
* Durante l'esecuzione la pagina deve restare aperta, altrimenti il monitoraggio può interrompersi.
* La commissione di vendita è del 5%.
* L'abbinamento dei portafogli cambia tra uno-a-molti e molti-a-molti: verifica la modalità attiva prima di importare o spuntare i portafogli.

## Domande frequenti

### D: Quanto costa usare il bot?

**R:** La pagina indica una commissione di servizio del 5% (commissione di vendita 5%).

### D: Quali portafogli usa il bot?

**R:** Con "uno-a-molti" un portafoglio segue tutti i token selezionati; con "molti-a-molti" il primo portafoglio segue il primo token e il numero di portafogli spuntati deve coincidere con quello dei token scelti.

### D: Il bot vende da solo?

**R:** Sì. Quando scatta una regola di vendita, il bot esegue la vendita automaticamente. Ogni vendita è una transazione on-chain reale, quindi prima di avviare verifica condizioni di attivazione, soglie e abbinamento dei portafogli.

### D: Quali pool sono supportati?

**R:** Nelle regole di vendita attuali il routing è RAYDIUM CLMM (supportato) e il token di base è USDC.

### D: Come si impostano gli avvisi Telegram?

**R:** Vedi [Impostare avvisi di vendita follow-up](set-up-follow-up-selling-broadcasts-tutorial.md): in questa pagina basta attivare "Notifica Telegram" e inserire l'ID del gruppo.

### D: La piattaforma custodisce le mie chiavi private?

**R:** La pagina riporta "Sessione locale · nessuna custodia delle chiavi private". Opera solo tramite "Importa portafoglio" nella pagina ufficiale e non mandare la chiave privata a nessuno.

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
