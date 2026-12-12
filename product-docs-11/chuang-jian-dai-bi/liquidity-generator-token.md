---
description: Token con ritorno marketing, dove l'imposta sugli scambi entra nel portafoglio marketing e torna in liquidità. Deploy su BSC 0.05 BNB.
---

# Token con ritorno marketing

Il token con ritorno marketing preleva una commissione sugli scambi che finisce automaticamente nel portafoglio marketing, rientra nella pool di liquidità e, se vuoi, viene in parte bruciata. I fondi marketing si accumulano con le transazioni reali, senza doverli incassare a mano ogni volta: la scelta giusta per i progetti con un budget promozionale di lungo periodo.

## Tutorial video

{% embed url="https://youtu.be/St1s7sSG4ug" %}

Le aliquote di acquisto e di vendita si impostano separatamente; la parte che rientra continua a rimpinguare la pool, così la liquidità cresce insieme ai volumi.

## Preparativi

1. Un portafoglio EVM: MetaMask o un qualsiasi portafoglio da browser che supporti la rete di destinazione. Per l'installazione vedi [Come installare il portafoglio MetaMask](../fu-zhu-xin-xi/metamask-installation.md).
2. Costi: su BSC la commissione di deploy del token con ritorno marketing è **0.05 BNB**; per le altre reti fa fede quanto mostrato nella pagina di creazione. Il gas on-chain è a parte.
3. I dati del token: nome, simbolo, decimali (predefiniti 18) e offerta totale. Decimali e offerta, una volta on-chain, non si cambiano più.
4. Portafoglio marketing: l'indirizzo che riceve la commissione marketing; puoi cliccare "Usa il portafoglio attuale" per compilarlo al volo.
5. Coppia di scambio: exchange/router e token base della pool, meglio se ERC-20 standard senza imposte.

## Passaggi

### 1. Scegli la rete e connetti il portafoglio

Apri la pagina di creazione [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56), scegli la rete dal menu in alto, clicca "Connetti portafoglio" in alto a destra e scegli **Injected** (portafoglio come estensione del browser, MetaMask per esempio).

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Scegli la rete dal menu in alto</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Scegli Injected quando connetti il portafoglio</p></figcaption></figure>

### 2. Scegli il ritorno marketing e compila i dati di base

In "Scegli il tipo di token" clicca **Token con ritorno marketing**, poi compila nome, simbolo, decimali, offerta totale e indirizzo del portafoglio marketing.

<figure><img src="../.gitbook/assets/en-marketing-form1-2026-12.png" alt=""><figcaption><p>Scegli il ritorno marketing e compila i dati di base</p></figcaption></figure>

### 3. Compila la coppia di scambio e le opzioni funzioni

In "Coppia di scambio e dividendi" scegli exchange/router e token base, per esempio PancakeSwap V2 + BNB. La commissione di ritorno viene aggiunta automaticamente a questa pool.

Le "Opzioni funzioni" si aprono solo se servono: apertura del trading, commissioni di acquisto e vendita (quote marketing / ritorno / burn), anti-bot, aumento dei possessori, limite di acquisto, commissione sui trasferimenti, bonus referral. Se non apri "Commissioni di acquisto e vendita" non si applica nessuna imposta sugli scambi e anche le altre opzioni, limite di acquisto compreso, restano inattive.

<figure><img src="../.gitbook/assets/en-marketing-form2-2026-12.png" alt=""><figcaption><p>Scegli la coppia di scambio e configura commissioni e funzioni se ti servono</p></figcaption></figure>

### 4. Controlla i costi e fai il deploy

Verifica che la commissione di servizio per questo deploy sia **0.05 BNB**: le commissioni di rete del portafoglio sono a parte. Clicca "Crea token", controlla nel portafoglio rete, commissione della piattaforma e gas, poi conferma e aspetta che la transazione vada on-chain.

<figure><img src="../.gitbook/assets/en-marketing-fee-2026-12.png" alt=""><figcaption><p>Controlla la commissione e clicca "Crea token"</p></figcaption></figure>

### 5. Dopo il deploy

La pagina mostra l'indirizzo del contratto e l'accesso a "Gestione token". Perché il token si possa comprare e vendere devi ancora aggiungere liquidità con lo strumento di creazione della pool.

## Risultato e cose da sapere

* La commissione di vendita entra nel portafoglio marketing, la parte di ritorno rimpingua da sola la liquidità e la quota di burn la decidi tu nelle impostazioni delle commissioni.
* Le aliquote di acquisto e di vendita possono essere diverse: si compilano separatamente nelle impostazioni delle commissioni.
* Di default l'imposta si applica solo agli scambi su DEX; se attivi la commissione sui trasferimenti, pagano anche i trasferimenti tra portafogli.
* Quali parametri restano modificabili dopo il deploy lo dice la console del token.

## Domande frequenti

### D: Come si ripartisce la commissione marketing?

**R:** In "Commissioni di acquisto e vendita" imposti separatamente le quote di marketing, ritorno e burn: la parte marketing va al portafoglio marketing, quella di ritorno torna nella pool, quella di burn finisce all'indirizzo black hole.

### D: Cosa succede se non attivo le commissioni di acquisto e vendita?

**R:** Nessuna imposta su acquisto e vendita e nessun ritorno marketing; anche impostazioni come il limite per singolo acquisto restano inattive.

### D: I trasferimenti pagano l'imposta?

**R:** Di default l'imposta si applica solo agli scambi su DEX; se attivi la "Commissione sui trasferimenti", pagano anche i trasferimenti tra portafogli.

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

