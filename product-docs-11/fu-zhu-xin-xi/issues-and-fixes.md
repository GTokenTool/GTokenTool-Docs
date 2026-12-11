---
---

# Risoluzione degli errori più comuni

Qui sotto trovi i problemi più frequenti raggruppati per scenario, con i controlli rapidi da fare e una soluzione praticabile per ciascuno. Se hai un problema urgente, parti da questa pagina; se non basta, chiedi aiuto nel [gruppo Telegram ufficiale](https://t.me/gtokentool) della community.

{% hint style="warning" %}
Prima di qualsiasi operazione di «Reset» o «Remove», assicurati di avere un backup corretto della frase seed o della chiave privata. Un solo errore può rendere gli asset irrecuperabili.
{% endhint %}

### 1. Problemi di connessione del portafoglio

**Come si manifesta:** la DApp non si collega al portafoglio, oppure non arriva la finestra di autorizzazione.

**Cosa controllare:** 1. Verifica che il portafoglio sia sbloccato e aperto nel browser (o nell'app mobile) giusto. 2. Controlla di essere sulla rete corretta (in MetaMask guarda il selettore di rete in alto). 3. Chiudi e riapri l'estensione del browser o l'app mobile; se non basta, cambia RPC (usa un nodo pubblico alternativo). 4. Se usi un'estensione, svuota la cache della pagina oppure prova in incognito o con un altro browser. 5. Controlla che adblocker o estensioni per la privacy non blocchino la finestra (disattivali e riprova).

### 2. Transazione fallita / revert

**Come si manifesta:** la transazione viene inclusa in un blocco ma lo stato è failed (reverted), con un messaggio di revert o un errore interno.

**Cosa controllare:** 1. Sul block explorer leggi il motivo dettagliato del fallimento della tx (a volte torna il messaggio di revert). 2. Controlla i parametri inseriti: indirizzo di destinazione, quantità, nome del metodo del contratto. 3. Per i trasferimenti ERC20 verifica che il mittente abbia dato un'approvazione (approve) sufficiente al contratto. 4. Se è una chiamata a contratto, controlla la logica del contratto (white list, saldo minimo, interruttore di pausa e così via) e senti lo sviluppatore o la documentazione pubblica. 5. Se fallisce la creazione o il deploy del token, controlla i parametri di inizializzazione e il constructor.

**Cosa fare:**

* Riproduci prima su una testnet (consigliato vivamente).
* Se è un problema di allowance, chiama approve e poi ripeti trasferimento o swap.
* Se dipende dalla logica del contratto, serve una correzione dello sviluppatore oppure bisogna operare come il contratto richiede.

### 3. Gas insufficiente / stima del gas fallita

**Come si manifesta:** la transazione viene rifiutata (insufficient funds), la stima del gas fallisce oppure resta in pending.

**Cosa controllare:** 1. Controlla che l'account abbia abbastanza moneta nativa (la valuta del gas della chain, per esempio ETH/BNB/OKB/XPL) e non solo token. 2. Sulle chain che accettano pagamenti in stablecoin, verifica se serve comunque un minimo di moneta nativa per le commissioni. 3. Se la transazione resta in pending troppo a lungo, usa nel portafoglio «Speed up» (sostituzione con fee più alta) oppure «Cancel» (una tx vuota con lo stesso nonce e gas più alto). 4. Se il portafoglio non riesce a stimare il gas, cambia RPC (per esempio Infura/Alchemy o un nodo pubblico) e reinvia. 5. Se la stima fallisce spesso, può essere il nodo RPC oppure un contratto con troppi calcoli che manda in timeout la stima: usa un nodo a pagamento o chiama il contratto in più passaggi, per ridurre la complessità di ogni singola chiamata.

### 4. Transazione bloccata in pending

**Come si manifesta:** la transazione resta pending: non fallisce e non si conferma.

**Cosa controllare:** 1. Sul block explorer confronta il Gas Price della tx con il Gas Price medio attuale della chain. 2. Se è troppo basso, usa Speed up del portafoglio con un Gas Price più alto; nei portafogli avanzati puoi «sostituire la transazione» (stesso nonce, fee più alta). 3. Per annullarla invia una transazione di «cancel» con lo stesso nonce, Gas Price più alto e nessuna operazione reale (attenzione ai rischi e fai il backup della frase seed prima di procedere). 4. Se il nodo RPC non è sincronizzato, cambia nodo e riprova la ricerca.

### 5. Token trasferiti ma saldo non visibile / contratto non verificato

**Come si manifesta:** la tx risulta riuscita, ma il portafoglio non mostra il saldo del token e il contratto non è verificato sul block explorer.

**Cosa controllare:** 1. Controlla di stare sulla rete giusta (a volte il token è stato inviato su un'altra chain). 2. Se il token è nuovo, aggiungilo a mano nel portafoglio con indirizzo del contratto e standard dei token della chain. 3. Contratto non verificato: cerca l'indirizzo su Etherscan / BaseScan / BscScan / PlasmaScan; se non è verificato puoi contattare chi ha emesso il token oppure caricare il codice sorgente seguendo la procedura del browser. 4. Se l'indirizzo è 0x... e la tx risulta riuscita con un evento Transfer nei log, il trasferimento on-chain è avvenuto: è solo il portafoglio che non mostra i metadati del token.

**Cosa fare:**

* Aggiungi a mano il contratto del token e i decimali.
* Consigliamo ai progetti di pubblicare e verificare il codice sorgente on-chain: aumenta la fiducia degli utenti.

### 6. Approvazioni (approve) e rischio di furto

**Come si manifesta:** dopo aver dato un'approvazione al contratto non riesci a revocarla, oppure temi un furto.

**Cosa controllare e cosa fare:** 1. Usa Revoke.cash o Etherscan Token Approvals per vedere e revocare le approvazioni elevate o non più usate. 2. Non concedere approvazioni illimitate a contratti che non conosci: imposta il minimo oppure un'approvazione una tantum. 3. Controlla periodicamente l'elenco delle approvazioni e revoca quelle rischiose.

### 7. Il portafoglio segnala «rete non corrispondente» o i parametri della chain sono sbagliati

**Come si manifesta:** MetaMask segnala «connesso alla rete sbagliata» oppure la transazione fallisce per un chain ID non corrispondente.

**Cosa controllare:** 1. Controlla che RPC URL e Chain ID nelle impostazioni di rete del portafoglio coincidano con la chain su cui vuoi operare. 2. Se usi un RPC personalizzato, verifica che RPC, Chain ID e simbolo combacino. 3. Sulle chain nuove (per esempio Plasma o X Layer) controlla sempre se serve la moneta nativa per il gas (OKB, XPL e simili).

### 8. Problemi comuni con i portafogli hardware (Ledger/Trezor)

**Come si manifesta:** la firma resta in attesa / il dispositivo non rileva la richiesta di firma.

**Cosa controllare:** 1. Aggiorna firmware e app di gestione (Ledger Live) all'ultima versione. 2. Per collegare il portafoglio hardware usa il software ufficiale (Ledger Live o l'estensione del browser corrispondente). 3. Se la firma viene rifiutata, controlla che il dispositivo mostri i dettagli corretti (importo, indirizzo di destinazione, chain). 4. Alcune chiamate a contratto complesse richiedono di confermare dati aggiuntivi sul dispositivo: leggili con attenzione prima di confermare.

### 9. Comandi rapidi di autosoccorso (utenti avanzati)

* Cambiare RPC: aggiungi o passa a un nodo stabile (Infura/Alchemy/QuickNode) nelle impostazioni di rete del portafoglio.
* Ripristinare l'account MetaMask (cancella solo la cronologia locale delle transazioni, non gli asset): «Settings → Advanced → Reset Account». Prima del reset assicurati di avere il backup della frase seed.
* Vedere il nonce e sostituire una transazione: controlla il nonce più recente sul block explorer e invia una nuova tx con lo stesso nonce per sovrascrivere la vecchia.

**Nota:** quando usi GTokenTool, il 90% dei problemi dipende dalla **configurazione del portafoglio** o dalla **rete**.

{% hint style="success" %}
1. Aggiorna la pagina e cambia rete.
2. Svuota la cache del portafoglio (MetaMask: Settings > Advanced > Reset).
3. Controlla lo stato della Tx Hash sul block explorer.
{% endhint %}

### Errori e soluzioni in breve

|            Messaggio di errore           |               Causa               |                             Soluzione                            |
| :--------------------------------------: | :-------------------------------: | :--------------------------------------------------------------: |
|              **Out of Gas**              |       Gas Limit troppo basso      |     Aumenta il Gas Limit a 500k+. GTokenTool usa valori sicuri per default.     |
|         **Nonce Too Low/High**           |        Conflitto di nonce         | Il portafoglio attende la conferma della tx precedente; imposta a mano il nonce successivo (controllalo sul browser). |
|          **Insufficient Funds**          |        Saldo insufficiente        |  Verifica la moneta del gas (BNB/ETH/OKB) e tieni 0.1 di riserva. |
|        **Replacement Transaction**       |          Firma duplicata          |      Annulla la tx precedente oppure accelerale (alza la Priority Fee).     |
|    **RPC Error / Network Not Found**     |          RPC non funzionante      |           Passa a un altro RPC della lista di riserva.           |
|             **User Rejected**            |          Firma rifiutata          |        Controlla la finestra e ricollega il portafoglio.         |
|      **Contract Deployment Failed**      |   Problema nel codice del contratto   | Controlla i parametri (supply totale > 0, nessun carattere strano). Verifica su testnet. |
|            **Low Gas Price**             |            Tip troppo basso       |             Alza la Priority Fee almeno a 1 Gwei.                |
|          **Execution Reverted**          |      Errore logico nel contratto   |  Guarda i dettagli della tx: spesso il pool di liquidità non esiste. |
|            **MetaMask Stuck**            |     Bug nella stima del gas       |        Attiva «Advanced Gas» e imposta i valori a mano.          |

**Ancora bloccato?** Entra nel [gruppo Telegram ufficiale](https://t.me/gtokentool) e chiedi aiuto con uno screenshot.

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
