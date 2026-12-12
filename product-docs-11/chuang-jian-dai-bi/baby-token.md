---
description: Token con dividendi per i possessori, con l'imposta sugli scambi convertita nel token dei dividendi e distribuita in base al possesso. Deploy su BSC 0.05 BNB.
---

# Token con dividendi per i possessori

Il token con dividendi per i possessori converte una parte delle commissioni di acquisto e vendita nel token dei dividendi che hai scelto e la distribuisce ai possessori in proporzione alla quota detenuta, purché superino il possesso minimo richiesto. Più token hai e più a lungo li tieni, più ricevi.

## Tutorial video

{% embed url="https://youtu.be/iSrT1XM9Aco" %}

I dividendi arrivano dalle transazioni reali: è il volume a determinare quanto si distribuisce. La logica del contratto è più complessa di quella di un token standard e il gas per transazione è più alto.

## Preparativi

1. Un portafoglio EVM: MetaMask o un qualsiasi portafoglio da browser che supporti la rete di destinazione. Per l'installazione vedi [Come installare il portafoglio MetaMask](../fu-zhu-xin-xi/metamask-installation.md).
2. Costi: su BSC la commissione di deploy del token con dividendi per i possessori è **0.05 BNB**; per le altre reti fa fede quanto mostrato nella pagina di creazione. Il gas on-chain è a parte.
3. I dati del token: nome, simbolo, decimali (predefiniti 18) e offerta totale. Decimali e offerta, una volta on-chain, non si cambiano più.
4. Portafoglio marketing: l'indirizzo che riceve la commissione marketing; puoi cliccare "Usa il portafoglio attuale" per compilarlo al volo.
5. Impostazioni dei dividendi: exchange/router, token base della pool e token dei dividendi. Per token base e token dei dividendi usa ERC-20 standard senza imposte.

## Passaggi

### 1. Scegli la rete e connetti il portafoglio

Apri la pagina di creazione [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56), scegli la rete dal menu in alto, clicca "Connetti portafoglio" in alto a destra e scegli **Injected** (portafoglio come estensione del browser, MetaMask per esempio).

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Scegli la rete dal menu in alto</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Scegli Injected quando connetti il portafoglio</p></figcaption></figure>

### 2. Scegli i dividendi per i possessori e compila i dati di base

In "Scegli il tipo di token" clicca **Dividendi per i possessori**, poi compila nome, simbolo, decimali, offerta totale e indirizzo del portafoglio marketing.

<figure><img src="../.gitbook/assets/en-holder-form1-2026-12.png" alt=""><figcaption><p>Scegli i dividendi per i possessori e compila i dati di base</p></figcaption></figure>

### 3. Compila la coppia di scambio e le impostazioni dei dividendi

In "Coppia di scambio e dividendi" scegli exchange/router, token base e token dei dividendi. Il token dei dividendi è quello che verrà pagato ai possessori, per esempio BNB o una stablecoin.

Nelle "Opzioni funzioni" apri "Commissioni di acquisto e vendita" e imposta le imposte di acquisto e di vendita e la quota destinata ai dividendi; soglia e altri dettagli dei dividendi si compilano nelle impostazioni che si aprono da lì. Sui token con dividendi, una volta attivate le commissioni, imposta di acquisto e imposta di vendita non possono essere entrambe a 0, altrimenti non si generano dividendi.

<figure><img src="../.gitbook/assets/en-holder-form2-2026-12.png" alt=""><figcaption><p>Scegli il token dei dividendi e imposta le commissioni</p></figcaption></figure>

### 4. Controlla i costi e fai il deploy

Verifica che la commissione di servizio per questo deploy sia **0.05 BNB**: le commissioni di rete del portafoglio sono a parte. Clicca "Crea token", controlla nel portafoglio rete, commissione della piattaforma e gas, poi conferma e aspetta che la transazione vada on-chain.

<figure><img src="../.gitbook/assets/en-holder-fee-2026-12.png" alt=""><figcaption><p>Controlla la commissione e clicca "Crea token"</p></figcaption></figure>

### 5. Dopo il deploy

La pagina mostra l'indirizzo del contratto e l'accesso a "Gestione token". Perché il token si possa comprare e vendere devi ancora aggiungere liquidità con lo strumento di creazione della pool; i dividendi iniziano ad arrivare quando ci sono volumi.

## Risultato e cose da sapere

* I dividendi si distribuiscono in base al peso del possesso: gli indirizzi sotto il possesso minimo richiesto non ricevono nulla.
* I dividendi arrivano dalle commissioni di acquisto e vendita: con poco volume sono molto bassi.
* Le commissioni non distribuite o non convertite tornano nel portafoglio marketing.
* Di default l'imposta si applica solo agli scambi su DEX; se attivi la commissione sui trasferimenti, pagano anche i trasferimenti tra portafogli.
* I contratti con dividendi consumano più gas: non sono l'ideale per chi fa molte transazioni su chain dove il gas costa.

## Domande frequenti

### D: Come faccio a ricevere i dividendi?

**R:** Tieni il token e raggiungi il possesso minimo impostato in pagina: quando le transazioni generano commissioni, la distribuzione avviene da sola in proporzione alla quota detenuta.

### D: Posso cambiare il token dei dividendi?

**R:** Il token dei dividendi si sceglie al deploy; dopo, fanno fede le voci che contratto e console mostrano come modificabili.

### D: Perché non arrivano dividendi?

**R:** Controlla che il token abbia volumi reali, che la commissione destinata ai dividendi non sia a 0 e che il saldo superi la soglia.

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

