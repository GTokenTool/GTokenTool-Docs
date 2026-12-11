---
description: Blocca token ERC-20 fino a una data stabilita e riprendili allo sblocco; sono previsti proroga e aggiunta di quantità.
---

# Creare un blocco token

Il blocco token mette una quantità precisa di token in un contratto di lock: prima della data di sblocco nessuno può ritirarli in anticipo. Si usa spesso per quote del team, tesoreria della community e allocazioni agli investitori, cioè quando serve un impegno pubblico.

Il blocco resta scritto on-chain e la community può verificarlo su un block explorer. Alla scadenza torni su [I miei blocchi](https://www.gtokentool.com/lockrecords?chainId=56), clicchi "Sblocca" e riprendi i token.



## Preparativi

1. Un portafoglio EVM ([come installare MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), con la moneta nativa per il gas.
2. Il token ERC-20 da bloccare e un saldo sufficiente a coprire la quantità.
3. Una data di sblocco futura.

{% hint style="warning" %}
Se il token ha imposta sul trasferimento, dividendi (compresi quelli LP) o un limite massimo di possesso per indirizzo, aggiungi prima l'indirizzo del contratto di lock della rete attuale alla whitelist o alla lista di esclusione. Altrimenti il trasferimento verso il lock può essere tassato, i dividendi possono risultare anomali, oppure il blocco può fallire per superamento del limite per indirizzo.
{% endhint %}

La pagina mostra l'indirizzo del contratto di lock della rete selezionata: cambia da rete a rete.

## Passaggi

### 1. Connetti il portafoglio e scegli la rete

Apri [https://www.gtokentool.com/tokenlock?chainId=56](https://www.gtokentool.com/tokenlock?chainId=56), connetti il portafoglio e scegli la rete.

<figure><img src="../.gitbook/assets/en-lock2-connect-2026-12.png" alt=""><figcaption><p>Scegli Injected quando connetti il portafoglio</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-mx-tokenlock-form.png" alt=""><figcaption><p>Compila i parametri del blocco token</p></figcaption></figure>

### 2. Compila i dati del blocco

* **Indirizzo del token**: l'indirizzo del contratto ERC-20 da bloccare. Una volta inserito vengono letti nome, simbolo, decimali e saldo del portafoglio.
* **Quantità da bloccare**: quanti token bloccare, senza superare il saldo. Con `Massimo` accanto inserisci tutto in un clic.
* **Data di sblocco**: deve essere nel futuro, i token si sbloccano solo alla scadenza.
* **Nome del blocco**: finisce nel contratto, puoi lasciarlo vuoto; per esempio "Blocco del team", massimo 200 caratteri.

<figure><img src="../.gitbook/assets/en-lock2-token-form-2026-12.png" alt=""><figcaption><p>Inserisci indirizzo del token, quantità, data di sblocco e nome del blocco</p></figcaption></figure>

### 3. Invia

Al primo blocco devi autorizzare il token al contratto di lock; se l'autorizzazione già copre la quantità, il passaggio viene saltato.

<figure><img src="../.gitbook/assets/en-lock2-token-submit-2026-12.png" alt=""><figcaption><p>Clicca "Conferma il blocco" e completa autorizzazione e blocco nel portafoglio</p></figcaption></figure>

Clicca `Conferma il blocco` e completa nel portafoglio le transazioni di autorizzazione e blocco. A operazione riuscita il blocco compare in [I miei blocchi](https://www.gtokentool.com/lockrecords?chainId=56).

## Risultati e cose da sapere

* In [I miei blocchi](https://www.gtokentool.com/lockrecords?chainId=56) vedi quantità bloccata, sbloccabile e sbloccata, più la data di sblocco.
* Alla scadenza clicca `Sblocca` per riprendere i token.
* Prima della scadenza puoi ancora:
  * `Proroga la durata`: sposta la data di sblocco più avanti;
  * `Aggiungi quantità`: aggiungi token. Il contratto permette solo di aumentare la quantità bloccata, mai di ridurla.

Per il dettaglio completo vedi [I miei blocchi: sblocco, proroga e nuovi blocchi](lock-records.md).

<figure><img src="../.gitbook/assets/en-lock2-records-2026-12.png" alt=""><figcaption><p>Dopo la creazione il blocco è visibile in "I miei blocchi"</p></figcaption></figure>

## Domande frequenti

### D: Posso sbloccare prima della scadenza?

**R:** No. La data di sblocco è scritta nel contratto di lock e prima della scadenza nessuno può ritirare: è proprio questo che rende il blocco credibile per la community.

### D: Posso cambiare la data di sblocco?

**R:** Puoi spostarla più avanti, mai più indietro. In "I miei blocchi" clicca "Proroga la durata" e scegli una data successiva.

### D: Posso fare più blocchi separati?

**R:** Sì. Ogni blocco genera una voce a sé; puoi anche cliccare "Aggiungi quantità" su un blocco esistente per aggiungere token.

### D: I dati del blocco sono pubblici?

**R:** Sì. Indirizzo del contratto di lock, data di sblocco e quantità sono on-chain, e la community può verificarli su un block explorer.

### D: Perché con un token con imposte o dividendi devo prima aggiornare la whitelist?

**R:** Perché il contratto di lock riceve i token come un indirizzo qualsiasi. Se il token tassa i trasferimenti, distribuisce dividendi o limita il possesso per indirizzo, il blocco può essere tassato, produrre dividendi anomali o fallire. Aggiungi il contratto di lock alla whitelist o alla lista di esclusione e poi blocca.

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
