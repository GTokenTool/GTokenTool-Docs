---
description: Token con dividendi black hole, dove una parte dell'imposta sulle transazioni viene bruciata e una parte premia chi brucia. Deploy su BSC 0.01 BNB.
---

# Come creare un token con dividendi black hole

Il token con dividendi black hole preleva una commissione sugli scambi: una parte viene trasferita all'indirizzo black hole e bruciata, una parte premia i possessori che trasferiscono di propria iniziativa i token a quell'indirizzo. Con quale token pagare i dividendi e come ripartire l'imposta si decide al deploy; il token dei dividendi, dopo il deploy, non si cambia più.

I dividendi dipendono dai volumi reali e dai burn volontari degli utenti: non escono dal nulla. La logica di questi contratti è complessa e il gas per transazione è più alto del normale, quindi meglio evitarli sulle chain dove il gas costa, Ethereum in testa.

## Video tutorial

{% embed url="https://www.youtube.com/watch?v=N_6A1fiSdr8" %}

## Preparativi

1. Un portafoglio EVM: MetaMask o un qualsiasi portafoglio da browser che supporti la rete di destinazione. Per l'installazione vedi [Come installare il portafoglio MetaMask](../fu-zhu-xin-xi/metamask-installation.md).
2. Costi: su BSC la commissione di deploy del token con dividendi black hole è **0.01 BNB**; per le altre reti fa fede quanto mostrato nella pagina di creazione. Il gas on-chain è a parte.
3. I dati del token: nome, simbolo, decimali (predefiniti 18) e offerta totale. Decimali e offerta, una volta on-chain, non si cambiano più.
4. Portafoglio marketing: l'indirizzo che riceve la commissione marketing; puoi cliccare "Usa il portafoglio attuale" per compilarlo al volo.
5. Impostazioni dei dividendi: exchange/router, token base della pool e token dei dividendi. Per token base e token dei dividendi usa ERC-20 standard senza imposte; il token dei dividendi, dopo il deploy, non si cambia.

## Passaggi

### 1. Scegli la rete e connetti il portafoglio

Apri la pagina di creazione [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56), scegli la rete dal menu in alto, clicca "Connetti portafoglio" in alto a destra e scegli **Injected** (portafoglio come estensione del browser, MetaMask per esempio).

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Scegli la rete dal menu in alto</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Scegli Injected quando connetti il portafoglio</p></figcaption></figure>

### 2. Scegli i dividendi black hole e compila i dati di base

In "Scegli il tipo di token" clicca **Dividendi black hole**, poi compila nome, simbolo, decimali, offerta totale e indirizzo del portafoglio marketing.

<figure><img src="../.gitbook/assets/en-blackhole-form1-2026-12.png" alt=""><figcaption><p>Scegli i dividendi black hole e compila i dati di base</p></figcaption></figure>

### 3. Compila la coppia di scambio e i dividendi

In "Coppia di scambio e dividendi" scegli exchange/router, token base e token dei dividendi, per esempio PancakeSwap V2 + BNB + BNB.

Qui sotto ci sono le "Opzioni funzioni": aprine solo quelle che ti servono, ognuna mostra le sue impostazioni.

* **Apertura del trading**: immediata oppure programmata; se non la attivi, dopo l'emissione il trading resta chiuso e puoi aprirlo più tardi dalla console.
* **Commissioni di acquisto e vendita**: imposte di acquisto e di vendita separate, ripartite in percentuale tra portafoglio marketing, black hole, pool di liquidità e dividendi.
* **Anti-bot**: gli indirizzi che operano entro i secondi indicati dall'apertura finiscono in blacklist.
* **Aumento dei possessori**: a ogni transazione una quantità minima di token viene inviata a indirizzi casuali.
* **Limite di acquisto**: tetto per singolo acquisto e vendita e possesso massimo per indirizzo.
* **Commissione sui trasferimenti**: anche i trasferimenti tra portafogli pagano l'imposta (di default l'imposta si applica solo agli scambi su DEX).
* **Bonus referral**: l'utente trasferisce 1 token per collegarsi a un referrer e riceve bonus per livello.

<figure><img src="../.gitbook/assets/en-blackhole-form2-2026-12.png" alt=""><figcaption><p>Scegli la coppia di scambio e il token dei dividendi, poi apri le opzioni che ti servono</p></figcaption></figure>

### 4. Controlla i costi e fai il deploy

Scorri fino alla sezione "Deploy" e verifica che la commissione di servizio per questo deploy sia **0.01 BNB**: le commissioni di rete del portafoglio sono a parte. Clicca "Crea token", controlla nel portafoglio rete, commissione della piattaforma e gas, poi conferma e aspetta che la transazione vada on-chain.

<figure><img src="../.gitbook/assets/en-blackhole-fee-2026-12.png" alt=""><figcaption><p>Controlla la commissione e clicca "Crea token"</p></figcaption></figure>

### 5. Dopo il deploy

La pagina mostra l'indirizzo del contratto e l'accesso a "Gestione token". Appena creato il token si può solo trasferire, non scambiare: per comprarlo e venderlo devi aggiungere liquidità con lo strumento di creazione della pool.

## Risultato e cose da sapere

* Il token dei dividendi si fissa al deploy e dopo non si cambia.
* L'indirizzo black hole non ha chiave privata (`0x000000000000000000000000000000000000dEaD`): il burn è irreversibile.
* Di default l'imposta si applica solo agli scambi su DEX; se attivi la commissione sui trasferimenti, pagano anche i trasferimenti tra portafogli.
* I dividendi dipendono dai volumi reali e dai burn: con poco volume sono molto bassi.
* La logica è complessa e il gas per transazione è più alto che con un token standard: meglio non usarlo su chain con gas costoso.

## Domande frequenti

### D: Come si calcolano i dividendi?

**R:** In base al peso della quantità che l'utente ha bruciato sul totale bruciato dalla rete: più bruci, più alta è la quota. Token dei dividendi e proporzioni si stabiliscono al deploy.

### D: Posso cambiare il token dei dividendi?

**R:** No. Il token dei dividendi viene scritto nel contratto al deploy e dopo non si modifica.

### D: I trasferimenti pagano l'imposta?

**R:** Di default l'imposta si applica solo agli scambi su DEX, non ai trasferimenti tra portafogli; se la attivi in "Commissione sui trasferimenti", pagano anche quelli.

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
