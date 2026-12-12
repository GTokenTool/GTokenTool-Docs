---
description: Crea un token SPL su Solana con un clic, senza scrivere codice, e genera anche un indirizzo vanity per il contratto.
---

# Creare un token su Solana con un clic (indirizzo vanity)

Lo strumento di creazione token di GTokenTool trasforma l'emissione di un token SPL in un modulo guidato: inserisci nome, simbolo, decimali e supply, carichi il logo e, dopo la conferma, il token è online su Solana senza scrivere una riga di codice. Puoi anche generare un indirizzo vanity per il contratto e scegliere già in fase di creazione se rinunciare alle autorità di aggiornamento, congelamento e mint.

Questa guida riguarda i token SPL standard. Se ti serve un token con commissione sul trasferimento, vedi [Creare un token SPL Token-2022 con commissioni](token-2022-creation.md).

## Video tutorial

{% embed url="https://youtu.be/lWb8YsgsTTA?si=t8B6hd5b8YZ32Qix" %}

## Preparativi

1. Un portafoglio Solana ([come installare Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. La commissione di servizio è di 0.05 SOL. Aggiungendo il rent dell'account, le commissioni di rete e le altre voci, nel portafoglio serve più di 0.05 SOL: metti in conto circa 0.07 SOL o più, con l'importo definitivo che vedi in pagina prima di inviare.
3. Un VPN o un acceleratore, per avere una connessione stabile.
4. Il logo del token e le informazioni che ti servono (nome, simbolo, supply, descrizione, link social).
5. Da mobile usa Phantom o il portafoglio Web3 di OKX: TP wallet non riesce a caricare il logo.

## Procedura

### 1. Collega il portafoglio Phantom

Apri la pagina di creazione: [https://sol.gtokentool.com/zh-CN/Token/createToken](https://sol.gtokentool.com/zh-CN/Token/createToken)

Clicca "Connetti portafoglio", conferma nel portafoglio e scegli il nodo **Main** (mainnet). A connessione riuscita, in alto a destra compare l'indirizzo del tuo portafoglio. Gli screenshot qui sotto sono fatti in testnet: per creare davvero il token scegli Main.

<figure><img src="../../.gitbook/assets/en-soltokb-create-connect.png" alt=""><figcaption><p>Collegamento del portafoglio</p></figcaption></figure>

### 2. Scegli la modalità, compila i dati e carica il logo

Seleziona la modalità in "Modalità token" (questa guida crea un token SPL standard, quindi "Token standard") e compila i campi come segue:

<figure><img src="../../.gitbook/assets/en-soltokb-spl-details.png" alt=""><figcaption><p>Compilazione dei dati del token</p></figcaption></figure>

**Nome del token**: il nome del token (per esempio GTokenTool). Accetta caratteri inglesi, cinesi o misti, fino a 32 caratteri.

**Simbolo del token**: il simbolo (per esempio GTT). Accetta caratteri inglesi, cinesi o misti, fino a 10 caratteri.

**Decimali**: definiscono l'unità più piccola in cui il token si può dividere. Per i token SPL il massimo è 9; le impostazioni più comuni sono 6 (token di utilità) e 9 (applicazioni ad alta precisione), mentre 0 si usa di solito per gli NFT. Puoi seguire la tabella qui sotto:

<figure><img src="https://docs.slerf.tools/~gitbook/image?url=https%3A%2F%2F4224157678-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252F4xjUClsdH3VznI0Aws3J%252Fuploads%252F60ZDrvO0VnA1jOtAwlvi%252Fimage.png%3Falt%3Dmedia%26token%3D6ea135ca-037f-4519-8741-7e33c7a8f773&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=f0232ea0&#x26;sv=2" alt=""><figcaption><p>Valori di riferimento per i decimali</p></figcaption></figure>

**Supply totale**: la quantità emessa. Il limite dipende dai decimali: con 9 decimali non si superano i 10 miliardi, con 8 si arriva a 100 miliardi e così via.

**Descrizione (facoltativa)**: una breve presentazione del token.

**Logo**: l'immagine del token, che compare nel portafoglio e altrove; il file non deve superare 2 MB.

### 3. Aggiungi i contatti (facoltativo)

Se vuoi mostrare i canali social del progetto, attiva l'interruttore "`Aggiungi contatti`" e compila solo i campi che ti servono; gli altri puoi lasciarli vuoti.

<figure><img src="../../.gitbook/assets/en-soltokb-spl-social.png" alt=""><figcaption><p>Aggiunta dei contatti</p></figcaption></figure>

**Sito web**: l'indirizzo del sito del progetto.

**Telegram**: il link al gruppo o canale.

**Twitter**: il link a Twitter (X).

**Discord**: il link al server Discord.

### 4. Opzioni avanzate (facoltative)

**Contratto vanity**: se vuoi un indirizzo del contratto con un formato personalizzato, generane uno con la funzione vanity e usalo per creare il token.

<figure><img src="../../.gitbook/assets/en-soltokb-vanity-panel.png" alt=""><figcaption><p>Generazione del contratto vanity</p></figcaption></figure>

**Autorità**: qui decidi se rinunciare, già in creazione, alle autorità di aggiornamento, congelamento e mint, e se mintare il token su un altro indirizzo.

* **Rinuncia all'autorità di aggiornamento**: dopo la rinuncia non puoi più modificare i metadati del token (nome, simbolo, logo e così via).
* **Rinuncia all'autorità di congelamento**: dopo la rinuncia non puoi più congelare i token nei portafogli dei possessori.
* **Rinuncia all'autorità di mint**: dopo la rinuncia non puoi più creare nuovi token e la supply totale resta fissa. Rinunciare all'autorità di mint di solito rassicura gli investitori.
* **Mint su un indirizzo specifico**: il token viene mintato sull'indirizzo che indichi, non sul portafoglio che firma l'operazione.

<figure><img src="../../.gitbook/assets/en-soltokb-spl-advanced.png" alt=""><figcaption><p>Impostazioni avanzate</p></figcaption></figure>

{% hint style="warning" %}
La rinuncia alle autorità non si può annullare. Se in seguito vuoi aggiungere liquidità su Raydium, devi rinunciare all'autorità di congelamento e a quella di mint; per l'aggiornamento decidi tu, sapendo che dopo la rinuncia i metadati non si toccano più.
{% endhint %}

### 5. Clicca "Confirm" per creare il token

Controllati tutti i dati, clicca "`Confirm`". Il portafoglio mostra la richiesta di conferma della transazione: clicca "`Confirm`" anche lì per pagare le commissioni e completare la creazione.

<figure><img src="../../.gitbook/assets/en-soltokb-spl-deploy.png" alt=""><figcaption><p>Conferma nel portafoglio</p></figcaption></figure>

### 6. Controlla i dati del token

A creazione riuscita compare un popup con l'indirizzo del token: copialo e conservalo. Puoi anche cercare quell'indirizzo su [https://solscan.io](https://solscan.io), l'esploratore della blockchain Solana.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-08-47.png" alt=""><figcaption><p>Il token visualizzato nell'esploratore di blocchi</p></figcaption></figure>

## Risultato e cose da sapere

* Se compare l'indirizzo del token e il token si trova su Solscan, la creazione è conclusa. Da quel momento puoi creare un pool di liquidità e il token diventa scambiabile.
* È normale che per un po' il portafoglio mostri "token sconosciuto" o nessun logo: di solito è il ritardo con cui i portafogli aggiornano i dati. Trovi il dettaglio nelle domande frequenti.
* Le rinunce alle autorità di aggiornamento, congelamento e mint sono definitive. Se pensi di dover mintare altri token in futuro, in creazione non rinunciare all'autorità di mint.

## Domande frequenti

### D: Su Solana bisogna rendere pubblico il codice del contratto?

**R:** No. Su Solana i token sono account creati da un programma già pubblicato: tutti i token SPL usano lo stesso programma.

### D: Perché dopo la creazione il portafoglio mostra un token sconosciuto o nessun logo?

**R:** Phantom a volte aggiorna i dati in ritardo e servono un po' di minuti prima che compaiano logo e nome. Nel frattempo puoi cercare l'indirizzo del token su un esploratore Solana.

### D: Quando conviene rinunciare alle autorità?

**R:** I token per cui vuoi aggiungere liquidità su Raydium devono rinunciare all'autorità di congelamento e a quella di mint. Per l'autorità di aggiornamento dei metadati scegli tu, tenendo presente che dopo la rinuncia i metadati non si modificano più.

### D: Caricare il logo ha un costo?

**R:** No. La piattaforma usa IPFS e il caricamento è gratuito.

### D: Il logo del token è sparito: cosa faccio?

**R:** Probabilmente il token non rispetta i criteri di visualizzazione del portafoglio. Perché gli utenti vedano il logo, il token deve essere listato su CoinGecko o Birdeye.so; Phantom, per efficienza e consumo di risorse, non mostra il logo di tutti i token, soprattutto di quelli nuovi o con TVL e capitalizzazione bassi.

### D: Cos'è il simbolo del token?

**R:** È l'identificativo breve del token, di solito poche lettere maiuscole come SOL o USDC: corrisponde al campo "Simbolo del token" della pagina di creazione.

### D: Cosa sono i decimali e come li imposto?

**R:** I decimali definiscono l'unità più piccola in cui il token si può dividere. Per i token SPL il massimo è 9; le impostazioni più comuni sono 6 (token di utilità) e 9 (applicazioni ad alta precisione), mentre 0 si usa di solito per gli NFT.

### D: Perché rinunciare all'autorità di aggiornamento dei metadati?

**R:** Dopo la rinuncia le caratteristiche di base del token (nome, simbolo, immagine e così via) non si possono più cambiare. Si fa di solito per dare trasparenza al progetto e dimostrare che le informazioni del token non verranno più toccate.

### D: Cosa significa rinunciare all'autorità di congelamento?

**R:** Dopo la rinuncia il creatore non può più congelare o scongelare i token di nessun possessore, e questo aumenta la fiducia degli utenti.

### D: Cosa significa rinunciare all'autorità di mint?

**R:** Dopo la rinuncia, a emissione conclusa non si possono più creare nuovi token: la supply resta fissa e si evita l'inflazione.

### D: Come posso essere sicuro del token che ho creato?

**R:** Lo strumento di GTokenTool segue le pratiche di sicurezza standard della rete Solana. La chiave della sicurezza è proteggere la tua chiave privata e non condividerla con terze parti non affidabili.

### D: Quanto tempo serve per creare un token?

**R:** Di solito pochi minuti. Dopo aver compilato tutti i dati e pagato le commissioni, il token è attivo sulla rete Solana quasi subito.

### D: Posso mintare altri token SPL su Solana in un secondo momento?

**R:** Sì, a condizione di aver mantenuto l'autorità di mint in creazione. Se hai rinunciato a quell'autorità, non è più possibile.

### D: E se il gas non basta?

**R:** La commissione di servizio è di 0.05 SOL. Per creare il token e gli account collegati servono poi rent dell'account, commissioni di rete e altre voci: in totale circa 0.13 SOL, quindi controlla il saldo del portafoglio. Non è un prezzo fisso: fa fede quanto mostrato in pagina prima dell'invio.

### D: Il token non si trasferisce: perché?

**R:** Il destinatario deve prima creare il token account associato (per esempio con `spl-token create-account`).

### D: Ho rinunciato alle autorità per errore: posso tornare indietro?

**R:** No, la rinuncia è definitiva. Se per esempio hai bruciato l'autorità di mint (mint authority) non puoi più creare nuovi token, quindi pianifica bene prima di operare.

### D: Voglio mostrare icona e informazioni su CoinMarketCap e simili: cosa devo fare?

**R:** Devi caricare i metadati del token tramite Metaplex.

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
