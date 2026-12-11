---
description: "Burn su Sui: distruggi i token che possiedi dalla pagina di gestione."
---

# Bruciare token Sui

La pagina di gestione token di GTokenTool include il burn: apri "Gestione token", cerca o seleziona il token e passa alla scheda "Burn" per distruggere la quota che hai nel portafoglio, senza cambiare pagina. Il burn riduce la supply totale in modo definitivo e avviene interamente on-chain.

La commissione di servizio è di **1 SUI per operazione**, il gas di rete è a parte.

## Video tutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Preparativi

1. Installa Sui Wallet (oggi si chiama Slush): [Installare e usare Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Nel portafoglio servono almeno **2 SUI**: 1 SUI di commissione più il gas di rete.
3. I token da bruciare devono essere nel portafoglio collegato.

## Procedura

### 1. Apri Gestione token e collega il portafoglio

Gestione token: [https://sui.gtokentool.com/zh-CN/Token/management](https://sui.gtokentool.com/zh-CN/Token/management)

In alto a destra controlla che la rete sia "Mainnet" e clicca "Collega portafoglio"; meglio usare Sui Wallet (Slush).

<figure><img src="../.gitbook/assets/en-sui2-connect-mainnet.png" alt="Collegamento del portafoglio in alto a destra"><figcaption><p>In alto a destra controlla la Mainnet e clicca "Collega portafoglio"</p></figcaption></figure>

### 2. Cerca o seleziona il token

In "Cerca token" incolla l'indirizzo del token e clicca "Cerca", oppure clicca direttamente il token da bruciare in "I miei token".

<figure><img src="../.gitbook/assets/sui-manage-burn-pick.png" alt="Ricerca o selezione del token"><figcaption><p>Cerca il token oppure scegli da "I miei token"</p></figcaption></figure>

### 3. Passa a "Burn" e inserisci la quantità

Clicca la scheda "Burn" in alto e scrivi in "Importo" quanti token vuoi distruggere.

<figure><img src="../.gitbook/assets/en-sui2-manage-burn.png" alt="Operazioni di gestione token"><figcaption><p>Gestione token: area operativa della scheda selezionata</p></figcaption></figure>

### 4. Clicca "Brucia" e conferma nel portafoglio

Controlla la quantità, clicca "Brucia" e conferma la transazione nella finestra del portafoglio. La pagina indica un costo di 1 SUI.

### 5. Controlla il risultato

A transazione riuscita la pagina mostra l'hash: cliccalo per aprire Suiscan e verificare il burn.

## Risultato e cose da sapere

* Se la pagina mostra l'hash della transazione e lo trovi su Suiscan, il burn è andato a buon fine.
* Il burn **riduce la supply totale per sempre e non si annulla**: controlla token e quantità prima di firmare.
* Serve l'autorità del token (TreasuryCap) per bruciare, e puoi bruciare solo la quota che il portafoglio possiede.
* La commissione è di **1 SUI per operazione**, il gas di rete è a parte.

## Domande frequenti

### D: Dove trovo il burn?

**R:** Apri "Gestione token", cerca o seleziona il token e clicca la scheda "Burn" in alto.

### D: Il burn si può annullare?

**R:** No. Riduce la supply per sempre e dopo la conferma non si torna indietro: ricontrolla la quantità.

### D: Perché mi dice che non ho i permessi?

**R:** Il burn richiede il TreasuryCap del token (autorità di mint e burn). Se l'hai trasferita a un altro indirizzo o rinunciata, non puoi procedere.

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
