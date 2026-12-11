---
description: "Bloccare e sbloccare su Sui: congela o sblocca account dalla pagina di gestione."
---

# Bloccare e sbloccare Sui

La pagina di gestione token di GTokenTool include freeze e unfreeze: apri "Gestione token", cerca o seleziona il token e passa alla scheda "Congela account / Sblocca account" per mettere un indirizzo in blacklist o toglierlo; c'è anche il blocco globale e il suo sblocco, sempre senza cambiare pagina.

Perché funzioni, il token deve essere stato creato con la blacklist attiva e il portafoglio di gestione deve detenere l'autorità di freeze. La commissione di servizio è di **1 SUI per operazione**, il gas di rete è a parte.

## Video tutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Preparativi

1. Installa Sui Wallet (oggi si chiama Slush): [Installare e usare Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Nel portafoglio servono almeno **2 SUI**: 1 SUI di commissione più il gas di rete.
3. Il token deve essere stato emesso con l'opzione "Blacklist" e il portafoglio deve avere l'autorità di freeze.

## Procedura

### 1. Apri Gestione token e collega il portafoglio

Gestione token: [https://sui.gtokentool.com/zh-CN/Token/management](https://sui.gtokentool.com/zh-CN/Token/management)

In alto a destra controlla che la rete sia "Mainnet" e clicca "Collega portafoglio"; meglio usare Sui Wallet (Slush).

<figure><img src="../.gitbook/assets/en-sui2-connect-mainnet.png" alt="Collegamento del portafoglio in alto a destra"><figcaption><p>In alto a destra controlla la Mainnet e clicca "Collega portafoglio"</p></figcaption></figure>

### 2. Cerca o seleziona il token

In "Cerca token" incolla l'indirizzo e clicca "Cerca", oppure clicca il token in "I miei token".

<figure><img src="../.gitbook/assets/sui-manage-freeze-pick.png" alt="Ricerca o selezione del token"><figcaption><p>Cerca il token oppure scegli da "I miei token"</p></figcaption></figure>

### 3. Congela l'account (metti in blacklist)

Clicca la scheda "Congela account" e inserisci in "Indirizzo" quello da bloccare:

* **Blocca**: aggiunge l'indirizzo alla blacklist
* **Blocco globale**: blocca in una volta tutti i trasferimenti del token, utile per fermare subito una situazione critica
* **Sblocca globale**: ripristina i trasferimenti globali

<figure><img src="../.gitbook/assets/en-sui2-manage-freeze.png" alt="Operazioni di gestione token"><figcaption><p>Gestione token: area operativa della scheda selezionata</p></figcaption></figure>

Controlla l'indirizzo, clicca il pulsante corrispondente e conferma la transazione nel portafoglio (costo 1 SUI).

### 4. Sblocca l'account (togli dalla blacklist)

Clicca la scheda "Sblocca account", inserisci l'indirizzo da sbloccare, clicca "Rimuovi blocco" e conferma nel portafoglio.

<figure><img src="../.gitbook/assets/en-sui2-manage-unfreeze.png" alt="Operazioni di gestione token"><figcaption><p>Gestione token: area operativa della scheda selezionata</p></figcaption></figure>

### 5. Controlla il risultato

A operazione riuscita la pagina mostra l'hash: cliccalo per aprire Suiscan e verificare la transazione.

## Risultato e cose da sapere

* A operazione riuscita compare l'hash e la transazione si trova su Suiscan.
* Un indirizzo in blacklist non può inviare né ricevere quel token; dopo lo sblocco torna normale.
* Possono usare la funzione solo i token emessi con blacklist attiva e con l'autorità di freeze in mano al portafoglio di gestione.
* La commissione è di **1 SUI per operazione** (fa fede la pagina), il gas di rete è a parte; blocco globale e blocco singolo si contano separatamente.

## Domande frequenti

### D: Dove trovo il blocco?

**R:** Apri "Gestione token", seleziona il token e clicca la scheda "Congela account" o "Sblocca account": nessuna pagina separata.

### D: Perché mi dice che non posso bloccare?

**R:** Perché servono entrambe le condizioni: il token deve essere stato emesso con "Blacklist" e il portafoglio collegato deve avere l'autorità di freeze.

### D: Dopo il blocco si può ripristinare?

**R:** Sì. Passa a "Sblocca account", inserisci l'indirizzo e invia una volta.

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
