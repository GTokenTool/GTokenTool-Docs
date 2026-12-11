---
description: Brucia una quantità di token dal portafoglio collegato e riduci la supply totale. Il burn è irreversibile.
---

# Bruciare token Solana

Lo strumento di burn di GTokenTool serve a bruciare i token che hai nel portafoglio: quelli bruciati vengono rimossi definitivamente dal portafoglio e la supply totale diminuisce. Non devi scrivere contratti: scegli il token, indichi la quantità e confermi nel portafoglio.

I team lo usano spesso per piani di deflazione o campagne di burn, per mostrare alla community un impegno di lungo periodo. Attenzione: un burn non garantisce che il prezzo salga.

## Preparativi

1. Un portafoglio Solana, per esempio Phantom ([come installare Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. Abbastanza SOL nel portafoglio. Il burn costa 0.01 SOL; le commissioni di rete le paga a parte il portafoglio collegato.
3. L'indirizzo del contratto del token da bruciare e la quantità prevista. Il token deve essere nel portafoglio collegato.

## Procedura

### 1. Collega il portafoglio

Apri la pagina di burn di [GTokenTool](https://www.gtokentool.com): [https://sol.gtokentool.com/zh-CN/Token/management/actions/burn-token](https://sol.gtokentool.com/zh-CN/Token/management/actions/burn-token)

Clicca in alto a destra per collegare il portafoglio, scegli Phantom e seleziona il nodo **Main** (mainnet). Gli screenshot qui sotto sono fatti in testnet: per operare davvero scegli Main.

<figure><img src="../../.gitbook/assets/en-soltokb-burn-connect.png" alt=""><figcaption><p>Connessione del portafoglio e scelta della rete</p></figcaption></figure>

### 2. Inserisci il token da bruciare

Inserisci l'indirizzo del token nel campo dedicato. A caricamento completato la pagina mostra i dati del token: controlla che sia quello giusto.

<figure><img src="../../.gitbook/assets/en-solburn-loaded.png" alt=""><figcaption><p>Inserimento del token e caricamento dei dati</p></figcaption></figure>

### 3. Imposta la quantità da bruciare

Scrivi la quantità in "Quantità da bruciare" oppure clicca 25%, 50%, 75% o Tutto per compilarla in proporzione. Sotto il campo vedi il saldo bruciabile del portafoglio, utile per il controllo.

{% hint style="warning" %}
Il burn non si annulla: i token bruciati escono definitivamente dalla circolazione e non tornano.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-solburn-amount.png" alt=""><figcaption><p>Inserimento o scelta della quantità da bruciare</p></figcaption></figure>

### 4. Invia il burn

Ricontrollata la quantità, clicca "`Conferma burn`" e conferma la transazione nella finestra del portafoglio. A transazione completata la pagina segnala che il burn è riuscito.


<figure><img src="../../.gitbook/assets/en-solburn-confirm.png" alt=""><figcaption><p>Conferma nel portafoglio</p></figcaption></figure>
<figure><img src="../../.gitbook/assets/en-solburn-success.png" alt=""><figcaption><p>Messaggio di burn riuscito</p></figcaption></figure>

## Risultato e cose da sapere

* Dopo il messaggio di successo, il saldo del portafoglio e la supply totale del token calano in proporzione.
* Prima di bruciare accertati di aver capito a cosa serve il burn e quale impatto ha sull'economia del progetto.
* Il burn è irreversibile: una volta eseguito, i token bruciati escono per sempre dalla circolazione. Controlla con attenzione la quantità prima di inviare, perché un errore può costarti denaro.

## Domande frequenti

### D: Cosa significa "chiudere l'account"?

**R:** Per ogni nuovo token che ricevi, Solana apre automaticamente sotto il tuo indirizzo un account di deposito dedicato. "Chiudere l'account" significa bruciare tutti i token presenti in quell'account e chiuderlo. Il tuo portafoglio non viene toccato: puoi stare tranquillo.

### D: Si possono bruciare gli NFT?

**R:** Qui si parla delle ricevute LP ottenute aggiungendo liquidità. Aggiungendo liquidità su Orca ricevi un NFT, che al momento non si può bruciare (burn del pool); oggi si possono bruciare gli LP di Raydium e Meteora.

### D: Dopo il burn del pool posso ancora ritirare la liquidità?

**R:** No. Dopo aver bruciato il pool non è più possibile ritirare la liquidità.

### D: Un burn si può annullare?

**R:** No. Dopo il burn i token sono rimossi definitivamente e non si recuperano.

### D: Il burn fa salire il prezzo?

**R:** Il burn in sé non garantisce un aumento di prezzo, ma ridurre la supply può creare un effetto di scarsità.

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
