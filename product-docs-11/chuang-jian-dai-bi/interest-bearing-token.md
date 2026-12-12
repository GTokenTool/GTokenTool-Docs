---
description: Token con interessi composti, con il saldo in portafoglio che cresce ogni giorno con capitalizzazione fino alla scadenza. Deploy su BSC 0.05 BNB.
---

# Token con interessi composti

Per il periodo impostato, il token con interessi composti fa crescere il saldo tenuto in portafoglio con capitalizzazione giornaliera: il saldo aumenta da solo con il passare del tempo e, alla scadenza, smette di crescere e resta al valore finale, senza tornare al capitale iniziale.

## Tutorial video

{% embed url="https://youtu.be/i4z7KIMp0WI" %}

È il tipo adatto ai progetti con un incentivo chiaro al possesso di lungo periodo. I parametri della capitalizzazione si possono impostare già al deploy, oppure lasciare spenti e configurare più tardi dalla console del token; una volta avviata la capitalizzazione, i parametri si bloccano.

## Preparativi

1. Un portafoglio EVM: MetaMask o un qualsiasi portafoglio da browser che supporti la rete di destinazione. Per l'installazione vedi [Come installare il portafoglio MetaMask](../fu-zhu-xin-xi/metamask-installation.md).
2. Costi: su BSC la commissione di deploy del token con interessi composti è **0.05 BNB**; per le altre reti fa fede quanto mostrato nella pagina di creazione. Il gas on-chain è a parte.
3. I dati del token: nome, simbolo, decimali (predefiniti 18) e offerta totale. Decimali e offerta, una volta on-chain, non si cambiano più.
4. Portafoglio marketing: l'indirizzo che riceve la commissione marketing; puoi cliccare "Usa il portafoglio attuale" per compilarlo al volo.
5. Parametri della capitalizzazione: tasso giornaliero, inizio della validità e durata in giorni; se non li attivi, dopo il deploy non maturano interessi.

## Passaggi

### 1. Scegli la rete e connetti il portafoglio

Apri la pagina di creazione [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56), scegli la rete dal menu in alto, clicca "Connetti portafoglio" in alto a destra e scegli **Injected** (portafoglio come estensione del browser, MetaMask per esempio).

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Scegli la rete dal menu in alto</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Scegli Injected quando connetti il portafoglio</p></figcaption></figure>

### 2. Scegli gli interessi composti e compila i dati di base

In "Scegli il tipo di token" clicca **Interessi composti**, poi compila nome, simbolo, decimali, offerta totale e indirizzo del portafoglio marketing.

<figure><img src="../.gitbook/assets/en-interest-form1-2026-12.png" alt=""><figcaption><p>Scegli gli interessi composti e compila i dati di base</p></figcaption></figure>

### 3. Imposta capitalizzazione e commissioni

Nelle "Opzioni funzioni" apri "Impostazioni della capitalizzazione": compila tasso giornaliero, inizio della validità e durata in giorni; alla scadenza il saldo smette di crescere e resta al valore finale.

Poi imposta, se ti servono, imposte di acquisto e di vendita e ritorno marketing. La logica di scambio dei token con interessi è più complessa e il gas è più alto rispetto a un token standard.

<figure><img src="../.gitbook/assets/en-interest-form2-2026-12.png" alt=""><figcaption><p>Imposta i parametri della capitalizzazione e le commissioni</p></figcaption></figure>

### 4. Controlla i costi e fai il deploy

Verifica che la commissione di servizio per questo deploy sia **0.05 BNB**: le commissioni di rete del portafoglio sono a parte. Clicca "Crea token", controlla nel portafoglio rete, commissione della piattaforma e gas, poi conferma e aspetta che la transazione vada on-chain.

<figure><img src="../.gitbook/assets/en-interest-fee-2026-12.png" alt=""><figcaption><p>Controlla la commissione e clicca "Crea token"</p></figcaption></figure>

### 5. Dopo il deploy

La pagina mostra l'indirizzo del contratto e l'accesso a "Gestione token". Perché il token si possa comprare e vendere devi ancora aggiungere liquidità con lo strumento di creazione della pool.

## Risultato e cose da sapere

* I parametri si possono cambiare prima di avviare la capitalizzazione; una volta avviata si bloccano e non si toccano più.
* Spegnere la capitalizzazione ferma solo la maturazione degli interessi: più avanti puoi riaccenderla.
* Alla scadenza il saldo smette di crescere e resta al valore finale, senza tornare al capitale iniziale.
* Se al deploy non attivi la capitalizzazione, puoi configurarla più tardi dalla console del token.
* I contratti con interessi consumano più gas: non sono l'ideale per chi fa molte transazioni su chain dove il gas costa.

## Domande frequenti

### D: Dopo l'avvio posso cambiare il tasso?

**R:** No. Si cambia prima di avviare la capitalizzazione; dopo l'avvio i parametri sono bloccati.

### D: Cosa succede se spengo la capitalizzazione?

**R:** Smette solo di maturare interessi, il saldo resta al valore attuale e più avanti puoi riaccenderla.

### D: Cosa succede alla scadenza?

**R:** La crescita si ferma e il saldo resta al valore finale: non torna al capitale iniziale.

### D: Appena emesso posso già fare trading?

**R:** No. Prima devi aggiungere liquidità con lo strumento di creazione della pool: solo allora il token si può comprare e vendere.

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

