---
description: "Aggiornare i dati del token su Sui: nome, simbolo e logo si modificano dalla pagina di gestione."
---

# Aggiornare le informazioni del token Sui

La pagina di gestione token di GTokenTool include la funzione "Modifica informazioni": apri "Gestione token", cerca o seleziona il token e passa alla scheda "Modifica informazioni" per cambiare nome, simbolo, logo e descrizione, senza cambiare pagina. Che la modifica sia possibile dipende dal fatto che il token abbia ancora l'autorità sui metadati.

## Video tutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Preparativi

1. Installa Sui Wallet (oggi si chiama Slush): [Installare e usare Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Nel portafoglio tieni un po' di SUI per il gas di rete.
3. Il portafoglio collegato deve avere l'autorità di modifica dei metadati di quel token.

## Procedura

### 1. Apri Gestione token e collega il portafoglio

Gestione token: [https://sui.gtokentool.com/zh-CN/Token/management](https://sui.gtokentool.com/zh-CN/Token/management)

In alto a destra controlla che la rete sia "Mainnet" e clicca "Collega portafoglio"; meglio usare Sui Wallet (Slush).

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="Collegamento del portafoglio in alto a destra"><figcaption><p>In alto a destra controlla la Mainnet e clicca "Collega portafoglio"</p></figcaption></figure>

### 2. Cerca o seleziona il token

In "Cerca token" incolla l'indirizzo e clicca "Cerca", oppure clicca il token da modificare in "I miei token". Dopo la selezione la scheda delle informazioni mostra nome, indirizzo di creazione, supply e le varie autorità.

<figure><img src="../.gitbook/assets/sui-manage-mint-pick.png" alt="Ricerca o selezione del token"><figcaption><p>Cerca il token oppure scegli da "I miei token"</p></figcaption></figure>

### 3. Passa a "Modifica informazioni"

Clicca la scheda "Modifica informazioni" in alto. Se l'autorità sui metadati risulta non posseduta, la scheda non compare e la modifica non è possibile.

### 4. Modifica i dati e conferma

Nella scheda cambia quello che serve (nome, simbolo, logo, descrizione...), ricontrolla, conferma e firma nel portafoglio pagando il gas.

### 5. Controlla il risultato

A transazione riuscita la pagina mostra l'hash: cliccalo per aprire Suiscan e verificare l'aggiornamento.

## Risultato e cose da sapere

* Se la pagina mostra l'hash della transazione e lo trovi su Suiscan, l'aggiornamento è andato a buon fine.
* Tutto dipende dall'autorità sui metadati: se l'hai rinunciata o trasferita la scheda "Modifica informazioni" non appare.
* Nome, simbolo e altri metadati si riflettono su portafogli ed explorer, ma dopo la modifica potrebbe servire svuotare la cache.
* Il gas di rete è a tuo carico; fa fede quanto indica la pagina.

## Domande frequenti

### D: Dove trovo "Modifica informazioni"?

**R:** Apri "Gestione token", seleziona il token e clicca la scheda "Modifica informazioni"; se la scheda non c'è, il portafoglio collegato non ha l'autorità sui metadati.

### D: Cosa posso modificare?

**R:** In genere nome, simbolo, logo e descrizione; fa fede l'elenco dei campi modificabili nel modulo "Modifica informazioni".

### D: Ho modificato ma il portafoglio non è cambiato?

**R:** Portafogli ed explorer spesso tengono in cache icona o nome vecchi: aspetta un po' oppure reimporta il token.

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
