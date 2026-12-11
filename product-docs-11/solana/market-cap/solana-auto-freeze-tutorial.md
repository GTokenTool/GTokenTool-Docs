---
description: Monitora gli acquisti su un token con regole personalizzate e ricevi avvisi su Telegram o congela gli account in automatico.
---

# Congelamento automatico Solana

Il congelamento automatico monitora i token Solana che scegli e gestisce gli account in posizione che soddisfano le tue regole; in alternativa può prima mandarti un avviso su Telegram e lasciare a te la conferma. Puoi far seguire l'intera coda di token da un unico portafoglio, oppure far corrispondere portafogli e token uno a uno nell'ordine. Una volta avviato, lascia la pagina aperta.

## Preparativi

1. Un computer o un telefono con un portafoglio Solana installato ([come installare Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. Gli indirizzi dei token da monitorare.
3. Il portafoglio che eseguirà i congelamenti, da importare in "Portafoglio di esecuzione del congelamento". Non mandare la chiave privata a nessuno e non mostrarla in chat o screenshot.
4. Abbastanza SOL e token nel portafoglio di tracciamento, più un po' di USDC. La sezione "Note" in pagina precisa che al momento è supportato l'aggiunta e il tracciamento dei pool di liquidità USDC su Raydium CLMM.
5. Se vuoi ricevere avvisi Telegram, prepara prima l'ID del gruppo come spiegato in [Impostare avvisi di congelamento automatico](set-up-auto-freeze-broadcasts-tutorial.md). Qui "Notifica Telegram" è spenta di default e va attivata a mano.
6. In pagina la commissione è del 5%; commissioni di rete e commissioni prioritarie Solana sono a parte.

## Procedura

### 1. Apri la pagina e collega il portafoglio

Apri: [https://sol.gtokentool.com/zh-CN/market/autoFreeze](https://sol.gtokentool.com/zh-CN/market/autoFreeze)

Clicca **Connect** in alto a destra e verifica che la rete sia **Solana Mainnet**.

<figure><img src="../../.gitbook/assets/autofreeze-enter.png" alt="Pagina Congelamento automatico con Connect e Solana Mainnet in alto a destra"><figcaption><p>Entra nella pagina, collega il portafoglio e verifica la rete Solana Mainnet</p></figcaption></figure>

### 2. Scegli la modalità di monitoraggio

In "Monitoraggio" scegli la modalità. La pagina seleziona di default "Monitoraggio uno-a-molti" e spiega che basta un portafoglio per seguire tutti i token scelti. Con "Monitoraggio molti-a-molti" i portafogli seguono i token nello stesso ordine, il primo portafoglio il primo token e così via. Usa "uno-a-molti" se tutti i token condividono un solo portafoglio di firma; usa "molti-a-molti" se ogni token richiede un portafoglio dedicato.

<figure><img src="../../.gitbook/assets/b2-autofreeze-monitor-settings.png" alt="Monitoraggio: uno-a-molti, congelamento automatico, aggancio automatico, impostazioni avanzate"><figcaption><p>"Monitoraggio uno-a-molti" predefinito. Congelamento automatico e aggancio automatico sono spenti</p></figcaption></figure>

### 3. Attiva, se serve, "Congelamento automatico" e "Aggancio automatico"

"Congelamento automatico" è spento di default; la descrizione dice che di norma il congelamento avviene in modo semi-automatico tramite il bot Telegram.

"Aggancio automatico" è spento di default; la descrizione dice che serve insieme al market making automatizzato: attivandolo, le informazioni sui token si sincronizzano e il monitoraggio si aggancia da solo, senza avviarlo a mano, e prima dell'uso conviene svuotare l'elenco dei token. Se non usi il market making automatizzato abbinato, lascialo spento.

Congelamento automatico e avvisi Telegram sono due interruttori indipendenti: puoi attivarne uno solo o entrambi.

### 4. Apri, se serve, le "Impostazioni avanzate" (facoltative)

Le "Impostazioni avanzate" sono contrassegnate come facoltative e chiuse di default. Aprendole puoi impostare notifiche, condizioni di attivazione e whitelist.

**Notifica Telegram:** spenta di default in questa pagina. Attivandola compare "ID del gruppo", con il segnaposto "Inserisci l'ID del tuo gruppo Telegram". Per recuperare l'ID e invitare il bot degli avvisi vedi [Impostare avvisi di congelamento automatico](set-up-auto-freeze-broadcasts-tutorial.md).

<figure><img src="../../.gitbook/assets/b3-autofreeze-telegram.png" alt="Notifica Telegram e ID del gruppo dopo l'attivazione"><figcaption><p>Qui la notifica Telegram è spenta di default: attivala e inserisci l'ID del gruppo</p></figcaption></figure>

**Condizioni di attivazione:** per default si attivano tutte. "Filtra per dimensione dell'acquisto" è spento di default; attivandolo compaiono "Quantità di SOL acquistati ≥" e "Quantità di TOKEN acquistati ≥", con il segnaposto "lascia vuoto per non impostare questa condizione". Qui non c'è un campo USDC.

<figure><img src="../../.gitbook/assets/b4-autofreeze-trigger-fields.png" alt="Filtro per dimensione: quantità di SOL e di TOKEN acquistati"><figcaption><p>Attivato il filtro, imposta la condizione sulla quantità di SOL o di TOKEN acquistati</p></figcaption></figure>

**Whitelist di congelamento:** gli indirizzi in whitelist non vengono congelati. Attivala e compila con "un indirizzo di portafoglio per riga".

<figure><img src="../../.gitbook/assets/b5-autofreeze-whitelist-empty.png" alt="Whitelist di congelamento, un indirizzo per riga"><figcaption><p>Whitelist di congelamento: un indirizzo di portafoglio per riga</p></figcaption></figure>

**DEX / routing del pool di liquidità:** il valore predefinito è PumpFun Swap e le opzioni attuali sono Raydium CLMM e PumpFun Swap. Nello stesso tempo la sezione "Note" dice: "Al momento è supportata l'aggiunta e il tracciamento dei pool di liquidità USDC su Raydium CLMM; assicurati che il portafoglio di tracciamento abbia SOL e token sufficienti, più una piccola quantità di USDC" e anche "Per aggiungere token, disattiva prima il tracciamento. Se la disattivazione non riesce, aggiorna la pagina." Nel menu c'è PumpFun Swap, mentre la nota cita solo Raydium CLMM. Regolati sul pool che vuoi davvero monitorare, scegli il DEX corrispondente in pagina e tieni presente quanto scritto nella sezione "Note".

<figure><img src="../../.gitbook/assets/b6-autofreeze-dex-dropdown.png" alt="Menu DEX: Raydium CLMM e PumpFun Swap"><figcaption><p>Nel DEX ci sono Raydium CLMM e PumpFun Swap, con PumpFun Swap predefinito</p></figcaption></figure>

### 5. Aggiungi i token alla coda

La "Coda di token" offre "Aggiungi token", "Elimina selezionati", "Avvia selezionati", "Ferma selezionati". Le colonne sono: indirizzo del token, acquisti intercettati, stato. A coda vuota la pagina avvisa che non ci sono token e invita ad aggiungerli o importarli in blocco, con un indirizzo per riga.

Cliccando "Aggiungi token" o "+ Aggiungi token" si apre la finestra "Aggiungi token al monitoraggio", identica a quella della pagina della vendita follow-up: un indirizzo per riga, in fondo il numero di indirizzi dopo la rimozione dei duplicati e i pulsanti "Svuota" e "Conferma".

<figure><img src="../../.gitbook/assets/a3-add-token-modal.png" alt="Finestra Aggiungi token al monitoraggio"><figcaption><p>Aggiungi un token alla coda, un indirizzo per riga</p></figcaption></figure>

Per aggiungere token, disattiva prima il tracciamento. Se la disattivazione non riesce, aggiorna la pagina.

### 6. Importa il portafoglio di esecuzione del congelamento

In "Portafoglio di esecuzione del congelamento" clicca "Importa portafoglio". Puoi usare anche "Aggiorna portafogli", "Elimina tutto" e le funzioni "Trasferisci" e "Raccogli". Le colonne sono: #, indirizzo, saldo SOL, token di base, azioni. Lo stato vuoto avvisa che non ci sono portafogli importati e invita a cliccare "Importa portafoglio". La pagina precisa: "Importa secondo necessità, anche portafogli duplicati."

Con "uno-a-molti" tutti i token selezionati usano lo stesso portafoglio di firma. Con "molti-a-molti" il primo portafoglio segue il primo token e il numero di portafogli spuntati non può superare quello dei token: togliendo un token, i portafogli in eccesso vengono deselezionati da soli.

<figure><img src="../../.gitbook/assets/b8-autofreeze-wallets-empty.png" alt="Portafoglio di esecuzione del congelamento vuoto"><figcaption><p>Importa il portafoglio di esecuzione; finché non lo fai l'elenco resta vuoto</p></figcaption></figure>

### 7. Clicca "Avvia selezionati" e lascia la pagina aperta

Spunta i token da monitorare e i portafogli corrispondenti, controlla le regole e clicca "Avvia selezionati". Per fermare, "Ferma selezionati". Durante l'esecuzione la pagina deve restare aperta.

A registro vuoto la pagina indica che, dopo l'avvio, acquisti intercettati ed esiti sono visibili lì. Puoi cancellare la cronologia con "Svuota il registro". Sotto il registro compare "Commissione: 5%".

<figure><img src="../../.gitbook/assets/b9-autofreeze-run-and-logs.png" alt="Coda di token e registro di esecuzione, commissione 5%"><figcaption><p>Nella coda clicca "Avvia selezionati" e guarda il registro. In fondo la commissione del 5%</p></figcaption></figure>

Se hai attivato la notifica Telegram, nel gruppo arrivano anche gli avvisi. L'immagine sotto serve solo a mostrare il formato, non è il risultato di questa operazione.

<figure><img src="../../.gitbook/assets/Snipaste_2025-09-05_14-16-45.png" alt="Esempio di avviso di congelamento automatico su Telegram"><figcaption><p>Esempio di formato degli avvisi Telegram (non è il risultato di questa procedura)</p></figcaption></figure>

## Risultato e cose da sapere

* Durante l'esecuzione la pagina deve restare aperta, altrimenti il monitoraggio può interrompersi.
* Congelamento automatico e avvisi Telegram sono indipendenti: puoi attivarne uno o entrambi.
* In pagina la commissione è del 5%; commissioni di rete e commissioni prioritarie Solana sono a parte.
* Il "DEX" oggi include PumpFun Swap e Raydium CLMM, mentre le "Note" citano solo i pool di liquidità USDC di Raydium CLMM. Leggi entrambe le parti e scegli in base al pool da monitorare, senza ignorare le indicazioni sui fondi necessari.
* Per aggiungere token disattiva prima il tracciamento; se non riesce, aggiorna la pagina.

## Domande frequenti

### D: Quanto costa il congelamento automatico?

**R:** La pagina indica una commissione di servizio del 5%. Commissioni di rete e commissioni prioritarie Solana sono a parte.

### D: Quali pool sono supportati?

**R:** Le opzioni di "DEX / routing del pool di liquidità" oggi sono Raydium CLMM e PumpFun Swap, con PumpFun Swap predefinito. Le "Note" in pagina aggiungono che al momento è supportato il tracciamento dei pool di liquidità USDC su Raydium CLMM. Tieni conto di entrambe le indicazioni.

### D: Come si impostano gli avvisi Telegram?

**R:** Vedi [Impostare avvisi di congelamento automatico](set-up-auto-freeze-broadcasts-tutorial.md): in questa pagina apri "Impostazioni avanzate", attiva "Notifica Telegram" e inserisci l'ID del gruppo. Congelamento e avvisi sono due interruttori indipendenti.

### D: Che differenza c'è tra uno-a-molti e molti-a-molti?

**R:** Con "uno-a-molti" un solo portafoglio di firma segue tutti i token scelti; con "molti-a-molti" il primo portafoglio segue il primo token e i portafogli spuntati non possono superare il numero di token.

### D: In molti-a-molti posso spuntare più portafogli che token?

**R:** No. La selezione dei portafogli segue il numero di token scelti: togliendo un token, i portafogli in eccesso vengono deselezionati da soli.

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
