---
description: Blocca i token LP (le quote di liquidità del DEX) per rendere pubblico un impegno sulla liquidità e riprendili allo sblocco.
---

# Bloccare la liquidità (LP lock)

Bloccare la liquidità significa bloccare i token LP del DEX, cioè le quote di liquidità. Una volta bloccati, nessuno può ritirare il pool prima dello sblocco: è così che un progetto rende pubblico il proprio impegno sulla liquidità.

Quello che viene bloccato è il token LP in sé, non i due asset dentro il pool: durante il blocco gli utenti continuano a comprare e vendere normalmente, semplicemente la liquidità non può essere ritirata.



## Preparativi

1. Un portafoglio EVM ([come installare MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), con la moneta nativa per il gas.
2. Il pool di liquidità già creato e i relativi token LP.
3. Una data di sblocco futura.

{% hint style="warning" %}
Se il token ha imposta sul trasferimento, dividendi (compresi quelli LP) o un limite massimo di possesso per indirizzo, aggiungi prima l'indirizzo del contratto di lock della rete attuale alla whitelist o alla lista di esclusione. Altrimenti il trasferimento verso il lock può essere tassato, i dividendi possono risultare anomali, oppure il blocco può fallire per superamento del limite per indirizzo.
{% endhint %}

## Passaggi

### 1. Connetti il portafoglio e scegli la rete

Apri [https://www.gtokentool.com/lplock?chainId=56](https://www.gtokentool.com/lplock?chainId=56), connetti il portafoglio e scegli la rete.

Se sei arrivato dall'ingresso liquidità della dashboard del token, la pagina precompila da sola l'indirizzo dei token LP del pool attuale e puoi passare direttamente al punto 3.

<figure><img src="../.gitbook/assets/en-lock2-connect-2026-12.png" alt=""><figcaption><p>Scegli Injected quando connetti il portafoglio</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-mx-lplock-form.png" alt=""><figcaption><p>Scegli la coppia e ricava l'indirizzo dei token LP</p></figcaption></figure>

### 2. Ricava l'indirizzo dei token LP

* **Router del DEX**: scegli il DEX con cui hai creato la liquidità, per esempio PancakeSwap V2.
* **Indirizzo del token / indirizzo dei token della coppia**: inserisci i due token della coppia. Puoi scegliere direttamente una moneta di base comune oppure incollare qualsiasi indirizzo di token.
* Clicca `Ricava l'indirizzo LP`: la pagina ricava l'indirizzo dei token LP dalla factory del DEX scelto e mostra nome e decimali.

Puoi anche passare alla modalità manuale e inserire direttamente l'indirizzo del contratto dei token LP.

### 3. Compila i parametri del blocco

* **Quantità bloccata (token LP)**: quanti token LP bloccare, senza superare il saldo del portafoglio.
* **Data di sblocco**: deve essere nel futuro.
* **Nome del blocco**: finisce nel contratto, puoi lasciarlo vuoto; per esempio "Liquidità bloccata 2 anni".

<figure><img src="../.gitbook/assets/en-lock2-lp-form-2026-12.png" alt=""><figcaption><p>Scegli la coppia, ricava l'indirizzo LP e compila i parametri del blocco</p></figcaption></figure>

### 4. Invia

Al primo blocco devi autorizzare i token LP al contratto di lock; se l'autorizzazione è già sufficiente, il passaggio viene saltato.

Clicca `Conferma il blocco della liquidità` e completa nel portafoglio le transazioni di autorizzazione e blocco. A operazione riuscita il blocco LP compare in [I miei blocchi](https://www.gtokentool.com/lockrecords?chainId=56).

<figure><img src="../.gitbook/assets/en-lock2-lp-submit-2026-12.png" alt=""><figcaption><p>Dopo il controllo clicca "Invia" e completa autorizzazione e blocco nel portafoglio</p></figcaption></figure>

## Risultati e cose da sapere

* In [I miei blocchi](https://www.gtokentool.com/lockrecords?chainId=56) blocchi token e blocchi LP sono elencati insieme, con quantità bloccata, quantità già sbloccata, data di sblocco e stato.
* Alla scadenza clicca `Sblocca` per riprendere i token LP.
* Prima della scadenza puoi `Proroga la durata` oppure `Aggiungi quantità`; il contratto non permette di ridurre la quantità bloccata.
* Il blocco non influisce sugli scambi: gli utenti comprano e vendono come prima, solo la liquidità bloccata non può essere ritirata prima dello sblocco.

<figure><img src="../.gitbook/assets/en-lock2-records-2026-12.png" alt=""><figcaption><p>Dopo la creazione il blocco è visibile in "I miei blocchi"</p></figcaption></figure>

## Domande frequenti

### D: Si bloccano token o BNB?

**R:** Si bloccano i token LP. I token LP rappresentano la tua quota nel pool, quindi bloccarli equivale a bloccare la stessa percentuale di liquidità.

### D: Il blocco della liquidità influisce sugli scambi degli utenti?

**R:** No. Gli utenti continuano a comprare e vendere normalmente; il progetto, prima dello sblocco, non può ritirare la parte di liquidità bloccata.

### D: Si può sbloccare in anticipo?

**R:** No. La data di sblocco è scritta nel contratto e prima della scadenza non si può ritirare nulla.

### D: Si può cambiare la data di sblocco?

**R:** Si può spostare più avanti, mai più indietro. In "I miei blocchi" clicca "Proroga la durata".

### D: Perché l'indirizzo LP non viene ricavato?

**R:** Controlla che il DEX sia quello giusto, che i due indirizzi dei token siano corretti e che la coppia abbia davvero liquidità creata su quel DEX. Se il calcolo fallisce puoi inserire l'indirizzo dei token LP a mano.

### D: Ho dimenticato la data di sblocco, cosa faccio?

**R:** Connetti il portafoglio con cui hai bloccato, apri [I miei blocchi](https://www.gtokentool.com/lockrecords?chainId=56): ogni voce mostra data di sblocco e stato attuale.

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
