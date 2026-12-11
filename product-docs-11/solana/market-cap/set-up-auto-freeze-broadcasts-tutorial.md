---
description: Invia gli avvisi del congelamento automatico a un gruppo Telegram.
---

# Impostare avvisi di congelamento automatico

Il congelamento automatico può mandare al gruppo Telegram che scegli le situazioni che intercetta, così le controlli prima di agire; può anche lavorare insieme al congelamento automatico stesso. Per usare la funzione devi prima recuperare l'ID del gruppo, aggiungere al gruppo il bot degli avvisi e poi tornare nella pagina del congelamento automatico per attivare le notifiche e inserire l'ID.

## Preparativi

1. Un account Telegram attivo e un gruppo che riceva gli avvisi (meglio iniziare con un gruppo di prova).
2. L'ID del gruppo. Puoi ottenerlo con un bot, come spiegato qui sotto. Nei supergruppi l'ID di solito inizia con `-100`.
3. La pagina del congelamento automatico già aperta, pronta per il campo "ID del gruppo". La configurazione è descritta nella [guida al congelamento automatico Solana](solana-auto-freeze-tutorial.md).

## Procedura

### 1. Recupera l'ID del gruppo Telegram

Nel gruppo invita <mark style="color:purple;">@raw\_data\_bot</mark> e invia `/start`. Il bot risponde con le informazioni complete del gruppo, ID compreso. Annota l'ID: ti servirà nella pagina del congelamento automatico.

Esempio (i numeri sono segnaposto: usa il tuo ID):

```
P.S. Your ID: 123456789
This group ID: -100xxxxxxxxxx
```

L'ID da inserire è quello di `This group ID`. Nei supergruppi inizia di solito con `-100`.

### 2. Invita il bot degli avvisi di congelamento automatico

Nello stesso gruppo invita <mark style="color:purple;">@OfflineTxBot</mark>. Fatto questo, devi comunque attivare "Notifica Telegram" nella pagina del congelamento automatico e inserire l'ID del gruppo, altrimenti gli avvisi non partono.

### 3. Attiva le notifiche e inserisci l'ID del gruppo

Apri: [https://sol.gtokentool.com/zh-CN/market/autoFreeze](https://sol.gtokentool.com/zh-CN/market/autoFreeze)

Nelle impostazioni di monitoraggio apri "Impostazioni avanzate" (facoltative, chiuse per impostazione predefinita). Qui "Notifica Telegram" è **spenta** di default: devi attivarla a mano e poi inserire l'ID copiato al passaggio precedente nel campo "ID del gruppo", il cui segnaposto dice "Inserisci l'ID del tuo gruppo Telegram".

<figure><img src="../../.gitbook/assets/b3-autofreeze-telegram.png" alt="Attivazione della notifica Telegram e inserimento dell'ID del gruppo"><figcaption><p>Nella pagina del congelamento automatico la notifica Telegram è spenta: attivala e inserisci l'ID del gruppo</p></figcaption></figure>

Congelamento automatico e avvisi Telegram sono due interruttori indipendenti: puoi mandare solo gli avvisi, usare solo il congelamento o attivare entrambi. Dopo aver compilato, lascia la pagina aperta. L'immagine sotto è un vecchio esempio di formato degli avvisi: serve solo a mostrare la struttura del messaggio, non è il risultato di questa operazione.

<figure><img src="../../.gitbook/assets/Snipaste_2025-09-05_14-16-45.png" alt="Esempio di avviso di congelamento automatico su Telegram"><figcaption><p>Esempio di formato degli avvisi Telegram (non è il risultato di questa procedura)</p></figcaption></figure>

## Risultato e cose da sapere

* Se l'ID del gruppo è sbagliato, se <mark style="color:purple;">@OfflineTxBot</mark> non è stato invitato o se "Notifica Telegram" è spenta, i messaggi non arrivano.
* Nella pagina del congelamento automatico la notifica Telegram è spenta di default, al contrario della pagina della vendita follow-up (dove è attiva): prima accendi l'interruttore, poi inserisci l'ID.
* Durante l'esecuzione del congelamento automatico la pagina deve restare aperta, altrimenti monitoraggio e avvisi possono interrompersi.
* Non pubblicare in giro ID personali o ID di gruppo reali.

## Domande frequenti

### D: Perché continuo a non ricevere gli avvisi?

**R:** Controlla in ordine: <mark style="color:purple;">@OfflineTxBot</mark> è nel gruppo; nella pagina del congelamento automatico hai aperto "Impostazioni avanzate", attivato "Notifica Telegram" e inserito l'ID giusto; il monitoraggio è partito e la pagina è ancora aperta.

### D: Posso ricevere solo gli avvisi su Telegram senza attivare il congelamento?

**R:** Sì. La pagina precisa che congelamento automatico e avvisi Telegram sono interruttori indipendenti: puoi mandare solo gli avvisi oppure attivare entrambi.

### D: Dove si inserisce l'ID del gruppo?

**R:** Nella pagina descritta nella [guida al congelamento automatico Solana](solana-auto-freeze-tutorial.md), dentro "Impostazioni avanzate", usando "Notifica Telegram" e "ID del gruppo".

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
