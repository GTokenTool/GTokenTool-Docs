---
description: Rinuncia alle autorità di mint, congelamento e aggiornamento dei metadati di un token Solana. La rinuncia è definitiva.
---

# Gestire le autorità di un token Solana (mint, congelamento, rinuncia)

Questa guida spiega come rinunciare con GTokenTool alle tre autorità di un token Solana: mint, congelamento e aggiornamento dei metadati. Dopo la rinuncia queste impostazioni diventano immutabili e nemmeno il team del progetto può più toccarle: è il passaggio che molti progetti fanno prima di aprire gli scambi o di costruire la fiducia della community.

* **Rinuncia all'autorità di mint**: blocca la supply totale, dopo non si possono più creare nuovi token.
* **Rinuncia all'autorità di congelamento**: dopo non si può più congelare il token di nessun possessore.
* **Rinuncia all'autorità di aggiornamento**: blocca i dati del token (nome, icona e così via), che non si possono più modificare.

{% hint style="success" %}
I token emessi con GTokenTool con logo caricato hanno tutte e tre le autorità; i token emessi su altre piattaforme possono averne solo due o una. Qualunque sia la piattaforma di creazione, con GTokenTool puoi comunque rinunciare alle autorità.
{% endhint %}

## Video tutorial

{% embed url="https://www.youtube.com/watch?v=6J1c61mLBfI" %}

## Preparativi

1. Un portafoglio Solana che possiede le autorità del token. Solo il portafoglio che le detiene può firmare la rinuncia.
2. Abbastanza SOL nel portafoglio per le commissioni (la pagina indica 0.05 SOL di commissione di servizio).
3. L'indirizzo del token su cui operare.

## Procedura

### 1. Apri la pagina di rinuncia e collega il portafoglio

Apri la pagina di gestione delle autorità: [https://sol.gtokentool.com/zh-CN/Token/management/actions/permission](https://sol.gtokentool.com/zh-CN/Token/management/actions/permission)

Collega il portafoglio e scegli il nodo **Main** (mainnet).

<figure><img src="../../.gitbook/assets/en-soltok-auth-connect-modal.png" alt=""><figcaption><p>Connessione del portafoglio e scelta della mainnet</p></figcaption></figure>

### 2. Inserisci l'indirizzo del token e caricalo

Inserisci l'indirizzo del token in "Indirizzo del token" e caricalo. La pagina mostra i dati del token (nome, standard, supply totale) e la sezione "Controllo autorità" elenca le tre voci: rinuncia all'autorità di congelamento, di mint e di aggiornamento.

<figure><img src="../../.gitbook/assets/en-soltok-auth-loaded.png" alt=""><figcaption><p>Inserimento e caricamento dei dati del token</p></figcaption></figure>

### 3. Verifica quali autorità possiedi

Se una voce appare come un interruttore attivo, il portafoglio collegato possiede quell'autorità e può rinunciarvi.

<figure><img src="../../.gitbook/assets/image (506).png" alt=""><figcaption><p>Autorità ancora attive</p></figcaption></figure>

Se una voce riporta "Già rinunciata", il portafoglio non ha quell'autorità e non può operare. Puoi agire solo sulle autorità che possiedi.

<figure><img src="../../.gitbook/assets/en-soltok-auth-revoked.png" alt=""><figcaption><p>Autorità già rinunciata</p></figcaption></figure>

### 4. Scegli le autorità da rinunciare e conferma

Attiva gli interruttori delle autorità a cui vuoi rinunciare e clicca il pulsante di conferma (nell'interfaccia attuale "Conferma e firma"): il portafoglio mostra la richiesta di conferma. Dopo la conferma la pagina segnala che l'operazione è riuscita.

<figure><img src="../../.gitbook/assets/image (507).png" alt=""><figcaption><p>Conferma nel portafoglio</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (508).png" alt=""><figcaption><p>Messaggio di operazione riuscita</p></figcaption></figure>

{% hint style="warning" %}
Il pulsante di conferma si attiva solo dopo aver aperto almeno un interruttore.
{% endhint %}

## Risultato e cose da sapere

* Dopo il messaggio di successo, ricarica il token: le autorità rinunciate risultano "Già rinunciata".
* La rinuncia è permanente e non si può annullare. Prima di operare controlla di non aver sbagliato.
* La rinuncia non impedisce gli scambi e i trasferimenti normali del token.

## Domande frequenti

### D: Si può tornare indietro dopo aver rinunciato alle autorità?

**R:** No. La rinuncia è definitiva e non si può annullare.

### D: Perché rinunciare alle autorità?

**R:** La rinuncia rende il progetto più trasparente e rafforza la fiducia della community.

### D: A quali autorità conviene rinunciare per prime?

**R:** Di solito a quella di mint e a quella di congelamento, che garantiscono la supply e la sicurezza degli account dei possessori.

### D: La rinuncia influisce sugli scambi del token?

**R:** No, gli scambi e i trasferimenti normali non sono toccati.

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
