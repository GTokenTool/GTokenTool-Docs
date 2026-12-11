---
description: "Creare un pool stabile su Cetus: coppia di token, prezzo iniziale e quantità da depositare."
---

# Creare pool stabile Cetus

Lo strumento di creazione liquidità di GTokenTool crea un pool su Cetus per il tuo token: colleghi il portafoglio, scegli token base e token di quotazione, inserisci prezzo iniziale e quantità, confermi la firma e il pool nasce con la liquidità già dentro.

La commissione di servizio è di **1 SUI per operazione**; il costo di creazione pool di Cetus e il gas di rete sono a parte.

## Video tutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Preparativi

1. Installa Sui Wallet (oggi si chiama Slush): [Installare e usare Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Nel portafoglio servono **due token** (base e di quotazione) e abbastanza SUI.
3. Controlla che i saldi di entrambi i token siano sufficienti, altrimenti l'aggiunta fallisce.

## Procedura

### 1. Apri la creazione liquidità e collega il portafoglio

Crea liquidità: [https://sui.gtokentool.com/zh-CN/LiquidityManagement/createPool](https://sui.gtokentool.com/zh-CN/LiquidityManagement/createPool)

In alto a destra controlla che la rete sia "Mainnet" e clicca "Collega portafoglio"; meglio usare Sui Wallet (Slush).

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="Collegamento del portafoglio in alto a destra"><figcaption><p>In alto a destra controlla la Mainnet e clicca "Collega portafoglio"</p></figcaption></figure>

### 2. Scegli token base e token di quotazione

* **Token base**: il token che hai emesso o che vuoi mettere nel pool (si sceglie tra quelli del portafoglio collegato);
* **Token di quotazione**: apri il menu e scegli SUI, USDC o USDT.

<figure><img src="../.gitbook/assets/en-sui3-cetus-stable-pair.png" alt="Scelta della coppia di token"><figcaption><p>Coppia: token base e token di quotazione</p></figcaption></figure>

### 3. Imposta il prezzo iniziale

Il "Prezzo di apertura" indica quanti token di quotazione vale 1 token base: se scrivi `0,001`, un token base viene prezzato 0,001 token di quotazione.

<figure><img src="../.gitbook/assets/en-sui3-cetus-stable-price.png" alt="Impostazione del prezzo iniziale"><figcaption><p>Prezzo di apertura: token di quotazione per 1 token base</p></figcaption></figure>

### 4. Inserisci la quantità da depositare

Scrivi la quantità di token di quotazione: quella di token base viene calcolata in automatico sul prezzo iniziale. Puoi anche usare le scorciatoie 20% / 50% / 80% / 100%.

<figure><img src="../.gitbook/assets/en-sui3-cetus-stable-amounts.png" alt="Quantità da depositare"><figcaption><p>Deposito: scrivi la quantità di quotazione, quella base si calcola da sola</p></figcaption></figure>

### 5. Clicca "Crea" e firma

Ricontrolla coppia, prezzo iniziale, quantità e il "Costo 1 SUI" mostrato in pagina, clicca il pulsante di creazione e conferma nel portafoglio pagando il costo di creazione del pool.

<figure><img src="../.gitbook/assets/en-sui3-cetus-stable-create.png" alt="Creazione e costi"><figcaption><p>Controlla il costo di 1 SUI, clicca il pulsante e firma nel portafoglio</p></figcaption></figure>

## Risultato e cose da sapere

* Se la pagina mostra l'hash della transazione e il pool compare su Suiscan / Cetus, la creazione è andata a buon fine.
* Il prezzo iniziale determina il prezzo di apertura del pool: controllalo prima di inviare; dopo la creazione è il mercato a muovere il prezzo.
* Servono saldi sufficienti di entrambi i token: se ne manca uno l'operazione fallisce.
* La commissione di servizio è di **1 SUI per operazione**; il costo di creazione pool di Cetus e il gas di rete sono a parte, fa fede quanto indica la pagina.

## Domande frequenti

### D: Che tipo di pool viene creato?

**R:** Questo strumento crea un pool di liquidità su Cetus; la pagina mostra costo attuale e coppie supportate.

### D: Come compilo il prezzo iniziale?

**R:** Con quanti token di quotazione vale 1 token base. Se un token base vale 0,01 USDT, scrivi 0,01.

### D: La creazione del pool è fallita, cosa faccio?

**R:** Di solito dipende da saldi insufficienti dei due token, da un prezzo iniziale anomalo o da congestione della rete: sistema il parametro e riprova.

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
