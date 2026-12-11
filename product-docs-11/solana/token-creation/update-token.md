---
description: Se conservi l'autorità di aggiornamento, puoi modificare nome, simbolo, logo, descrizione e link social di un token.
---

# Aggiornare le informazioni di un token Solana

Questa guida spiega come modificare le informazioni on-chain (i metadati) di un token già emesso: nome, simbolo, logo, descrizione, sito web e link ai social. Si usa tipicamente per un rebranding, per cambiare logo o per correggere dati sbagliati al momento della creazione.

Se puoi farlo o no dipende dall'autorità di aggiornamento (update authority): serve che in creazione tu non abbia rinunciato a quell'autorità e che il portafoglio collegato la possieda. Una volta rinunciato, le informazioni non si cambiano più.

## Video tutorial

{% embed url="https://youtu.be/6J1c61mLBfI" %}

## Preparativi

1. Un portafoglio Solana che possiede l'autorità di aggiornamento del token.
2. Abbastanza SOL nel portafoglio per le commissioni: aggiornare le informazioni costa 0.05 SOL.
3. L'indirizzo del token da modificare e i nuovi dati: nome, simbolo, logo e così via.

## Procedura

### 1. Apri la pagina di aggiornamento e collega il portafoglio

Apri la pagina di aggiornamento del token: [https://sol.gtokentool.com/zh-CN/Token/management/actions/update](https://sol.gtokentool.com/zh-CN/Token/management/actions/update)

Collega il portafoglio e scegli il nodo **Main** (mainnet).

<figure><img src="../../.gitbook/assets/en-soltok-meta-connect-modal.png" alt=""><figcaption><p>Connessione del portafoglio e scelta della mainnet</p></figcaption></figure>

### 2. Inserisci il token e verifica l'autorità di aggiornamento

Inserisci l'indirizzo del token: la pagina lo carica e mostra i dati attuali.

<figure><img src="../../.gitbook/assets/en-soltok-meta-loaded.png" alt=""><figcaption><p>Inserimento dell'indirizzo per caricare i dati del token</p></figcaption></figure>

Se il portafoglio collegato non ha l'autorità di aggiornamento, in fondo alla pagina compare l'avviso che la modifica non è possibile. In quel caso passa a un portafoglio che possiede l'autorità; se invece l'autorità è già stata rinunciata, i dati di quel token non si possono più modificare.

<figure><img src="../../.gitbook/assets/en-soltok-meta-no-authority.png" alt=""><figcaption><p>Come appare la pagina senza autorità</p></figcaption></figure>

### 3. Compila i nuovi dati del token

Verificato che hai l'autorità di aggiornamento, compila i campi da cambiare:

**Nome del token**: il nome (per esempio GTEST). Accetta caratteri inglesi, cinesi o misti, fino a 32 caratteri.

**Simbolo del token**: il simbolo (per esempio GTT). Accetta caratteri inglesi, cinesi o misti, fino a 10 caratteri.

**Logo**: l'immagine del token, mostrata nel portafoglio e altrove; il file non deve superare 2 MB.

I campi seguenti sono facoltativi:

**Descrizione (facoltativa)**: una breve presentazione del token.

**Sito web**: l'indirizzo del sito del progetto.

**Telegram**: il link al gruppo o canale.

**Twitter**: il link a Twitter (X).

**Discord**: il link al server Discord.

### 4. Clicca "Conferma" e invia la modifica

Controllati i dati, clicca "Conferma" e, quando il portafoglio chiede di confermare la transazione, clicca "`Confirm`".

<figure><img src="../../.gitbook/assets/image (455).png" alt=""><figcaption><p>Conferma nel portafoglio</p></figcaption></figure>

{% hint style="warning" %}
In generale, se l'addebito è andato a buon fine la modifica è riuscita. Se il portafoglio ha addebitato le commissioni ma la pagina segnala un errore, non cliccare di nuovo: cerca prima l'indirizzo del contratto su un esploratore Solana e verifica se i dati sono già cambiati.
{% endhint %}

### 5. Verifica che la modifica sia andata a buon fine

Puoi controllare i dati del token nel portafoglio oppure cercare l'indirizzo del token su [Solscan](https://solscan.io/).

<figure><img src="../../.gitbook/assets/image (460).png" alt=""><figcaption><p>Confronto dei dati on-chain</p></figcaption></figure>

## Risultato e cose da sapere

* Se l'esploratore mostra i nuovi dati, la modifica è riuscita. I dati on-chain si aggiornano subito, mentre il portafoglio deve prima riscaricarli per mostrare le novità.
* Finché non rinunci all'autorità di aggiornamento puoi modificare i dati tutte le volte che vuoi. Per la solidità del progetto, però, conviene muoversi con criterio.

## Domande frequenti

### D: Quali informazioni posso aggiornare con GTokenTool?

**R:** Puoi modificare i metadati: nome completo, simbolo, logo, descrizione e relativi link.

### D: Quanto costa aggiornare le informazioni di un token?

**R:** L'aggiornamento costa 0.05 SOL.

### D: La modifica è immediata?

**R:** Sì. I dati on-chain si aggiornano all'istante, mentre nel portafoglio compaiono solo dopo che il portafoglio li ha riscaricati.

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
