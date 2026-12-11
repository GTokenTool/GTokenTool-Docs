---
description: "Mint su Sui: conia altri token già emessi direttamente dalla pagina di gestione."
---

# Mintare token su Sui

La pagina di gestione token di GTokenTool ha il mint integrato: apri "Gestione token", cerca o seleziona il token e passa alla scheda "Mint", senza cambiare pagina. Puoi coniare verso più indirizzi in un'unica operazione, comodo per distribuire premi o rimpinguare la liquidità.

La commissione di servizio è di **1 SUI per operazione** (fa fede quanto mostra la pagina), il gas di rete è a parte.

## Video tutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Preparativi

1. Installa Sui Wallet (oggi si chiama Slush): [Installare e usare Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Nel portafoglio servono almeno **2 SUI**: 1 SUI di commissione più il gas di rete.
3. Il portafoglio collegato deve avere l'autorità di mint (TreasuryCap) di quel token.

## Procedura

### 1. Apri Gestione token e collega il portafoglio

Gestione token: [https://sui.gtokentool.com/zh-CN/Token/management](https://sui.gtokentool.com/zh-CN/Token/management)

In alto a destra controlla che la rete sia "Mainnet" e clicca "Collega portafoglio"; meglio usare Sui Wallet (Slush).

<figure><img src="../.gitbook/assets/en-sui2-connect-mainnet.png" alt="Collegamento del portafoglio in alto a destra"><figcaption><p>In alto a destra controlla la Mainnet e clicca "Collega portafoglio"</p></figcaption></figure>

### 2. Cerca o seleziona il token

In "Cerca token" incolla l'indirizzo del token e clicca "Cerca"; in alternativa clicca direttamente il token in "I miei token".

<figure><img src="../.gitbook/assets/sui-manage-mint-pick.png" alt="Ricerca o selezione del token"><figcaption><p>Cerca il token oppure scegli da "I miei token"</p></figcaption></figure>

### 3. Passa a "Mint" e compila indirizzi e quantità

Con il token selezionato, clicca la scheda "Mint" in alto. Nell'area di lavoro scrivi "indirizzo,quantità" una riga per volta, oppure importa un file con "Carica file"; con "Aggiungi quantità automaticamente" puoi riempire in un colpo tutte le righe.

<figure><img src="../.gitbook/assets/en-sui2-manage-mint.png" alt="Operazioni di gestione token"><figcaption><p>Gestione token: area operativa della scheda selezionata</p></figcaption></figure>

### 4. Clicca "Mint" e conferma nel portafoglio

Ricontrolla indirizzi e quantità (attenzione ai decimali del token), clicca il pulsante di mint e conferma transazione e pagamento nella finestra del portafoglio.

### 5. Controlla il risultato

A transazione riuscita la pagina mostra l'hash: cliccalo per aprire Suiscan e verificare transazione e quantità coniate.

## Risultato e cose da sapere

* Se la pagina mostra l'hash della transazione e lo trovi su Suiscan, il mint è andato a buon fine.
* Può coniare solo il portafoglio che detiene l'autorità di mint (TreasuryCap); se l'hai rinunciata o trasferita non è più possibile.
* La quantità viene convertita secondo i decimali del token: controllali prima di scrivere, per non coniare troppo o troppo poco.
* La commissione è quella mostrata in pagina (al momento 1 SUI per operazione), il gas di rete è a parte.

## Domande frequenti

### D: Dove trovo il mint?

**R:** Apri "Gestione token", cerca o seleziona il token e clicca la scheda "Mint" in alto: non serve una pagina separata.

### D: Posso coniare verso più indirizzi in una volta?

**R:** Sì. Scrivi "indirizzo,quantità" una riga per indirizzo e firmi una sola volta.

### D: Perché il pulsante di mint non è attivo?

**R:** Di solito perché non hai selezionato un token, non hai collegato il portafoglio oppure il portafoglio collegato non ha l'autorità di mint su quel token.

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
