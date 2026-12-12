---
description: Token con pool e dividendi LP, con l'imposta sugli scambi distribuita ai fornitori di liquidità in base al peso degli LP. Deploy su BSC 0.05 BNB.
---

# Token con pool (dividendi LP)

Il token con pool (dividendi LP) distribuisce una parte delle commissioni di acquisto e vendita ai veri fornitori di liquidità: chi ha aggiunto liquidità alla pool e detiene LP riceve i dividendi in proporzione alla sua quota. È il tipo giusto per i progetti che vogliono una pool più profonda, slippage più basso e un market making che dura nel tempo.

## Tutorial video

{% embed url="https://youtu.be/WJdb8kRyzGc" %}

I dividendi vanno solo agli LP, quindi la liquidità deve già esserci; l'"importo minimo di aggiunta alla pool" in pagina serve a bloccare le aggiunte sotto la soglia.

## Preparativi

1. Un portafoglio EVM: MetaMask o un qualsiasi portafoglio da browser che supporti la rete di destinazione. Per l'installazione vedi [Come installare il portafoglio MetaMask](../fu-zhu-xin-xi/metamask-installation.md).
2. Costi: su BSC la commissione di deploy del token con pool (dividendi LP) è **0.05 BNB**; per le altre reti fa fede quanto mostrato nella pagina di creazione. Il gas on-chain è a parte.
3. I dati del token: nome, simbolo, decimali (predefiniti 18) e offerta totale. Decimali e offerta, una volta on-chain, non si cambiano più.
4. Portafoglio marketing: l'indirizzo che riceve la commissione marketing; puoi cliccare "Usa il portafoglio attuale" per compilarlo al volo.
5. Impostazioni dei dividendi: importo minimo di aggiunta alla pool, exchange/router, token base e token dei dividendi.

## Passaggi

### 1. Scegli la rete e connetti il portafoglio

Apri la pagina di creazione [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56), scegli la rete dal menu in alto, clicca "Connetti portafoglio" in alto a destra e scegli **Injected** (portafoglio come estensione del browser, MetaMask per esempio).

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Scegli la rete dal menu in alto</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Scegli Injected quando connetti il portafoglio</p></figcaption></figure>

### 2. Scegli il pool (dividendi LP) e compila i dati di base

In "Scegli il tipo di token" clicca **Pool (dividendi LP)**, poi compila nome, simbolo, decimali, offerta totale e indirizzo del portafoglio marketing.

<figure><img src="../.gitbook/assets/en-lp-form1-2026-12.png" alt=""><figcaption><p>Scegli il pool (dividendi LP) e compila i dati di base</p></figcaption></figure>

### 3. Compila la coppia di scambio e le impostazioni dei dividendi

L'"importo minimo di aggiunta alla pool" si compila con la quantità di token della coppia che arriva davvero nel Pair: per esempio 5 se il token della coppia è USDT, l'equivalente in valore se è BNB. Le aggiunte sotto questo importo vengono annullate subito.

Poi scegli exchange/router, token base e token dei dividendi. Apri "Commissioni di acquisto e vendita" e imposta le imposte di acquisto e di vendita e la quota di dividendi LP.

<figure><img src="../.gitbook/assets/en-lp-form2-2026-12.png" alt=""><figcaption><p>Compila l'importo minimo di aggiunta alla pool e scegli la coppia di scambio</p></figcaption></figure>

### 4. Controlla i costi e fai il deploy

Verifica che la commissione di servizio per questo deploy sia **0.05 BNB**: le commissioni di rete del portafoglio sono a parte. Clicca "Crea token", controlla nel portafoglio rete, commissione della piattaforma e gas, poi conferma e aspetta che la transazione vada on-chain.

<figure><img src="../.gitbook/assets/en-lp-fee-2026-12.png" alt=""><figcaption><p>Controlla la commissione e clicca "Crea token"</p></figcaption></figure>

### 5. Dopo il deploy

La pagina mostra l'indirizzo del contratto e l'accesso a "Gestione token". Perché il token si possa comprare e vendere devi ancora creare la pool e aggiungere liquidità; i dividendi iniziano ad arrivare quando ci sono LP e volumi.

## Risultato e cose da sapere

* I dividendi vanno solo ai possessori di LP: chi non ha aggiunto liquidità non riceve nulla.
* Le aggiunte sotto l'importo minimo vengono annullate: prima di compilare controlla la quantità reale del token della coppia.
* I dividendi arrivano dalle commissioni di acquisto e vendita: con poco volume sono molto bassi.
* Di default l'imposta si applica solo agli scambi su DEX; se attivi la commissione sui trasferimenti, pagano anche i trasferimenti tra portafogli.

## Domande frequenti

### D: Cosa significa importo minimo di aggiunta alla pool?

**R:** È la quantità di token della coppia che arriva davvero nel Pair: le aggiunte sotto questo valore falliscono e tornano indietro.

### D: Chi riceve i dividendi LP?

**R:** Gli indirizzi che hanno aggiunto liquidità in quella pool e detengono LP, in proporzione alla loro quota.

### D: Se non aggiungo liquidità ci sono comunque dividendi?

**R:** No. I dividendi LP vanno solo ai fornitori di liquidità.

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

