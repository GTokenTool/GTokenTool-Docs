---
description: Token con dividendi NFT + LP, con l'imposta sugli scambi divisa tra possessori di NFT e fornitori di liquidità. Deploy su BSC 0.05 BNB.
---

# Token con dividendi NFT + LP

Il token con dividendi NFT + LP divide le commissioni di acquisto e vendita tra due gruppi: gli indirizzi che possiedono la collezione NFT indicata e gli LP che hanno aggiunto liquidità alla pool. È pensato per i progetti che hanno già una community NFT e vogliono legare NFT e token.

## Tutorial video

{% embed url="https://youtu.be/QK8DcUxqw9k" %}

Il contratto NFT deve essere una collezione emessa dalla piattaforma e non bruciabile; con un altro ERC-721 la scansione delle carte può saltare dei portafogli o i dividendi possono non partire.

## Preparativi

1. Un portafoglio EVM: MetaMask o un qualsiasi portafoglio da browser che supporti la rete di destinazione. Per l'installazione vedi [Come installare il portafoglio MetaMask](../fu-zhu-xin-xi/metamask-installation.md).
2. Costi: su BSC la commissione di deploy del token con dividendi NFT + LP è **0.05 BNB**; per le altre reti fa fede quanto mostrato nella pagina di creazione. Il gas on-chain è a parte.
3. I dati del token: nome, simbolo, decimali (predefiniti 18) e offerta totale. Decimali e offerta, una volta on-chain, non si cambiano più.
4. Indirizzo del contratto NFT: sono supportate solo le collezioni non bruciabili emesse dalla piattaforma.
5. Impostazioni dei dividendi: dividendo per singolo NFT a ogni distribuzione (nel token dei dividendi, predefinito 0.005), importo minimo di aggiunta alla pool, exchange/router, token base e token dei dividendi.

## Passaggi

### 1. Scegli la rete e connetti il portafoglio

Apri la pagina di creazione [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56), scegli la rete dal menu in alto, clicca "Connetti portafoglio" in alto a destra e scegli **Injected** (portafoglio come estensione del browser, MetaMask per esempio).

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Scegli la rete dal menu in alto</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Scegli Injected quando connetti il portafoglio</p></figcaption></figure>

### 2. Scegli i dividendi NFT + LP e compila i dati di base

In "Scegli il tipo di token" clicca **Dividendi NFT + LP**, poi compila nome, simbolo, decimali, offerta totale e indirizzo del portafoglio marketing.

<figure><img src="../.gitbook/assets/en-nft-form1-2026-12.png" alt=""><figcaption><p>Scegli i dividendi NFT + LP e compila i dati di base</p></figcaption></figure>

### 3. Compila l'NFT, la coppia di scambio e le impostazioni dei dividendi

In ordine:

* **Indirizzo del contratto NFT**: solo collezioni emesse dalla piattaforma e non bruciabili.
* **Dividendo per singolo NFT**: nel token dei dividendi, predefinito 0.005; a ogni acquisto, vendita o trasferimento normale il contratto controlla il saldo del router dei dividendi e distribuisce da solo.
* **Importo minimo di aggiunta alla pool**: la quantità di token della coppia che arriva davvero nel Pair; le aggiunte sotto questa soglia tornano indietro.
* **Exchange/router, token base e token dei dividendi**.

<figure><img src="../.gitbook/assets/en-nft-form2-2026-12.png" alt=""><figcaption><p>Compila contratto NFT, importo dei dividendi e coppia di scambio</p></figcaption></figure>

### 4. Controlla i costi e fai il deploy

Verifica che la commissione di servizio per questo deploy sia **0.05 BNB**: le commissioni di rete del portafoglio sono a parte. Clicca "Crea token", controlla nel portafoglio rete, commissione della piattaforma e gas, poi conferma e aspetta che la transazione vada on-chain.

<figure><img src="../.gitbook/assets/en-nft-fee-2026-12.png" alt=""><figcaption><p>Controlla la commissione e clicca "Crea token"</p></figcaption></figure>

### 5. Dopo il deploy

La pagina mostra l'indirizzo del contratto e l'accesso a "Gestione token". Perché il token si possa comprare e vendere devi ancora aggiungere liquidità con lo strumento di creazione della pool; i dividendi NFT e LP iniziano ad arrivare quando ci sono volumi.

## Risultato e cose da sapere

* Il contratto NFT deve essere una collezione emessa dalla piattaforma e non bruciabile, altrimenti la scansione può saltare dei portafogli o i dividendi non partono.
* I dividendi NFT e quelli LP vengono distribuiti insieme; le due quote si configurano nelle impostazioni delle commissioni.
* I dividendi arrivano dalle commissioni di acquisto e vendita: con poco volume sono molto bassi.
* Di default l'imposta si applica solo agli scambi su DEX; se attivi la commissione sui trasferimenti, pagano anche i trasferimenti tra portafogli.

## Domande frequenti

### D: Posso usare un mio contratto NFT?

**R:** Meglio di no. Sono supportate solo le collezioni non bruciabili emesse dalla piattaforma; con un altro ERC-721 la scansione delle carte può saltare o i dividendi possono non essere pagati.

### D: Come vengono pagati i dividendi NFT?

**R:** A ogni acquisto, vendita o trasferimento normale il contratto controlla il saldo del router dei dividendi e paga automaticamente ai possessori di NFT l'importo fissato per ogni NFT.

### D: Posso regolare le quote di dividendi NFT e LP?

**R:** Sì: in "Commissioni di acquisto e vendita" configuri separatamente la quota dei dividendi NFT e quella dei dividendi LP.

### D: Appena emesso posso già fare trading?

**R:** No. Prima devi aggiungere liquidità con lo strumento di creazione della pool: solo allora il token si può comprare e vendere.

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

