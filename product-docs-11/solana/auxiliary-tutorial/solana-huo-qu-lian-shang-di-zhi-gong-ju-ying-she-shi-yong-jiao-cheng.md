---
description: Riconoscere i tipi di indirizzo più comuni su Solana e verificare mint, ATA, pool e firme delle transazioni con explorer e strumenti.
hidden: true
---

# Mappare gli indirizzi on-chain Solana

Quando emetti un token, crei un pool o blocchi liquidità su Solana incontri diversi tipi di "indirizzo": indirizzo del portafoglio, mint del token, associated token account (ATA), pool di liquidità, Market ID, firma della transazione. Capire come sono collegati riduce gli errori di invio e i pool cercati invano.

## Video tutorial

{% embed url="https://youtu.be/KfXJ33sZi3Y" %}

## Preparativi

1. Apri [Solscan](https://solscan.io) o [Solana Explorer](https://explorer.solana.com) nel browser.
2. Prepara la stringa da verificare (copiala dal messaggio di successo di GTokenTool o dall'attività del portafoglio).
3. Rete **Mainnet**.

## Procedura

### 1. Distingui i tipi di indirizzo

| Tipo | Cos'è | A cosa serve di solito |
| --- | --- | --- |
| Indirizzo del portafoglio | L'account dell'utente | Ricevere fondi, collegare DApp |
| Mint | L'"identità del contratto" del token | Risultato dell'emissione, scelta del token per il pool |
| ATA | Il conto token di un certo mint dentro un portafoglio | Posizioni, recupero del rent |
| Pool / AMM ID | L'account del pool di liquidità | Trading, ritiro dal pool, bruciatura |
| OpenBook Market ID | Il mercato dell'order book (se ancora presente) | Vecchio AMM ufficiale; con AMM V4 di GTokenTool di solito si crea in automatico |
| Firma della transazione | L'ID di una transazione | Consultare i dettagli sull'explorer |

### 2. Incolla e cerca sul block explorer

Incolla l'indirizzo o la firma nella barra di ricerca di Solscan:

* La pagina del mint mostra supply, autorità e possessori.
* La pagina della transazione mostra l'elenco delle istruzioni e gli account interni (spesso ci trovi il mercato o il pool appena creato).
* La pagina dell'account mostra saldo dei token e owner.

### 3. Confronta con la pagina di GTokenTool

* Emissione riuscita → salva il **mint**.
* CreatePool riuscito → salva l'**indirizzo del pool / gli LP** (se nei dettagli compare un account Market, salva anche quello).
* Blocco → verifica l'account di blocco in Gestisci blocchi e nei dettagli della transazione.
* Gli strumenti come recupero del rent e migrazione lavorano su **ATA / conti token**, non sul mint in sé.

### 4. Assistente wallet locale (facoltativo)

Se usi l'[assistente wallet locale](https://sol.gtokentool.com/zh-CN/walletManagement/walletAssistant), salva le chiavi private cifrate solo su dispositivi fidati, così più strumenti possono usarle; il backup resta comunque compito tuo.

## Risultato e cose da sapere

* Gli indirizzi Solana sono in Base58 e misurano di solito 32-44 caratteri; cambiando un carattere l'indirizzo può sembrare valido ma **i fondi non si recuperano**. Controlla sempre tutto prima di inviare: vedi [Precauzioni per gli indirizzi Solana](../solana-basic-knowledge/precautions-for-using-solana-addresses.md).
* Non inviare token "all'indirizzo del pool" come se fosse una ricarica: per aggiungere liquidità servono le istruzioni di deposito ufficiali o dello strumento.

## Domande frequenti

### D: Perché nel video gli ingressi sono diversi da oggi?

**R:** Dopo il restyling alcuni strumenti sono stati accorpati (per esempio la creazione pool è tutta in CreatePool). Fanno fede gli URL attuali e la tabella di questa pagina; il video serve come riferimento concettuale.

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
