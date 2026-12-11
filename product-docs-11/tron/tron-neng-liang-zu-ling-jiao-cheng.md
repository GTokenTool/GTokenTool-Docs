# Noleggio energia Tron

Lo strumento di noleggio energia di GTokenTool compra energia TRON a ore: scegli quantità e durata, paghi con il portafoglio e l'energia viene delegata all'indirizzo che paga, con accredito in circa **6 secondi**. Un trasferimento TRC-20 consuma circa 32.000 di energia e noleggiarla conviene di solito rispetto a bruciare TRX.

Il noleggio parte da **65.000** e arriva a **2.000.000.000** di energia per ordine; le durate disponibili sono 15 minuti, 1 ora, 3 ore e 1 giorno. Il prezzo segue il mercato ma con un tetto di **100 sun per unità di energia**: se il mercato supera il tetto l'ordine si ferma.

## Preparativi

1. TronLink, o un qualsiasi portafoglio browser che inietti l'oggetto di TRON.
2. Abbastanza TRX nel portafoglio per noleggio e spese di rete; l'energia viene delegata all'indirizzo che paga.
3. Quanta energia ti serve: un trasferimento TRC-20 normale consuma circa 32.000, il minimo per ordine è 65.000.
4. Rete "Mainnet".

## Procedura

### 1. Apri la pagina di noleggio energia

Apri la pagina: [https://tron.gtokentool.com/energy](https://tron.gtokentool.com/energy)

La pagina mostra il prezzo attuale dell'energia sul mercato, i quantitativi minimo e massimo per ordine e le durate disponibili.

<figure><img src="../.gitbook/assets/en-tron2-energy-form.png" alt="Ordine di noleggio energia"><figcaption><p>Indica quantità e durata</p></figcaption></figure>

### 2. Collega il portafoglio

Clicca "Collega portafoglio" in alto a destra e autorizza TronLink. L'energia viene delegata all'indirizzo del portafoglio che paga; il "destinatario del pagamento" che vedi in pagina è l'indirizzo di incasso del mercato e non va compilato.

### 3. Indica la quantità

In "Quantità noleggiata" scrivi l'energia che ti serve, tra 65.000 e 2.000.000.000 per ordine. Le scorciatoie aggiungono rapidamente 65.000, 100.000 o 1.000.000 di energia.

### 4. Scegli la durata

Le durate sono 15 minuti, 1 ora, 3 ore e 1 giorno. Noleggiare più a lungo costa solo un po' di più: scegli in base a quanto ti serve davvero.

### 5. Controlla la quotazione

Compilato il modulo, a destra vedi i dati dell'ordine, l'importo da pagare e i "trasferimenti stimati" possibili. La stima si basa su un prezzo fisso, ma il prezzo effettivo è quello di mercato al momento dell'ordine, protetto dal tetto di 100 sun per unità di energia.

Per esempio: 100.000 di energia per 1 ora vengono quotati circa **8,75 TRX**, con circa 3 trasferimenti TRC-20 standard stimati.

<figure><img src="../.gitbook/assets/en-tron2-energy-quote.png" alt="Quotazione energia"><figcaption><p>Dati dell'ordine, importo da pagare e trasferimenti stimati</p></figcaption></figure>

### 6. Paga e verifica l'accredito

Clicca "Paga ora" e conferma nel portafoglio. Dopo il pagamento l'energia arriva di solito in circa 6 secondi e la pagina interroga per un massimo di 90 secondi; appena è accreditata puoi riprendere a inviare transazioni.

{% hint style="info" %}
L'energia è un diritto d'uso comprato per una durata fissa: scade da sola, non richiede staking di TRX e non ha periodi di attesa per lo sblocco.
{% endhint %}

## Risultato e cose da sapere

* L'energia si compra al prezzo di mercato, minimo 65.000 per ordine, con tetto di 100 sun per unità.
* L'ordine viene creato solo se può essere eseguito alla quotazione indicata; le esecuzioni parziali non sono accettate e un noleggio fallito non costa nulla.
* L'energia viene delegata all'indirizzo del portafoglio che paga e arriva in circa 6 secondi.
* Un trasferimento TRC-20 consuma energia, mentre la banda copre solo la dimensione della transazione: conviene comunque tenere un po' di TRX nel portafoglio.
* L'energia scade alla fine del periodo: per continuare a usarla fai un nuovo ordine.

## Domande frequenti

### D: Se il noleggio fallisce mi addebitano qualcosa?

**R:** No. L'ordine viene creato solo se può essere eseguito e le esecuzioni parziali non sono accettate: un noleggio non concluso non genera costi.

### D: Serve fare staking di TRX per noleggiare energia?

**R:** No. Comprì energia per una durata fissa: scade da sola, senza staking e senza attese di sblocco.

### D: Perché il minimo è 65.000?

**R:** Il mercato rifiuta gli ordini da 64.000 e inferiori, quindi lo strumento parte da 65.000 per non creare ordini destinati a fallire.

### D: In quanto tempo arriva l'energia?

**R:** Di solito circa 6 secondi. La pagina interroga fino a 90 secondi e, appena accreditata, indica che puoi continuare.

### D: Serve energia o banda?

**R:** Un trasferimento TRC-20 consuma energia, la banda copre solo la dimensione della transazione. Se manca una delle due la transazione fallisce, quindi conviene tenere un po' di TRX nel portafoglio.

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
