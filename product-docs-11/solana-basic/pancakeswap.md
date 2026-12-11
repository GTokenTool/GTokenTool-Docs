---
description: "Come aggiungere o ritirare liquidità V2 su PancakeSwap: connessione del portafoglio, scelta della coppia, autorizzazioni e ritiro del pool."
---

# Aggiungere / rimuovere liquidità su PancakeSwap

PancakeSwap è il DEX più usato su BSC. Qui seguiamo il flusso standard V2: si crea una coppia tra il token e una moneta di base come BNB o USDT e si aggiunge liquidità; anche il ritiro del pool si fa dalla stessa pagina di liquidità.

## Preparativi

1. Un portafoglio EVM ([come installare MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), impostato su BSC.
2. Un po' di BNB nel portafoglio per il gas e le due valute da mettere nel pool.
3. L'indirizzo del contratto del token, così non finisci su un fake con lo stesso nome.
4. Un'idea del prezzo iniziale: nel pool V2 il prezzo dipende dal rapporto tra le quantità depositate sui due lati.
5. I token con imposta sul trasferimento, dividendi o limite per singolo indirizzo vanno solo su pool V2, mai su V3.

## Passaggi

### 1. Connetti il portafoglio

Apri PancakeSwap: [https://pancakeswap.finance/?chain=bsc](https://pancakeswap.finance/?chain=bsc) e clicca "Connetti portafoglio" in alto a destra.

<figure><img src="../.gitbook/assets/en-solb-pancake-home.png" alt=""><figcaption><p>Apri PancakeSwap</p></figcaption></figure>

Scegli MetaMask e conferma nella finestra del portafoglio.

<figure><img src="../.gitbook/assets/en-solb-pancake-connect-wallet.png" alt=""><figcaption><p>Scegli il portafoglio</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-solb-pancake-wallet-connected.png" alt=""><figcaption><p>Connessione riuscita</p></figcaption></figure>

### 2. Apri la pagina di liquidità e scegli V2

Nel menu vai su "Guadagna" → "Farm / Liquidità", oppure apri direttamente la [pagina delle posizioni di liquidità](https://pancakeswap.finance/liquidity/positions).

<figure><img src="../.gitbook/assets/en-solb-pancake-liquidity-pools.png" alt=""><figcaption><p>Entra in liquidità</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-solb-pancake-positions.png" alt=""><figcaption><p>Pagina delle posizioni di liquidità</p></figcaption></figure>

Clicca "Aggiungi liquidità".

<figure><img src="../.gitbook/assets/en-solb-pancake-add-liquidity.png" alt=""><figcaption><p>Aggiungi liquidità</p></figcaption></figure>

### 3. Scegli la coppia

Seleziona le due valute: di solito a sinistra BNB o USDT, a destra il tuo token.

<figure><img src="../.gitbook/assets/en-solb-pancake-choose-pair.png" alt=""><figcaption><p>Scegli la coppia</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-solb-pancake-token-search.png" alt=""><figcaption><p>Cerca il tuo token</p></figcaption></figure>

Dopo aver scelto la coppia, assicurati di selezionare "Aggiungi liquidità V2". V3 va bene solo per i token standard: quelli con meccanismi particolari devono stare su V2.

<figure><img src="../.gitbook/assets/en-solb-pancake-choose-v2.png" alt=""><figcaption><p>Scegli V2</p></figcaption></figure>

### 4. Inserisci le quantità, autorizza e aggiungi

Inserisci le quantità dei due lati secondo il tuo piano. Il rapporto tra le due è il prezzo iniziale: per esempio 1000 USDT + 1000 token significano un prezzo di lancio di 1 USDT.

<figure><img src="../.gitbook/assets/en-solb-pancake-enter-amounts.png" alt=""><figcaption><p>Inserisci le quantità dei due lati</p></figcaption></figure>

Autorizza prima USDT e poi il tuo token.

<figure><img src="../.gitbook/assets/en-solb-pancake-enable-usdt.png" alt=""><figcaption><p>Autorizza i token</p></figcaption></figure>

Quando l'autorizzazione è andata a buon fine clicca "Aggiungi" e conferma nel portafoglio. Tornando alla pagina di liquidità vedrai le informazioni del pool.

<figure><img src="../.gitbook/assets/14.jpg" alt=""><figcaption><p>Aggiunta completata</p></figcaption></figure>

### 5. Ritira la liquidità (chiudi il pool)

Nella pagina di liquidità trova la tua posizione e clicca "Gestisci questa coppia".

<figure><img src="../.gitbook/assets/en-solb-pancake-position-actions.png" alt=""><figcaption><p>Gestisci la posizione</p></figcaption></figure>

Clicca "Rimuovi".

<figure><img src="../.gitbook/assets/en-solb-pancake-remove-form.png" alt=""><figcaption><p>Rimuovi liquidità</p></figcaption></figure>

Scegli la percentuale da ritirare: 50% ne toglie metà, `Massimo` il 100%.

<figure><img src="../.gitbook/assets/en-solb-pancake-remove-percentage.png" alt=""><figcaption><p>Scegli la percentuale da ritirare</p></figcaption></figure>

Clicca per autorizzare e approva nel portafoglio.

<figure><img src="../.gitbook/assets/en-solb-pancake-remove-enable.png" alt=""><figcaption><p>Autorizzazione</p></figcaption></figure>

<figure><img src="../.gitbook/assets/19.jpg" alt=""><figcaption><p>Conferma nel portafoglio</p></figcaption></figure>

Clicca di nuovo "Rimuovi" e conferma la transazione: la liquidità esce dal pool. Tornando alla pagina di liquidità la posizione non c'è più.

<figure><img src="../.gitbook/assets/en-solb-pancake-remove-confirm.png" alt=""><figcaption><p>Conferma la rimozione</p></figcaption></figure>

<figure><img src="../.gitbook/assets/21.jpg" alt=""><figcaption><p>Attesa della conferma on-chain</p></figcaption></figure>

<figure><img src="../.gitbook/assets/22.jpg" alt=""><figcaption><p>Fatto</p></figcaption></figure>

<figure><img src="../.gitbook/assets/23.jpg" alt=""><figcaption><p>Conferma nel portafoglio</p></figcaption></figure>

<figure><img src="../.gitbook/assets/24.jpg" alt=""><figcaption><p>Posizione ritirata</p></figcaption></figure>

## Risultati e cose da sapere

* Aggiunta la liquidità ricevi i token LP e guadagni le commissioni della coppia in proporzione alla tua quota.
* Puoi ritirare solo la tua parte: la liquidità degli altri nel pool non si tocca.
* Non inviare token direttamente all'indirizzo del pool: per entrare nel pool l'unica strada è "Aggiungi liquidità".
* Più il pool è grande, più gli scambi scorrono. Su PancakeSwap una singola operazione di solito non può superare il 25% delle riserve: se il pool è troppo piccolo compare l'errore "liquidità insufficiente".
* I token con imposta sul trasferimento, dividendi o callback vanno solo su V2; su V3 rischiano di non funzionare affatto.

## Domande frequenti

### D: Quanto metto nel pool la prima volta?

**R:** Non c'è un minimo obbligatorio: decide la tokenomics insieme al piano di prezzo. In generale conviene partire da almeno 300 USDT o 1 BNB di liquidità, così gli scambi sono più fluidi.

### D: Cosa vuol dire "liquidità insufficiente"?

**R:** Che il pool è troppo piccolo per l'importo della singola operazione. Riduci l'importo oppure aggiungi altra liquidità per ingrandire il pool.

### D: Ritirando il pool porto via anche la liquidità degli altri?

**R:** No. Puoi ritirare solo la quota LP che possiedi; la parte degli altri resta nel pool.

### D: Posso inviare token direttamente all'indirizzo del pool?

**R:** No. Un trasferimento diretto viene sfruttato dai bot di arbitraggio: la strada corretta è "Aggiungi liquidità" dentro PancakeSwap.

### D: Meglio V2 o V3?

**R:** I token con imposta sul trasferimento, dividendi o altri meccanismi vanno solo su V2; oggi V3 è adatto solo ai token standard.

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
