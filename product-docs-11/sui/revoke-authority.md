---
description: "Rinunciare alle autorità su Sui: cedi l'autorità di mint o di freeze dalla pagina di gestione."
---

# Rinunciare all'autorità Sui

La pagina di gestione token di GTokenTool include "Rinuncia autorità": apri "Gestione token", cerca o seleziona il token, passa alla scheda "Rinuncia autorità", spunta le autorità da cedere e invia, senza cambiare pagina. La rinuncia è irreversibile: prima di confermare controlla token e tipo di autorità.

L'operazione **non ha commissione di servizio (0 SUI)**, si paga solo il gas di rete.

## Video tutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Preparativi

1. Installa Sui Wallet (oggi si chiama Slush): [Installare e usare Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Nel portafoglio tieni un po' di SUI per il gas di rete.
3. Il portafoglio collegato deve detenere l'autorità da cedere (mint / freeze).

## Procedura

### 1. Apri Gestione token e collega il portafoglio

Gestione token: [https://sui.gtokentool.com/zh-CN/Token/management](https://sui.gtokentool.com/zh-CN/Token/management)

In alto a destra controlla che la rete sia "Mainnet" e clicca "Collega portafoglio"; meglio usare Sui Wallet (Slush).

<figure><img src="../.gitbook/assets/en-sui2-connect-mainnet.png" alt="Collegamento del portafoglio in alto a destra"><figcaption><p>In alto a destra controlla la Mainnet e clicca "Collega portafoglio"</p></figcaption></figure>

### 2. Cerca o seleziona il token

In "Cerca token" incolla l'indirizzo e clicca "Cerca", oppure clicca il token in "I miei token".

<figure><img src="../.gitbook/assets/sui-manage-revoke-pick.png" alt="Ricerca o selezione del token"><figcaption><p>Cerca il token oppure scegli da "I miei token"</p></figcaption></figure>

### 3. Passa a "Rinuncia autorità" e spunta le voci

Clicca la scheda "Rinuncia autorità": la pagina mostra l'indirizzo del token e due interruttori:

* **Rinuncia all'autorità di freeze**
* **Rinuncia all'autorità di mint**

Spunta quello che serve e clicca "Rinuncia alle autorità selezionate". La pagina avvisa che l'operazione è irreversibile e che conviene cedere solo le autorità di cui non hai più bisogno.

<figure><img src="../.gitbook/assets/en-sui2-manage-revoke.png" alt="Operazioni di gestione token"><figcaption><p>Gestione token: area operativa della scheda selezionata</p></figcaption></figure>

### 4. Conferma nel portafoglio

Conferma la transazione nella finestra del portafoglio. Il costo è 0 SUI, si paga solo il gas di rete.

## Risultato e cose da sapere

* La rinuncia è **irreversibile**: senza autorità di mint non puoi più coniare, senza autorità di freeze non puoi più congelare o sbloccare indirizzi.
* Può eseguirla solo il portafoglio che detiene l'autorità; se l'hai già trasferita non è possibile.
* Controlla token e tipo di autorità prima di inviare, per non compromettere la gestione futura del progetto.
* La commissione di servizio è 0 SUI, si paga solo il gas di rete.

## Domande frequenti

### D: Dove trovo la rinuncia?

**R:** Apri "Gestione token", seleziona il token e clicca la scheda "Rinuncia autorità": nessuna pagina separata.

### D: Dopo la rinuncia si può tornare indietro?

**R:** No. L'autorità on-chain non si recupera, quindi verifica token e tipo di autorità prima di procedere.

### D: Che differenza c'è tra rinunciare al mint e al freeze?

**R:** Senza mint non puoi più coniare nuovi token; senza freeze non puoi più congelare o sbloccare indirizzi. Le due rinunce si fanno separatamente.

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
