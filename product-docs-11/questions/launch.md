---
description: Logo, aggiunta di liquidità, blocco e gestione della capitalizzazione, più le domande tipiche dopo il lancio.
---

# Lancio e circolazione

Logo, aggiunta di liquidità, blocco e gestione della capitalizzazione, più le domande tipiche dopo il lancio. Per i passaggi operativi, vedi i tutorial delle singole funzioni.

## Tutorial correlati

- [Liquidità e creazione pool](../evm/liquidity/README.md)
- [Blocco](../evm/lock/README.md)
- [Bot capitalizzazione](../evm/market/README.md)

Un token genera valore solo se circola: "creato" non significa "finito". La gestione successiva, il supporto alle negoziazioni e la risoluzione dei problemi decidono se il progetto gira liscio o no — ed è proprio questo il senso di questa sezione.

### 1. Dopo la creazione, dove finiscono i token?

* Tutti i token vanno all'indirizzo del portafoglio collegato al momento della creazione.

### 2. Perché non vedo i token nel portafoglio?

* Alcuni portafogli non mostrano i token in automatico: bisogna aggiungerli a mano tramite l'importazione di un token personalizzato.

<figure><img src="../.gitbook/assets/image (6) (1).png" alt=""><figcaption></figcaption></figure>

### 3. Dopo la creazione, come faccio a rendere il contratto open source e a verificare il codice?

* I requisiti di verifica cambiano da blockchain a blockchain:
* Chain EVM (BSC, ETH, Base e altre): open source per impostazione predefinita, non serve fare nulla;
* X Layer: la verifica va fatta a mano ([tutorial](https://docs.gtokentool.com/fu-zhu-xin-xi/x-layer-dai-bi-kai-yuan-yan-zheng-jiao-cheng));
* Solana, Sui e TON: per ora non serve pubblicare il codice;
* TRON: la verifica va fatta a mano ([tutorial](https://docs.gtokentool.com/tron/dai-bi-kai-yuan)).

### 4. Dopo la creazione, come faccio a far scambiare il token?

* Serve creare un pool di liquidità per il token, solo così può essere scambiato. Il modo di aggiungere liquidità cambia da blockchain a blockchain e da piattaforma a piattaforma: qui sotto i tutorial da leggere.
* [Creare liquidità su Raydium AMM (Solana)](https://docs.gtokentool.com/solana/liquidity-management/raydium-amm-create-liquidity)
* [Creare liquidità su Raydium CPMM (Solana)](https://docs.gtokentool.com/solana/liquidity-management/raydium-cpmm-create-liquidity)
* [Aggiungere liquidità su pool stabile CLMM (Solana)](https://docs.gtokentool.com/solana/liquidity-management/raydium-clmm-create-liquidity)
* [Creare liquidità e comprare su PumpSwap (Solana)](https://docs.gtokentool.com/solana/liquidity-management/pumpswap-create-liquidity-and-buy)
* [Creare liquidità su Meteora DLMM (Solana)](https://docs.gtokentool.com/solana/liquidity-management/meteora-dlmm-create-liquidity)
* [Creare liquidità e comprare il 100% in anticipo sulla BNB Chain (BSC)](https://docs.gtokentool.com/kun-bang-zhuan-qu/create-liquidity-and-buy)
* [Creare un pool stabile Cetus (Sui)](https://docs.gtokentool.com/sui/create-cetus-stable-pool)

### 5. Posso trasferire token senza aver creato un pool?

* Sì. I trasferimenti tra portafogli non dipendono dall'esistenza di un pool: puoi trasferire quando vuoi.

### 6. Perché il controllo segnala un rischio alto?

* Un token standard non ha alcun rischio. Molte piattaforme di risk management o di custodia valutano il rischio in base ad autorità del contratto, dimensione del pool, distribuzione dei possessori e altre regole, e ognuna applica logiche diverse: le funzioni complesse (mint aggiuntivo, blacklist) vengono segnalate più facilmente. Per esempio, lo stesso token può passare i controlli di OKX e non quelli di Binance. Quindi, se il rischio ti preoccupa, la scelta più semplice è creare un **token standard**.

### 7. Perché il token non mostra il logo?

* Le regole di visualizzazione cambiano da portafoglio a portafoglio, da blockchain a blockchain e da piattaforma a piattaforma:
* **A pagamento:** alcune piattaforme (come Ave o il portafoglio TP) mostrano il logo solo con un pagamento;
* **Automatico:** alcune piattaforme (come OKX Wallet) possono mostrare di default il logo dei token su Solana;
* **Caricamento manuale:** alcune blockchain (come BSC ed ETH) richiedono il caricamento manuale del logo, con sito ufficiale e social da sottoporre a verifica;
* **Integrazione dati:** alcune piattaforme (come PancakeSwap o Trust Wallet) importano i dati da CMC e CG.
* Per caricare il logo, contatta l'amministratore del gruppo [@xuxugege](https://t.me/xuxugege)

<figure><img src="../.gitbook/assets/image (7) (1).png" alt="" width="291"><figcaption></figcaption></figure>

### 8. Perché il token non ha un prezzo?

* Il prezzo lo decide la piattaforma che lo mostra:
* Chi lo supporta: dopo aver creato il pool e avviato le negoziazioni, piattaforme come Ave, Dextool e GMGN mostrano il prezzo; anche OKX Wallet può mostrarlo;
* Chi non lo supporta: piattaforme come il portafoglio TP potrebbero mostrarlo solo con "molte negoziazioni, molti possessori e un pool grande", senza uno standard unico.

### 9. Devo creare un sito ufficiale e un white paper per il token?

* Meglio farlo, se budget e competenze tecniche lo permettono. Un progetto token maturo include: sito ufficiale, white paper, gruppo Telegram, account X, blog su Medium e Discord.
* Consigli avanzati:
* contatta una società di audit per ottenere il report di audit del token;
* richiedi la quotazione su CMC (CoinMarketCap);
* richiedi la quotazione su CG (CoinGecko).

### 10. Il token che creo può essere collegato a un'attività, un'azienda o un'app offline?

* Dipende dalla complessità dell'integrazione; in generale è piuttosto improbabile. Servono tecnici dedicati all'integrazione e il token stesso deve essere conforme alle norme.

### 11. Il token che creo può essere usato su altre blockchain?

* Tecnicamente è possibile, ma serve costruire un bridge cross-chain che sposti il token da una chain alle altre. Senza il supporto di un bridge, non si può fare.

### 12. Dopo aver creato il token non ho soldi per il pool e per il logo: posso fare prima una pre-vendita?

* Sì: la pre-vendita serve proprio a raccogliere in anticipo una parte di fondi con i tuoi token, e quei fondi poi si usano per marketing e promozione del token.
* [Pre-vendita rune](https://www.gtokentool.com/createInscription), [IDO con private sale](https://www.gtokentool.com/idov2?chainId=56).

### 13. Chi può creare un pool di liquidità?

* In teoria qualsiasi indirizzo che possieda i token, ma di solito è il progetto stesso a crearlo. Se hai attivato l'"avvio manuale delle negoziazioni", nessun altro oltre al progetto può crearlo.

### 14. Dopo che ho creato il pool, dove scambiano gli utenti?

* In genere scambiano dove hai creato il pool: su BSC si scambia su PancakeSwap, su ETH su Uniswap, su Solana su Raydium, e così via.

### 15. Il token si può scambiare direttamente con lo swap di OKX Web3 Wallet o del portafoglio TP?

* Non è detto. I portafogli usano DEX aggregatori e supportano solo i token che rispettano i loro requisiti (per esempio lo swap di TP o lo Swap integrato di Phantom hanno regole precise). Se il tuo token non è scambiabile su un portafoglio, chiedi all'assistenza del portafoglio.

### 16. Quanto capitale serve per creare un pool? Esiste un minimo?

* Per la prima creazione di un pool di liquidità non esiste una "soglia minima" valida per l'intera rete: in teoria puoi metterne anche pochissimo. Quanto mettere (USDT, BNB, ETH e così via) dipende solo dal tuo budget e dagli obiettivi del progetto, non c'è uno standard obbligatorio.

### 17. Mettere più o meno capitale cambia qualcosa?

* In generale, più capitale metti, più token sono disponibili per l'acquisto.

* Con 100 USDT nel pool, un utente può comprare 100~200 USDT di token in una singola operazione;
* Con 10 USDT nel pool, un utente può comprare solo 10 USDT di token in una singola operazione.

### 18. C'è un modo per mettere poco capitale e permettere comunque acquisti più grandi?

* Normalmente nel pool serve una quantità equivalente di USDT perché un utente possa comprare. Con i pool stabili però si può fare.
* Su Solana basta [creare un pool stabile CLMM](https://docs.gtokentool.com/solana/liquidity-management/raydium-clmm-create-liquidity): con il "pool a singola moneta" aggiungi solo il tuo meme coin, senza stablecoin di valore come USDT, e gli utenti possono comunque comprare. Così ottieni il classico "pool piccolo, acquisti grandi".

### 19. Nel pool vanno messi tutti i token? Posso tenerne una parte?

* Certo. Alla prima creazione di liquidità puoi mettere nel pool qualsiasi quantità di token (senza superare l'offerta totale), non devi versarli tutti. Quanto riservartene lo decidi tu.

### 20. I token nel pool finiscono se qualcuno compra tutto? E poi?

* Per la logica del contratto del pool, il caso "il pool resta senza token" non si verifica. I token nel pool diminuiscono con gli acquisti, ma il prezzo sale gradualmente: la quantità tende a zero e il prezzo tende all'infinito. Quindi i token nel pool non arrivano mai esattamente a zero, calano soltanto; e più il prezzo sale, meno token si riescono a comprare. Se vuoi aumentare i token nel pool, basta aggiungere liquidità.

* <mark style="color:blue;">Avviso importante:</mark> non trasferire token direttamente all'indirizzo del pool, altrimenti l'USDT presente nel pool può essere svuotato.

### 21. Posso recuperare il capitale messo nel pool?

* Creando il pool di liquidità ricevi un token LP (la ricevuta di liquidità) che rappresenta la tua quota nel pool. Finché non bruci quel token LP, puoi ritirare in qualsiasi momento i token dal pool. Quanto riesci a ritirare dipende da quanti token ci sono nel pool in quel momento.

### 22. Quando qualcuno compra i miei token, dove finiscono i soldi? Arrivano al mio indirizzo?

* No. Chi compra i tuoi token mette i soldi nel pool e il pool gli consegna i token; chi vende mette i token nel pool e il pool gli consegna i soldi. Tutto il flusso passa dal pool. Se vuoi incassare il denaro delle vendite, devi rimuovere la liquidità dal pool.

* L'utente compra: versa denaro nel pool, il pool gli distribuisce i token;
* L'utente vende: versa token nel pool, il pool gli distribuisce denaro;
* Il progetto incassa: deve ritirare la liquidità dal pool per ottenere i fondi delle vendite.

### 23. Dopo che qualcuno ha comprato i miei token, posso congelarlo e impedirgli di vendere?

* Se il token che hai emesso ha la funzione blacklist, sì. Ma è una funzione piuttosto pericolosa: un token con questa funzione può essere classificato come ad alto rischio.

### 24. Come si determina il prezzo del token?

* Il prezzo iniziale dipende dal rapporto della prima aggiunta di liquidità. Se metti 100 USDT e 100 token, il prezzo di partenza è 1 USDT; se metti 100 USDT e 10.000 token, il prezzo di partenza è 0.01 USDT, e così via.

* 100 USDT + 100 token: prezzo iniziale = 1 USDT per token;
* 100 USDT + 10.000 token: prezzo iniziale = 0.01 USDT per token.
* Il prezzo si muove solo con acquisti e vendite: quando la domanda supera l'offerta sale, altrimenti scende. In parole semplici, più si compra e più sale, più si vende e più scende.

### 25. Il prezzo del token si può fissare?

* Con un pool stabile puoi far oscillare il prezzo in un intervallo ristretto, ottenendo una relativa stabilità.

* [Creare un pool stabile CLMM su Solana](https://docs.gtokentool.com/solana/liquidity-management/raydium-clmm-create-liquidity)
* [Creare liquidità su Meteora DLMM (Solana)](https://docs.gtokentool.com/solana/liquidity-management/meteora-dlmm-create-liquidity)
* [Creare un pool stabile Cetus (Sui)](https://docs.gtokentool.com/sui/create-cetus-stable-pool)

### 26. Ho sentito che su Solana per creare un pool serve un Market ID: è vero?

* Non proprio. Su Solana la piattaforma offre sei tipi di pool: AMM, AMM V4, CPMM, CLMM, PumpSwap e pool stabile DLMM. Solo l'AMM richiede un Market ID (va creato prima del pool e ha un costo). Se non vuoi pagarlo, puoi scegliere un altro tipo; qui sotto i tutorial.

* [Creare liquidità su Raydium AMM (Solana)](https://docs.gtokentool.com/solana/liquidity-management/raydium-amm-create-liquidity)
* [Creare liquidità su Raydium CPMM (Solana)](https://docs.gtokentool.com/solana/liquidity-management/raydium-cpmm-create-liquidity)
* [Aggiungere liquidità su pool stabile CLMM (Solana)](https://docs.gtokentool.com/solana/liquidity-management/raydium-clmm-create-liquidity)
* [Creare liquidità e comprare su PumpSwap (Solana)](https://docs.gtokentool.com/solana/liquidity-management/pumpswap-create-liquidity-and-buy)
* [Creare liquidità su Meteora DLMM (Solana)](https://docs.gtokentool.com/solana/liquidity-management/meteora-dlmm-create-liquidity)

### 27. E alla fine, cos'è il Market ID?

* L'Openbook Market ID è un identificativo univoco che permette al tuo token di essere scambiato sulle piattaforme DeFi: grazie a questo ID le varie piattaforme riconoscono la tua liquidità, quindi un ID vale per una sola coppia di scambio (per esempio USDT/SOL). È un prodotto storico, non un passaggio obbligatorio.

* [Strumento per creare un Market ID](https://sol.gtokentool.com/zh-CN/liquidityManagement/createMarket), [tutorial per creare un Market ID](https://docs.gtokentool.com/solana/liquidity-management/openbook-marketplace-id-creation).

### 28. Ho già creato il pool, perché quando scambio mi dice che la liquidità è insufficiente?

* Di solito ci sono due motivi:

* il DEX non supporta quella liquidità (per esempio il DEX aggregato di OKX Wallet non supporta alcuni pool);
* la quantità da scambiare supera i token disponibili nel pool: serve più liquidità o un importo più basso.

### 29. La mia liquidità è in coppia BNB: posso comprare con USDT?

* Nessun problema: il pool converte automaticamente gli USDT in BNB e li tiene al suo interno, quindi puoi scambiare liberamente senza preoccuparti.
