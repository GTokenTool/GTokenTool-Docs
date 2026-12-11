---
description: Come creare e ritirare liquidità sull'interfaccia ufficiale di Orca o in GTokenTool.
---

# Creare e rimuovere liquidità su Orca

Orca è uno dei DEX principali su Solana. Puoi creare il pool nell'interfaccia ufficiale di Orca oppure scegliere **Orca** in [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool) di GTokenTool.

## Preparativi

1. Un portafoglio Solana; tieni da parte la commissione di piattaforma (**0.08 SOL per pool** su GTokenTool) e i costi di account e rete lato Orca.
2. Saldo del token di destinazione e di quello di quotazione; conviene capire i parametri di pool stabile e liquidità concentrata.

## Procedura

### Consigliato: GTokenTool

1. Apri [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool).
2. Scegli **Orca**.
3. Compila prezzo iniziale e quantità da depositare, poi firma. Dettagli in [Creare un pool stabile su Orca](../liquidity-management/orca-create-stable-liquidity.md).

### Interfaccia ufficiale (supporto)

1. Apri la sezione liquidità/pool di [https://www.orca.so](https://www.orca.so) (la vecchia documentazione citava `orca.so/create-pool`) e collega il portafoglio. Compila i dati del token:

<figure><img src="../../.gitbook/assets/en-solaux-orca-create-pool-types.png" alt=""><figcaption></figcaption></figure>

2. Scegli coppia e tipo di pool e inserisci quantità o fascia di prezzo.

<figure><img src="../../.gitbook/assets/en-solaux-orca-concentrated-pool-range.png" alt=""><figcaption></figcaption></figure>

3. Conferma la transazione e salva i dati della posizione. La ritrovi in Liquidità / Portfolio:

<figure><img src="../../.gitbook/assets/en-solaux-orca-liquidity-pools.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-orca-portfolio-positions.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-orca-create-position-panel.png" alt=""><figcaption></figcaption></figure>

4. Per uscire, dalla pagina della posizione riduci la liquidità o chiudi la posizione, confermando nel portafoglio.

<figure><img src="../../.gitbook/assets/image (315).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (316).png" alt=""><figcaption></figcaption></figure>

## Domande frequenti

### D: Le posizioni si possono condividere con i pool Raydium?

**R:** No. Le posizioni di DEX diversi non sono intercambiabili: al momento della rimozione devi scegliere la piattaforma giusta.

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
