---
description: "Creare un NFT su Solana: scegli la modalità NFT, carica l'immagine, compila nome e descrizione e imposta le autorità."
---

# Creare un NFT su Solana

La funzione NFT di GTokenTool serve a coniare NFT (token non fungibili) su Solana: carichi l'immagine, inserisci nome, simbolo e descrizione e, dopo la conferma, ottieni un oggetto digitale unico on-chain. Lo strumento segue lo standard Metaplex: non serve conoscere i dettagli del protocollo né scrivere codice.

Va bene per artisti digitali che pubblicano opere, per team che creano biglietti o tessere associative in NFT e per chiunque voglia coniare un ricordo on-chain. Se preferisci una versione con screenshot passo per passo, vedi [Come creare un NFT su Solana](solana-mint-nft.md).

## Video tutorial

{% embed url="https://youtu.be/6ZC8B5t1Qb8?si=qwP-sdUb3izH-Psy" %}

## Preparativi

1. Un portafoglio Solana ([come installare Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. La commissione di servizio è di 0.05 SOL. Aggiungendo il rent dell'account, le commissioni di rete e le altre voci, nel portafoglio serve più di 0.05 SOL: metti in conto circa 0.07 SOL, con l'importo definitivo che vedi in pagina prima di inviare.
3. Un VPN o un acceleratore, per avere una connessione stabile.
4. L'immagine dell'NFT (da caricare come logo) e le informazioni che ti servono.
5. Da mobile usa Phantom o il portafoglio Web3 di OKX: TP wallet non riesce a caricare il logo.

## Procedura

### 1. Collega il portafoglio Phantom

Apri la pagina di creazione: [https://sol.gtokentool.com/zh-CN/Token/createToken](https://sol.gtokentool.com/zh-CN/Token/createToken)

Clicca "Connetti portafoglio", conferma nel portafoglio e scegli il nodo **Main** (mainnet). Gli screenshot qui sotto sono fatti in testnet: per creare davvero l'NFT scegli Main.

<figure><img src="../../.gitbook/assets/en-soltokb-create-connect.png" alt=""><figcaption><p>Connessione del portafoglio e scelta della mainnet</p></figcaption></figure>

### 2. Scegli la modalità NFT e compila i dati

Seleziona "NFT" in "Modalità token": la pagina passa ai campi dedicati. Carica l'immagine dell'NFT e compila:

<figure><img src="../../.gitbook/assets/en-soltokb-nft-mode.png" alt=""><figcaption><p>Scelta della modalità NFT</p></figcaption></figure>

**Nome dell'NFT**: il nome, fino a 32 caratteri.

**Simbolo dell'NFT**: il simbolo, fino a 10 caratteri.

**Descrizione dell'NFT**: la presentazione di questo NFT.

### 3. Aggiungi i contatti (facoltativo)

Se vuoi mostrare i canali social del progetto, attiva l'interruttore "`Aggiungi contatti`" e compila solo i campi che ti servono.

<figure><img src="../../.gitbook/assets/en-soltokb-nft-social.png" alt=""><figcaption><p>Aggiunta dei contatti</p></figcaption></figure>

**Sito web**: l'indirizzo del sito del progetto.

**Telegram**: il link al gruppo o canale.

**Twitter**: il link a Twitter (X).

**Discord**: il link al server Discord.

### 4. Imposta le opzioni avanzate (facoltative)

Aprendo le opzioni avanzate decidi se rinunciare, già in creazione, alle seguenti autorità:

<figure><img src="../../.gitbook/assets/en-soltokb-nft-advanced.png" alt=""><figcaption><p>Impostazione delle autorità</p></figcaption></figure>

* **Rinuncia all'autorità di aggiornamento**: dopo la rinuncia non puoi più modificare i metadati dell'NFT (nome, simbolo, immagine e così via).
* **Rinuncia all'autorità di congelamento**: dopo la rinuncia non puoi più congelare i token nei portafogli dei possessori.
* **Rinuncia all'autorità di mint**: dopo la rinuncia non puoi più coniare altri esemplari.

### 5. Clicca "Confirm" per creare l'NFT

Controllati tutti i dati, clicca "`Confirm`". Il portafoglio mostra la richiesta di conferma della transazione: clicca "`Confirm`" anche lì per pagare le commissioni e completare la creazione.

<figure><img src="../../.gitbook/assets/en-soltokb-nft-deploy.png" alt=""><figcaption><p>Conferma nel portafoglio</p></figcaption></figure>

### 6. Controlla i dati dell'NFT

A creazione riuscita la pagina mostra l'indirizzo del contratto dell'NFT, che puoi copiare con un clic.

<figure><img src="../../.gitbook/assets/image (438).png" alt=""><figcaption><p>Indirizzo del contratto</p></figcaption></figure>

Da quel momento puoi entrare in "`Gestisci token`" e trovare l'NFT appena creato nell'elenco per gestirlo; in alternativa, cerca l'indirizzo del contratto nella barra di ricerca in alto. Puoi anche cercare l'indirizzo su [https://solscan.io](https://solscan.io), l'esploratore della blockchain Solana.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_13-07-10.png" alt=""><figcaption><p>L'NFT visualizzato nell'esploratore di blocchi</p></figcaption></figure>

## Risultato e cose da sapere

* Se la pagina mostra l'indirizzo del contratto e lo ritrovi nell'elenco NFT di "Gestisci token" o su Solscan, la creazione è conclusa.
* La rinuncia alle autorità non si annulla: pensaci bene prima di creare.

## Domande frequenti

### D: Per creare un NFT su Solana bisogna rendere pubblico il codice del contratto?

**R:** No. Su Solana i token sono account creati da un programma già pubblicato: tutti i token SPL usano lo stesso programma.

### D: Perché dopo la creazione il portafoglio mostra un token sconosciuto o nessuna immagine?

**R:** Phantom a volte aggiorna i dati in ritardo e serve un po' di tempo prima che compaiano logo e nome. Nel frattempo puoi cercare l'indirizzo del contratto su un esploratore Solana.

### D: Caricare l'immagine ha un costo?

**R:** No. La piattaforma usa IPFS e il caricamento è gratuito.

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
