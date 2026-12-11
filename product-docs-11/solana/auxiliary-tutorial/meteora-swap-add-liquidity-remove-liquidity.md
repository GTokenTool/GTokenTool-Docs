---
description: Come creare e ritirare liquidità DLMM / DAMM sull'interfaccia ufficiale di Meteora oppure in GTokenTool.
---

# Creare e rimuovere pool su Meteora swap

Meteora offre infrastruttura di liquidità su Solana, con pool dinamici e DLMM. Una volta creato il pool, il token può essere instradato da aggregatori come Jupiter (se compare o meno dipende dalle regole di Jupiter e dalla qualità del pool).

## Preparativi

1. Un portafoglio Solana con abbastanza token di destinazione e di quotazione (SOL/USDC e simili).
2. Se vuoi essere più facilmente indicizzato dagli aggregatori devi rispettare i requisiti di liquidità e non solo (fa fede la documentazione di Jupiter).
3. In alternativa puoi usare direttamente CreatePool di GTokenTool scegliendo **DLMM** o **DAMM V2**.

## Procedura

### Consigliato: GTokenTool

Apri [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool), scegli **DLMM** o **DAMM V2** e compila come nella guida corrispondente. Commissione di piattaforma **0.08 SOL per pool**.

### Interfaccia ufficiale (supporto)

1. Apri l'app di Meteora: [https://app.meteora.ag](https://app.meteora.ag) (gli ingressi per tipo di pool sono quelli della navigazione attuale). Trova Create Pool / crea pool:

<figure><img src="../../.gitbook/assets/en-solaux-meteora-pools-page.png" alt=""><figcaption></figcaption></figure>

2. Scegli Create Pool e seleziona il tipo di pool adatto al progetto (volatile / stabile e così via; alcune opzioni per meme possono bloccare la liquidità per sempre, leggi bene la descrizione).

<figure><img src="../../.gitbook/assets/en-solaux-meteora-choose-pool-type.png" alt=""><figcaption></figcaption></figure>

3. Scegli Base (il tuo token) e Quote (SOL/USDC e simili) e inserisci le quantità iniziali, che determinano il prezzo.

<figure><img src="../../.gitbook/assets/en-solaux-meteora-create-pool-form.png" alt=""><figcaption></figcaption></figure>

4. Dopo la conferma nel portafoglio arrivi alla pagina del pool, dove gestisci tutto con Deposit / Withdraw / Swap.

<figure><img src="../../.gitbook/assets/en-solaux-meteora-pool-page.png" alt=""><figcaption></figcaption></figure>

### Ritirare la liquidità

Nella pagina del pool ufficiale scegli **Withdraw**, oppure usa [Rimuovere liquidità](https://sol.gtokentool.com/zh-CN/liquidityManagement/remove) di GTokenTool (per DAMM V2 e simili va scelto il tipo di pool corretto).

## Domande frequenti

### D: Servono per forza 500 dollari di liquidità?

**R:** Era la soglia empirica indicata dalla vecchia documentazione per "finire più facilmente su Jupiter": non è un requisito on-chain per creare il pool. Fanno fede i requisiti attuali di quotazione e routing di Jupiter.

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
