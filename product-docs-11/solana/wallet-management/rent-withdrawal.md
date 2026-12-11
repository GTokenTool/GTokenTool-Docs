---
description: Chiude i conti token del portafoglio collegato per recuperare il rent; commissione pari al 5% dell'importo recuperato.
---

# Recuperare il rent su Solana

Su Solana ogni conto token tiene bloccati circa **0.00204 SOL** di rent. Lo strumento **Recupero rent** di GTokenTool individua e chiude i conti token vuoti o non più necessari, restituendo il rent al portafoglio. Supporta anche Token-2022. La pagina ha due modalità, "Portafoglio attuale" e "Importa portafogli in blocco"; per l'uso in blocco vedi la [guida al recupero del rent in blocco](rent-bulk-withdrawal.md).

La commissione è del **5%** dell'importo recuperato (circa **0.0001 SOL** per conto). Per poter recuperare il saldo del portafoglio deve essere superiore a **0.001 SOL**, necessario a pagare le commissioni di rete.

## Video tutorial

{% embed url="https://www.youtube.com/watch?v=uTVSuehvnR8" %}

## Preparativi

1. Un portafoglio Solana ([come installare Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. Un portafoglio che abbia ricevuto token e contenga conti vuoti o chiudibili.
3. Almeno circa **0.001 SOL** liberi per le commissioni di rete.
4. Rete **Solana Mainnet**. Negli screenshot il pulsante può apparire come "Connect" senza connessione: nell'uso reale collega il portafoglio e scegli la mainnet.

## Procedura

### 1. Apri il recupero del rent e collega il portafoglio

Apri: [https://sol.gtokentool.com/zh-CN/walletManagement/rentRecovery](https://sol.gtokentool.com/zh-CN/walletManagement/rentRecovery)

Scegli **Solana Mainnet** e clicca "Connect". La scheda attiva è "Portafoglio attuale".

<figure><img src="../../.gitbook/assets/en-solwal-reclaim-top.png" alt="Recupero rent sul portafoglio attuale"><figcaption><p>Chiudi conti e recupera SOL (portafoglio attuale)</p></figcaption></figure>

### 2. Leggi l'avviso di sicurezza e filtra i conti

Apri subito "Avviso di sicurezza: leggilo prima":

1. Recuperare un conto vuoto in genere non ha conseguenze: il rent si può prendere senza pensieri.
2. Su un **conto non vuoto** il recupero brucia prima i token o gli NFT e poi chiude il conto: assicurati che non abbiano più valore.
3. L'importo recuperato dipende dal conto che viene chiuso, non da quanti token contiene (con 1 o con 100.000 token il rent è identico).
4. L'importo stimato può differire leggermente da quello reale: fa fede l'esecuzione.

<figure><img src="../../.gitbook/assets/en-solwal-reclaim-safety-notice.png" alt="Avviso di sicurezza"><figcaption><p>Finestra con l'avviso di sicurezza</p></figcaption></figure>

Puoi filtrare per "Tutti / Conti vuoti" e poi usare "Seleziona tutto" o spuntare le singole voci. Attivando "Recupera anche i conti vuoti" chiudi in una volta anche quelli vuoti.

### 3. Conferma e firma il recupero

Controllati il totale previsto e il numero di conti da chiudere, avvia il recupero con il pulsante della pagina e conferma nel portafoglio. La riga dei costi ricorda che la commissione di servizio di questa operazione è del 5%.

<figure><img src="../../.gitbook/assets/en-solwal-reclaim-list.png" alt="Elenco dei token e recupero dei conti vuoti"><figcaption><p>Elenco dei token e interruttore "Recupera anche i conti vuoti"</p></figcaption></figure>

{% hint style="danger" %}
Una volta bruciati, i token di un conto non vuoto non si recuperano. Ricontrolla che nell'elenco non ci siano token o NFT ancora di valore.
{% endhint %}

### 4. Se devi gestire più chiavi private

Passa alla scheda "Importa portafogli in blocco" (l'URL diventa `rentRecovery?mode=batch`); il flusso è nella guida dedicata. Puoi anche entrare dall'[ingresso in blocco](https://sol.gtokentool.com/zh-CN/walletManagement/batchRentRecovery), che porta alla modalità in blocco della stessa pagina.

<figure><img src="../../.gitbook/assets/en-solwal-reclaim-batch-mode.png" alt="Scheda Importa portafogli in blocco"><figcaption><p>La modalità "Importa portafogli in blocco" della stessa pagina</p></figcaption></figure>

## Risultato e cose da sapere

* La pagina segnala il recupero riuscito e i SOL del portafoglio aumentano; puoi controllare la transazione su [Solscan](https://solscan.io).
* Ogni conto chiuso restituisce circa **0.00204 SOL**, di cui circa il 5% va in commissione.
* Per token come USDC fanno fede gli avvisi della modalità in blocco; nella modalità "Portafoglio attuale" valgono i conti selezionabili in elenco.

## Domande frequenti

### D: Cos'è il rent di un conto Solana?

**R:** Ogni conto token deve tenere bloccato un po' di SOL per esistere; chiudendo il conto quel rent torna disponibile.

### D: Che differenza c'è tra conto vuoto e conto non vuoto?

**R:** Un conto vuoto ha saldo zero: lo chiudi e riprendi il rent. Un conto non vuoto prima brucia il saldo e poi si chiude, e l'operazione è irreversibile.

### D: Perché mi dice saldo insufficiente?

**R:** Il portafoglio deve avere più o meno 0.001 SOL per le commissioni di rete. Trasferisci un po' di SOL e riprova.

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
