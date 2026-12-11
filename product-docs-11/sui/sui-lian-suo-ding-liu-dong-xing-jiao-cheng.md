---
description: "Bloccare la liquidità su Sui: manda i token LP a un indirizzo bruciato e li blocchi per sempre."
---

# Bloccare liquidità Sui

Bloccare la liquidità significa mandare i token LP del pool a un indirizzo bruciato, da cui nessuno potrà più recuperarli: è così che dimostri alla community che la liquidità non verrà ritirata. Questa guida mostra l'invio diretto dal portafoglio; prima di operare accertati che la rete sia corretta e che il saldo copra il gas.

## Video tutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Preparativi

1. Sui Wallet (oggi Slush) installato e con il backup fatto: [Installare e usare Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Nel portafoglio i token LP da bloccare (quelli ricevuti dopo aver aggiunto liquidità).
3. Abbastanza SUI nel portafoglio per il gas.
4. L'indirizzo bruciato: `0x0000000000000000000000000000000000000000000000000000000000000000`

## Procedura

### 1. Apri il portafoglio e scegli l'invio

Apri il portafoglio, clicca `send` e trova il token LP ricevuto dopo l'aggiunta di liquidità.

<figure><img src="../.gitbook/assets/image (342).png" alt=""><figcaption></figcaption></figure>

### 2. Scegli il token LP da inviare

Seleziona il token LP da bloccare e clicca `Next Step`.

<figure><img src="../.gitbook/assets/image (343).png" alt=""><figcaption></figcaption></figure>

### 3. Inserisci l'indirizzo bruciato

Nel campo del destinatario incolla l'indirizzo bruciato (lo trovi nei preparativi) e clicca `Next Step`.

<figure><img src="../.gitbook/assets/image (344).png" alt=""><figcaption></figcaption></figure>

### 4. Scegli la quantità e conferma

Scegli la quantità da inviare (cioè la quota di liquidità da bloccare), clicca `confirm` e conferma la transazione nel portafoglio.

<figure><img src="../.gitbook/assets/image (346).png" alt=""><figcaption></figcaption></figure>

{% hint style="warning" %}
**Attenzione: questa operazione non si annulla.** I token LP inviati all'indirizzo bruciato non si recuperano più.
{% endhint %}

## Risultato e cose da sapere

* Confermata la transazione, i token LP finiscono all'indirizzo bruciato e la liquidità resta bloccata per sempre.
* Il blocco **non si annulla**: controlla token e quantità prima di firmare.
* L'indirizzo bruciato è quello tutto a zero, nessuna chiave privata lo controlla: verifica di averlo copiato bene.
* Il blocco riguarda solo la proprietà dei token LP, non cambia il funzionamento del pool.

## Domande frequenti

### D: Dopo il blocco si può sbloccare?

**R:** No. L'indirizzo bruciato non ha una chiave privata: una volta inviati, i token non si recuperano.

### D: Come controllo la percentuale bloccata?

**R:** Con la quantità inviata: se mandi tutti i token LP blocchi il 100%, se ne mandi una parte blocchi la quota corrispondente.

### D: Dopo il blocco il pool può ancora scambiare?

**R:** Sì. Il blocco limita solo il riscatto dei token LP e non tocca gli scambi normali del pool.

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
