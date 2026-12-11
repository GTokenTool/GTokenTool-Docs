---
description: Converti SOL e WSOL in rapporto 1:1; la pagina indica la gratuità per un periodo limitato e lo sblocco solo per l'intero importo.
---

# Scambio WSOL

Lo strumento **Scambio WSOL** di GTokenTool converte SOL nativi in Wrapped SOL (WSOL) e viceversa, con rapporto **1 SOL = 1 WSOL**: non passa da un AMM e non ha slippage. Serve in tutti i casi in cui ti occorre WSOL, per esempio per la DeFi, il market making o le operazioni in blocco.

In pagina la commissione è indicata come **gratuita per un periodo limitato** (nessuna commissione di servizio). La prima volta che incarti SOL in WSOL viene creato automaticamente il conto token WSOL, che blocca circa **0.00204 SOL** di rent: tornano quando fai lo sblocco e chiudi il conto. Per come funziona il meccanismo, **il passaggio WSOL → SOL è possibile solo per l'intero importo**.

## Preparativi

1. Un portafoglio Solana ([come installare Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. Per incartare: SOL sufficienti (quantità da incartare, rent e commissioni di rete); per sbloccare: WSOL nel portafoglio.
3. Rete **Solana Mainnet**. Negli screenshot il pulsante può apparire come "Connect" senza connessione: nell'uso reale collega il portafoglio e scegli la mainnet.

## Procedura

### 1. Apri Scambio WSOL e collega il portafoglio

Apri: [https://sol.gtokentool.com/zh-CN/walletManagement/WSOL](https://sol.gtokentool.com/zh-CN/walletManagement/WSOL)

La direzione predefinita è **SOL → WSOL**.

<figure><img src="../../.gitbook/assets/en-solwal-wsol-top.png" alt="Modulo di incarto WSOL"><figcaption><p>Direzione di incarto: SOL sopra, WSOL sotto</p></figcaption></figure>

### 2. Inserisci l'importo e conferma l'incarto

Scrivi l'importo o usa **25% / 50% / 75% / MAX**. Verificato che il cambio è 1:1, clicca per collegare/confermare e firma nel portafoglio.

<figure><img src="../../.gitbook/assets/en-solwal-wsol-bottom.png" alt="Conferma dell'incarto"><figcaption><p>1 SOL = 1 WSOL; dopo la conferma si firma</p></figcaption></figure>

### 3. Passa allo sblocco (WSOL → SOL)

Clicca la freccia di scambio al centro per passare a WSOL → SOL. I pulsanti percentuali spariscono e la pagina ricorda che da WSOL a SOL si converte solo l'intero importo.

<figure><img src="../../.gitbook/assets/en-solwal-wsol-unwrap.png" alt="Direzione di sblocco WSOL"><figcaption><p>Passaggio a WSOL → SOL (solo importo totale)</p></figcaption></figure>

{% hint style="warning" %}
Lo sblocco funziona solo sull'intero importo. Se ti serve spostare solo una parte dei WSOL, gestiscila prima con un altro strumento oppure incarta soltanto la quantità necessaria.
{% endhint %}

### 4. Conferma lo sblocco

Conferma e firma. Quando lo sblocco riesce e il conto WSOL viene chiuso, il rent bloccato in precedenza torna disponibile.

## Risultato e cose da sapere

* I saldi SOL/WSOL del portafoglio cambiano come previsto; puoi controllare su [Solscan](https://solscan.io).
* I costi sono quelli indicati in pagina ("gratuito per un periodo limitato"); le commissioni di rete restano a carico della catena.
* I circa 0.00204 SOL di rent del primo incarto tornano quando chiudi il conto WSOL (sblocco totale).

## Domande frequenti

### D: C'è slippage?

**R:** No. È un incarto/sblocco 1:1, senza AMM.

### D: Perché non posso sbloccare solo una parte?

**R:** Dipende dal funzionamento del conto WSOL: la pagina richiede la conversione dell'intero importo.

### D: Perché quando incarto i SOL diminuiscono un po' di più?

**R:** Oltre alla quantità incartata, la prima creazione del conto WSOL richiede circa 0.00204 SOL di rent, più le commissioni di rete.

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
