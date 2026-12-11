---
description: Invia i risultati del bot di vendita follow-up a un gruppo Telegram.
---

# Impostare avvisi di vendita follow-up

Il bot di vendita follow-up può inviare al gruppo Telegram che scegli gli acquisti intercettati e l'esito delle vendite. Per usare la funzione devi prima recuperare l'ID del gruppo, aggiungere al gruppo il bot degli avvisi e poi tornare nella pagina della vendita follow-up per inserire quell'ID.

## Preparativi

1. Un account Telegram attivo e un gruppo che riceva gli avvisi (meglio iniziare con un gruppo di prova).
2. L'ID del gruppo. Puoi ottenerlo con un bot, come spiegato qui sotto. Nei supergruppi l'ID di solito inizia con `-100`.
3. La pagina del bot di vendita follow-up già aperta, pronta per il campo "ID del gruppo". La configurazione è descritta nella [guida al bot di vendita follow-up](solana-follow-up-robot-tutorial.md).

## Procedura

### 1. Recupera l'ID del gruppo Telegram

Nel gruppo invita <mark style="color:purple;">@raw\_data\_bot</mark> e invia `/start`. Il bot risponde con le informazioni complete del gruppo, ID compreso. Annota l'ID: ti servirà nella pagina della vendita follow-up.

Esempio (i numeri sono segnaposto: usa il tuo ID):

```
P.S. Your ID: 123456789
This group ID: -100xxxxxxxxxx
```

L'ID da inserire è quello di `This group ID`. Nei supergruppi inizia di solito con `-100`.

### 2. Invita il bot degli avvisi di vendita follow-up

Nello stesso gruppo invita <mark style="color:purple;">@hdjfnmdbot</mark>. Fatto questo, devi comunque attivare le notifiche nella pagina della vendita follow-up e inserire l'ID del gruppo, altrimenti gli avvisi non partono.

### 3. Inserisci l'ID del gruppo nella pagina della vendita follow-up

Apri: [https://sol.gtokentool.com/zh-CN/market/followUpSell](https://sol.gtokentool.com/zh-CN/market/followUpSell)

Sotto le regole di vendita trovi "Notifiche e infrastruttura". È una sezione facoltativa: il monitoraggio funziona anche senza compilarla. Nella pagina della vendita follow-up "Notifica Telegram" è attiva per impostazione predefinita. Nel campo "ID del gruppo" incolla l'ID copiato al passaggio precedente; il segnaposto dice "Inserisci l'ID del tuo gruppo Telegram".

<figure><img src="../../.gitbook/assets/a5-followupsell-telegram.png" alt="Notifica Telegram e ID del gruppo nella sezione Notifiche e infrastruttura"><figcaption><p>Inserisci l'ID del tuo gruppo Telegram nel campo apposito</p></figcaption></figure>

Dopo averlo inserito, avvia il monitoraggio e lascia la pagina aperta. Se la configurazione è corretta, nel gruppo arrivano i messaggi sulle vendite. L'immagine sotto è un vecchio esempio di formato degli avvisi: serve solo a mostrare la struttura del messaggio, non è il risultato di questa operazione.

<figure><img src="../../.gitbook/assets/photo_2025-07-18_11-28-52.jpg" alt="Esempio di messaggio di vendita su Telegram"><figcaption><p>Esempio di formato degli avvisi Telegram (non è il risultato di questa procedura)</p></figcaption></figure>

## Risultato e cose da sapere

* Se l'ID del gruppo è sbagliato, se <mark style="color:purple;">@hdjfnmdbot</mark> non è stato invitato o se "Notifica Telegram" è spenta, i messaggi non arrivano.
* "Notifiche e infrastruttura" è facoltativa: puoi monitorare anche senza ID del gruppo, semplicemente non riceverai avvisi su Telegram.
* Durante l'esecuzione della vendita follow-up la pagina deve restare aperta, altrimenti monitoraggio e avvisi possono interrompersi.
* Non pubblicare in giro ID personali o ID di gruppo reali.

## Domande frequenti

### D: Perché continuo a non ricevere gli avvisi?

**R:** Controlla in ordine: <mark style="color:purple;">@hdjfnmdbot</mark> è nel gruppo; nella pagina della vendita follow-up "Notifica Telegram" è attiva e l'ID del gruppo è corretto; il monitoraggio è partito e la pagina è ancora aperta.

### D: Posso fare vendita follow-up senza ID del gruppo?

**R:** Sì. La pagina lo indica come impostazione facoltativa e il monitoraggio funziona comunque. L'ID serve solo a decidere se inviare gli avvisi su Telegram.

### D: Dove si inserisce l'ID del gruppo?

**R:** Nella pagina descritta nella [guida al bot di vendita follow-up](solana-follow-up-robot-tutorial.md), dentro "Notifiche e infrastruttura", usando i campi "Notifica Telegram" e "ID del gruppo".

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
