---
description: "Creazione di un NFT su Solana passo per passo: collega il portafoglio, carica l'immagine, compila i dati, imposta le autorità e conferma."
hidden: true
---

# Come creare un NFT su Solana

Questa guida segue l'ordine della pagina di creazione e spiega passo per passo come creare un NFT su Solana con GTokenTool: colleghi il portafoglio, scegli la modalità NFT, carichi l'immagine, compili i dati, imposti le autorità e confermi la creazione. Ogni passaggio ha lo screenshot dell'interfaccia, utile a chi opera per la prima volta.

È la stessa funzione descritta in [Creare un NFT su Solana](mint-nft.md), dove trovi anche la video dimostrazione.

## Preparativi

1. Un portafoglio Solana ([come installare Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. La commissione di servizio è di 0.05 SOL. Aggiungendo il rent dell'account, le commissioni di rete e le altre voci, nel portafoglio serve più di 0.05 SOL, con l'importo definitivo che vedi in pagina prima di inviare.
3. Un VPN o un acceleratore, per avere una connessione stabile.
4. L'immagine dell'NFT (da caricare come logo) e le informazioni che ti servono.
5. Da mobile usa Phantom o il portafoglio Web3 di OKX: TP wallet non riesce a caricare il logo.

## Procedura

### 1. Collega il portafoglio Phantom

Apri la pagina di creazione: [https://sol.gtokentool.com/zh-CN/Token/createToken](https://sol.gtokentool.com/zh-CN/Token/createToken), clicca "Connetti portafoglio" e scegli il nodo **Main** (mainnet). Gli screenshot qui sotto sono fatti in testnet: per creare davvero l'NFT scegli Main.

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-36-13.png" alt=""><figcaption><p>Clic su "Connetti portafoglio" e scelta della rete</p></figcaption></figure>

Dopo il clic si apre la finestra di scelta del portafoglio: seleziona Phantom e conferma la connessione nel portafoglio. Dentro deve esserci abbastanza SOL per la commissione di servizio di 0.05 SOL, il rent dell'account, le commissioni di rete e le altre voci; l'importo preciso è quello mostrato in pagina prima dell'invio.

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-37-11.png" alt=""><figcaption><p>Scelta del portafoglio Phantom</p></figcaption></figure>

A connessione riuscita, in alto a destra compare l'indirizzo del tuo portafoglio.

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-37-23.png" alt=""><figcaption><p>L'indirizzo del portafoglio in alto a destra</p></figcaption></figure>

### 2. Scegli la modalità NFT

Apri il menu "Modalità token" e seleziona "NFT": la pagina passa ai campi dedicati.

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-39-09.png" alt=""><figcaption><p>Scelta della modalità NFT</p></figcaption></figure>

### 3. Carica l'immagine dell'NFT

Clicca sull'area del logo e scegli l'immagine da usare come NFT. La pagina consiglia 1000×1000 pixel, con formati png, jpg e gif. Se il caricamento non funziona, cambia rete e riprova. A caricamento riuscito, immagine e nome del file compaiono nell'area di upload.

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-40-06.png" alt=""><figcaption><p>Caricamento dell'immagine dell'NFT</p></figcaption></figure>

### 4. Compila i dati dell'NFT

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-41-36.png" alt=""><figcaption><p>Compilazione dei dati dell'NFT</p></figcaption></figure>

**Nome dell'NFT**: il nome, fino a 32 caratteri.

**Simbolo dell'NFT**: il simbolo, fino a 10 caratteri.

**Descrizione dell'NFT**: la presentazione di questo NFT.

### 5. Compila i campi facoltativi

Sono tutti facoltativi: puoi lasciare vuoto quello che non ti serve.

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-44-41.png" alt=""><figcaption><p>Compilazione dei campi facoltativi</p></figcaption></figure>

**Sito web**: l'indirizzo del sito del progetto.

**Telegram**: il link al gruppo o canale.

**Twitter**: il link a Twitter (X).

**Discord**: il link al server Discord.

**Tag**: ne puoi aggiungere fino a 5. Scrivi il testo del tag e clicca "Aggiungi"; quelli che non ti servono si possono eliminare.

### 6. Imposta le opzioni avanzate (facoltative)

Attivando l'interruttore "Opzioni avanzate" decidi se rinunciare, già in creazione, alle seguenti autorità:

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-47-21.png" alt=""><figcaption><p>Opzioni avanzate</p></figcaption></figure>

**Rinuncia all'autorità di aggiornamento**: dopo la rinuncia non puoi più modificare i metadati dell'NFT (nome, simbolo, immagine e così via).

**Rinuncia all'autorità di congelamento**: dopo la rinuncia non puoi più congelare i token nei portafogli dei possessori.

### 7. Clicca "Conferma" per completare la creazione

Controllati tutti i dati, clicca "Conferma" e conferma il pagamento nella finestra del portafoglio. A creazione riuscita si apre la finestra "Token creato con successo" con l'indirizzo del contratto, che puoi copiare con un clic.

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-54-10.png" alt=""><figcaption><p>Creazione riuscita con indirizzo del contratto</p></figcaption></figure>

## Risultato e cose da sapere

* Se il popup mostra "Token creato con successo" e l'indirizzo del contratto, l'NFT è creato. Puoi verificarlo cercando l'indirizzo su [https://solscan.io](https://solscan.io), l'esploratore della blockchain Solana.
* La rinuncia alle autorità non si annulla: pensaci bene prima di creare.
* Se nel portafoglio non compaiono subito immagine o nome è normale: i dati vengono aggiornati in ritardo, nel frattempo controlla sull'esploratore di blocchi.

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
