---
description: Vendi con un clic i token selezionati nel portafoglio e incassa SOL; commissione dell'1% sui SOL ricevuti.
---

# Vendere tutti i token con un clic

Lo strumento **Vendi tutto** di GTokenTool analizza le posizioni del portafoglio e, dopo che hai spuntato i token, li vende in cambio di SOL. Funziona da **portafoglio** (quello collegato) oppure da **chiave privata**, e con "Seleziona automaticamente ≥ $" puoi spuntare in blocco tutti i token sopra un certo valore in dollari.

Commissione di servizio: **1%** sui SOL ricevuti da ogni scambio, detratta insieme alla transazione; **se lo scambio fallisce non si paga nulla**. I SOL nativi restano nel portafoglio; sono supportati SPL e Token-2022. La vendita **non** chiude i conti token vuoti (circa 0.00204 SOL di rent ciascuno: per quello serve il [recupero del rent](rent-withdrawal.md)).

## Preparativi

1. Un portafoglio Solana ([come installare Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)) oppure la chiave privata del portafoglio da svuotare.
2. Abbastanza SOL nel portafoglio per commissioni di rete e di servizio.
3. Token da vendere con liquidità sufficiente: senza liquidità lo scambio può fallire.
4. Rete **Solana Mainnet**. Negli screenshot il pulsante può apparire come "Connect" senza connessione: nell'uso reale collega il portafoglio e scegli la mainnet.

## Procedura

### 1. Apri Vendi tutto e scegli l'origine

Apri: [https://sol.gtokentool.com/zh-CN/walletManagement/swapWalletAllToken](https://sol.gtokentool.com/zh-CN/walletManagement/swapWalletAllToken)

La modalità predefinita è "Portafoglio": collega il portafoglio e clicca "Aggiorna elenco".

<figure><img src="../../.gitbook/assets/en-solwal-swap-source.png" alt="Vendi tutto in modalità portafoglio"><figcaption><p>Portafoglio di origine: modalità portafoglio / chiave privata</p></figcaption></figure>

Se scegli la modalità "Chiave privata", importala seguendo le indicazioni (mai in ambienti di cui non ti fidi).

<figure><img src="../../.gitbook/assets/en-solwal-swap-private-key.png" alt="Vendi tutto in modalità chiave privata"><figcaption><p>Modalità chiave privata: importa la chiave e aggiorna l'elenco</p></figcaption></figure>

### 2. Spunta i token da vendere

L'elenco mostra simbolo, indirizzo, valore e saldo di ogni token. Puoi spuntarli a mano oppure impostare "Seleziona automaticamente ≥ $" e cliccare "Seleziona" (il valore dimostrativo tipico è 1, modificabile). La pagina riepiloga token selezionati, valore selezionato e valore totale del portafoglio.

<figure><img src="../../.gitbook/assets/en-solwal-swap-list.png" alt="Elenco token e selezione automatica"><figcaption><p>Elenco token, soglia di selezione automatica e riepilogo</p></figcaption></figure>

{% hint style="warning" %}
Vendere significa uscire dalla posizione: ci sono slippage e rischio che lo scambio non vada a buon fine. Controlla l'elenco prima di inviare; con importi importanti conviene provare prima con una piccola vendita.
{% endhint %}

### 3. Conferma e firma

Controllata la riga dei costi (**Commissione: 1%**), avvia la transazione e conferma nel portafoglio. Uno scambio fallito non comporta commissione di servizio, ma le commissioni di rete possono essere già state spese.

<figure><img src="../../.gitbook/assets/en-solwal-swap-submit.png" alt="Conferma e riga dei costi"><figcaption><p>Riepilogo e costi: dopo "Connect" si firma e si invia</p></figcaption></figure>

## Risultato e cose da sapere

* La pagina mostra l'esito positivo e il saldo SOL cresce; puoi verificare su [Solscan](https://solscan.io).
* La commissione di servizio è l'1% dei SOL incassati.
* I conti vuoti non vengono chiusi automaticamente: quando serve usa il recupero del rent.

## Domande frequenti

### D: Vende tutti i token per forza?

**R:** No. Vende solo quelli spuntati; la soglia di valore serve proprio a selezionarli in blocco.

### D: Perché devo lasciare un po' di SOL?

**R:** Servono per commissioni di rete e per l'1% di servizio. Con un saldo troppo basso l'invio può non partire.

### D: L'elenco è vuoto, cosa faccio?

**R:** Clicca "Aggiorna elenco". Se resta vuoto può darsi che non ci siano posizioni, che il nodo sia in ritardo o che i token non siano scambiabili al momento.

### D: Se la transazione fallisce pago la commissione?

**R:** No, uno scambio fallito non comporta commissione di servizio; il gas on-chain però può essere stato speso.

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
