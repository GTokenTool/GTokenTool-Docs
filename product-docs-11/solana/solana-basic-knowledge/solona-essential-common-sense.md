---
description: Prima di emettere token e creare pool su Solana conviene chiarire tipi di pool, significato delle autorità, differenza tra curva interna ed emissione in un clic.
---

# Essenziali per chi inizia su Solana

Prima di occuparti di token e liquidità su Solana, chiarisci tre cose: i tipi di pool, cosa significano le autorità e la differenza tra "curva interna" ed emissione in un clic. Ti risparmi parecchi errori.

## Preparativi

1. Un portafoglio installato (vedi [Installare Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. Un po' di SOL per commissioni di rete e commissione di servizio.
3. Un'idea chiara di cosa vuoi fare: emissione standard con pool creato da te, oppure il percorso con curva interna tipo Pump.

## Punti chiave

### I tipi di pool più comuni (in ottica Raydium)

* **AMM / AMM V4 (spesso chiamato V2 o pool standard)**: legato ai mercati OpenBook; scegliendo AMM V4 in CreatePool di GTokenTool il mercato si crea da solo. Il percorso tradizionale supporta poco i Token-2022.
* **CPMM**: pool a prodotto costante più recente, di norma **non richiede** un OpenBook creato a mano ed è più adatto ai Token-2022.
* **CLMM**: liquidità concentrata (idea simile a Uniswap V3), con fascia di prezzo impostabile, parametri più complessi e la possibilità di fare market making in una fascia più "stabile".

Su GTokenTool tutte queste voci stanno in [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool).

### A cosa serve ciascuna autorità

* **Rinunciare all'autorità di aggiornamento**: non puoi più cambiare nome, logo e altri metadati.
* **Rinunciare all'autorità di congelamento**: non puoi più congelare i conti token dei possessori; molti DEX chiedono la rinuncia al congelamento per creare il pool.
* **Rinunciare all'autorità di mint**: non puoi più coniare nuovi token e la supply diventa fissa.

Dopo la rinuncia di solito **non si torna indietro**: pianifica prima di emettere.

### Curva interna ed emissione in un clic

| Tipo | Pool di liquidità | A chi vanno i token | Controllo |
| --- | --- | --- | --- |
| Emissione su curva interna (tipo Pump) | Gestita di solito dalla curva del protocollo | Il team può non avere subito tutta la supply in circolazione | Molti vincoli di meccanismo |
| Emissione in un clic (SPL) | Devi creare il pool con [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool) | I token arrivano di solito prima al tuo portafoglio | Più autonomia su autorità e pool |

### Per creare il pool devo depositare tutta la supply?

No. Il primo deposito può essere una parte della supply e decidi tu quanto tenere da parte (senza superare il saldo del portafoglio e i limiti della supply).

### Il pool può essere "svuotato" comprando tutto?

Con il prodotto costante i token nel pool diminuiscono a ogni acquisto e il prezzo sale: in teoria si avvicina a zero, ma non si "compra tutto". **Non** inviare token all'indirizzo del pool come se fosse una ricarica: un trasferimento sbagliato può farti perdere i fondi.

### I soldi di chi compra dove finiscono?

Il denaro degli acquisti va nelle **riserve del pool**, non direttamente all'indirizzo del team. Per monetizzare tramite la liquidità il team deve [rimuovere la liquidità](../liquidity-management/remove-liquidity.md) secondo le regole, sempre che abbia gli LP e non li abbia bruciati o bloccati.

## Domande frequenti

### D: Come faccio a impedire il ritiro del pool?

**R:** Puoi [bruciare la liquidità](../liquidity-management/burn-liquidity.md) oppure [bloccare gli LP](../lock/create-lock.md). Le due cose sono diverse: bruciare significa rinunciare per sempre al diritto, bloccare significa non poterli toccare prima della scadenza.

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
