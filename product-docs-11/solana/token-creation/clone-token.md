---
description: Inserisci l'indirizzo di un token esistente, leggi i suoi dati, modificali e crea con un clic un nuovo token indipendente.
---

# Clonare un token Solana

Lo strumento di clonazione di GTokenTool legge i parametri di un token Solana esistente (nome, simbolo, decimali, supply totale, descrizione, logo e così via) e li inserisce nel modulo di creazione. Puoi modificarli e creare con un clic un nuovo token: niente codice e nessun rischio di errori nel ricopiare i campi uno per uno.

Il risultato è un token nuovo e indipendente, con un indirizzo di contratto diverso dall'originale e nessun legame on-chain con esso. È utile a team e sviluppatori che vogliono pubblicare rapidamente token dello stesso tipo, fare prototipi o test.

## Video tutorial

{% embed url="https://youtu.be/MtE9KJR7yBw" %}

## Preparativi

1. Un computer o uno smartphone.
2. Un portafoglio Solana ([come installare Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
3. La commissione di servizio è di 0.05 SOL. Aggiungendo il rent dell'account, le commissioni di rete e le altre voci, nel portafoglio serve più di 0.05 SOL: metti in conto circa 0.15 SOL, con l'importo definitivo che vedi in pagina prima di inviare.
4. L'indirizzo del contratto del token da clonare (un indirizzo di token Solana valido).
5. Una connessione stabile. Se l'operazione fallisce, prova una rete più affidabile o attiva la modalità globale della VPN.

## Procedura

### 1. Collega il portafoglio

Apri la pagina di clonazione: [https://sol.gtokentool.com/zh-CN/Token/cloneToken](https://sol.gtokentool.com/zh-CN/Token/cloneToken)

In alto a destra puoi cambiare lingua. Scegli il nodo **Main**, poi clicca per collegare il portafoglio e conferma nel portafoglio. Gli screenshot qui sotto sono fatti in testnet: per operare davvero scegli Main.

<figure><img src="../../.gitbook/assets/Snipaste_2026-12-08_16-28-19.png" alt=""><figcaption><p>Connessione del portafoglio e scelta della rete</p></figcaption></figure>

### 2. Inserisci l'indirizzo del token da clonare

Incolla nel campo l'indirizzo del contratto del token da clonare.

<figure><img src="../../.gitbook/assets/Snipaste_2026-12-08_16-28-56.png" alt=""><figcaption><p>Inserimento dell'indirizzo del token</p></figcaption></figure>

Se non conosci l'indirizzo del contratto, lo trovi su piattaforme di quotazione o sull'esploratore. Ecco dove si trova su alcune piattaforme molto usate:

AVE ([https://ave.ai](https://ave.ai)):

<figure><img src="../../.gitbook/assets/1 (49).png" alt=""><figcaption><p>Pagina AVE</p></figcaption></figure>

Dexscreener ([https://dexscreener.com](https://dexscreener.com)):

<figure><img src="../../.gitbook/assets/2 (42).png" alt=""><figcaption><p>Pagina Dexscreener</p></figcaption></figure>

GMGN ([https://gmgn.ai](https://gmgn.ai)):

<figure><img src="../../.gitbook/assets/3 (38).png" alt=""><figcaption><p>Pagina GMGN</p></figcaption></figure>

PUMP ([https://pump.fun](https://pump.fun)):

<figure><img src="../../.gitbook/assets/4 (32).png" alt=""><figcaption><p>Pagina PUMP</p></figcaption></figure>

### 3. Controlla i dati letti

Dopo aver inserito l'indirizzo, lo strumento legge i dati del token originale e li inserisce nel modulo: nome, simbolo, decimali, supply totale, descrizione e logo. Verifica il risultato e accertati che sia il token che vuoi clonare.

<figure><img src="../../.gitbook/assets/Snipaste_2026-12-08_16-29-44.png" alt=""><figcaption><p>Controllo dei dati del token</p></figcaption></figure>

### 4. Modifica i dati e configura le autorità

Cambia i campi che ti servono, per esempio il nome completo oppure carica un nuovo logo (dimensione consigliata 1000×1000 pixel, formati png, jpg, gif; se il caricamento non funziona, cambia rete). I campi che non vuoi cambiare lasciali come sono.

Poi, nelle impostazioni delle autorità, decidi se rinunciare alle autorità di aggiornamento, congelamento e mint. Il significato è lo stesso della creazione normale: trovi il dettaglio in "Opzioni avanzate" della guida [Creare un token su Solana con un clic](token-creation.md).

<figure><img src="../../.gitbook/assets/Snipaste_2026-12-08_16-29-44.png" alt=""><figcaption><p>Modifica dei dati del token</p></figcaption></figure>

### 5. Invia e completa la clonazione

Controllati i dati, invia. Quando il portafoglio chiede di confermare la transazione, clicca "`Confirm`". Al termine, un popup mostra l'indirizzo del nuovo token.

<figure><img src="../../.gitbook/assets/Snipaste_2026-12-08_16-30-59.png" alt=""><figcaption><p>Conferma nel portafoglio</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2026-12-08_16-31-57.png" alt=""><figcaption><p>Indirizzo del contratto del nuovo token</p></figcaption></figure>

## Risultato e cose da sapere

* Se il popup mostra il nuovo indirizzo e il token compare in "Gestisci token", la clonazione è conclusa.
* Il nuovo token ha un indirizzo di contratto diverso dall'originale: è un token del tutto indipendente.
* La rinuncia alle autorità non si annulla: controlla la configurazione prima di inviare.

## Domande frequenti

### D: Il contratto del token clonato ha lo stesso indirizzo (CA) dell'originale?

**R:** No. Su Solana l'indirizzo del contratto (mint address) deriva da una coppia di chiavi specifica ed è unico. Anche con metadati identici il clone ha un indirizzo nuovo: è un progetto autonomo, senza alcun legame di asset on-chain con l'originale.

### D: Quanto costa clonare un token?

**R:** La tariffa è la stessa della creazione normale: 0.05 SOL di commissione di servizio, più commissioni di rete Solana e rent dell'account, quindi nel portafoglio serve più di 0.05 SOL. Fa fede quanto mostrato in pagina prima dell'invio.

### D: Si possono clonare anche i token Token-2022?

**R:** Sì. Lo strumento copia soprattutto i metadati dei token SPL e funziona anche con i Token-2022.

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
