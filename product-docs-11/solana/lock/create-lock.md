---
description: Bloccare su Solana token SPL / Token-2022 o LP fino a una data stabilita; creazione 0.02 SOL, ritiro alla scadenza 0.0001 SOL.
---

# Creare un blocco su Solana

Lo strumento **Crea blocco** di GTokenTool sposta una quantità di token SPL o Token-2022 (compresi gli LP) in un account di blocco dedicato, fino alla data di sblocco che imposti. Prima di quella data non si può ritirare nulla: è un **blocco temporale**, non una forma di protezione del prezzo.

Commissioni della piattaforma: **0.02 SOL per creazione** (in pagina: `Commissione: 0.02 SOL`), più le commissioni di rete e il rent dell'account di blocco. Alla scadenza, il ritiro da **Gestisci blocchi** costa altri **0.0001 SOL** più le commissioni di rete.

{% hint style="info" %}
Per ora la documentazione ha solo la pagina sulla creazione del blocco. Qui trovi entrambi i passaggi, **creazione** e **gestione**; la gestione si apre da https://sol.gtokentool.com/zh-CN/locks/managementLock
{% endhint %}

## Preparativi

1. Un portafoglio Solana ([come installare Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)) sulla rete **Solana Mainnet**.
2. Nel portafoglio i token o gli LP da bloccare, con **0.02 SOL** liberi per la commissione, più rent e commissioni di rete.
3. Un nome per il blocco (viene scritto nei metadati on-chain) e una data di sblocco **futura**, con ora (visualizzata secondo il fuso orario del browser).
4. La consapevolezza che prima della scadenza **non** si può annullare, accorciare o ritirare nulla, e che lo sblocco è **in un'unica soluzione**, non a rate giornaliere.

## Procedura

### A. Creare il blocco

### 1. Apri la pagina di creazione e collega il portafoglio

Apri: [https://sol.gtokentool.com/zh-CN/locks/createLock](https://sol.gtokentool.com/zh-CN/locks/createLock)

In alto a destra verifica la lingua e **Solana Mainnet**, poi clicca "Connect".

<figure><img src="../../.gitbook/assets/en-solliq-lock-create.png" alt="Modulo di creazione blocco vuoto"><figcaption><p>Crea blocco (non connesso / commissione: 0.02 SOL)</p></figcaption></figure>

### 2. Scegli il token o l'LP

Nel campo "Token o LP" scegli dalla lista oppure incolla direttamente l'indirizzo mint. Controlla il saldo disponibile prima di inserire la quantità.

### 3. Compila nome, quantità e data di sblocco

* **Nome del blocco**: serve a ritrovarlo in seguito tra i blocchi gestiti e nei registri on-chain.
* **Quantità da bloccare**: in unità di token; puoi usare le scorciatoie **25% / 50% / 75% / 100%**, senza superare il saldo.
* **Data di sblocco**: scegli una data e un'ora future; prima di allora non si ritira.

{% hint style="warning" %}
Controlla con attenzione l'ora di sblocco nel tuo fuso orario. Un blocco non si può accorciare né annullare: prima di procedere verifica di nuovo quantità e tipo di asset (token o LP).
{% endhint %}

### 4. Firma e invia

Verifica la riga **Commissione: 0.02 SOL** e invia: nel portafoglio paghi commissione di servizio, commissioni di rete e rent. I token o gli LP passano all'account di blocco. Salva la firma della transazione.

### B. Gestire il blocco (ritiro alla scadenza)

### 5. Apri Gestisci blocchi con lo **stesso** portafoglio che ha creato il blocco

Apri: [https://sol.gtokentool.com/zh-CN/locks/managementLock](https://sol.gtokentool.com/zh-CN/locks/managementLock)

<figure><img src="../../.gitbook/assets/en-solliq-lock-manage.png" alt="Elenco Gestisci blocchi vuoto"><figcaption><p>Gestisci blocchi (collega il portafoglio / commissione: gratuita)</p></figcaption></figure>

Con un altro portafoglio gli stessi blocchi non compaiono. Consultazione e filtri sono **gratuiti**; lo stato è di solito bloccato / ritirabile / ritirato.

### 6. Trova il blocco che ti interessa

Puoi cercare per indirizzo del token o dell'LP e filtrare per blocchi di token, blocchi di LP e stato. Controlla quantità e data: il ritiro è possibile solo quando lo stato è "ritirabile"; alla scadenza gli asset non tornano da soli nel portafoglio.

### 7. Ritira alla scadenza

Clicca ritira e conferma nel portafoglio. Il trasferimento di ritiro costa **0.0001 SOL** più le commissioni di rete. Gli asset tornano al portafoglio di ricezione collegato al blocco; salva la nuova firma e aggiorna la lista per verificare che lo stato sia passato a ritirato.

## Risultato e cose da sapere

* Si può bloccare qualsiasi SPL / Token-2022 presente nel portafoglio, **LP compresi** (bloccare gli LP dimostra che il pool non può essere svuotato prima della scadenza).
* Lo sblocco è a scogliera, in un'unica soluzione: non è un vesting lineare.
* Se la transazione fallisce, la commissione di creazione non viene addebitata (fa fede quanto mostrano pagina e catena).
* Se l'obiettivo è rinunciare per sempre al pool e non sbloccarlo a una data, usa invece [bruciare la liquidità](../liquidity-management/burn-liquidity.md).

## Domande frequenti

### D: Posso riprendere i token prima della scadenza?

**R:** No. Il blocco non si può nemmeno annullare o accorciare.

### D: Lo sblocco è progressivo?

**R:** No. Alla scadenza l'intero importo diventa ritirabile in una volta.

### D: Si possono bloccare gli LP?

**R:** Sì. Gli LP seguono lo stesso flusso di un normale token SPL.

### D: Quanto costa?

**R:** La creazione **0.02 SOL** più rent e commissioni di rete; il ritiro **0.0001 SOL** più commissioni di rete.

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
