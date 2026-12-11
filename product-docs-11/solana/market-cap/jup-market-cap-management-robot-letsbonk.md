---
description: Per i token su Bonk usa la voce Bonk nel DEX della pagina di capitalizzazione. Non esiste una schermata Letsbonk separata.
hidden: true
---

# Volume Jup per token Letsbonk

Se il token che vuoi tradare sta sul venue Bonk, usi sempre la stessa pagina "Capitalizzazione": basta scegliere "Bonk" in "DEX". Oggi nel menu a tendina non esiste una voce Letsbonk o LetsBonk, né una schermata Letsbonk dedicata.

I passaggi completi (coppia, importazione portafogli, quattro modalità, costi e registro) sono nella [guida al bot volume](jup-volume-bot.md). Qui spieghiamo solo come arrivare a Bonk.

## Video tutorial

{% embed url="https://youtu.be/uO_NzeIGos8" %}

## Preparativi

1. Un computer o un telefono con un portafoglio Solana installato ([come installare Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. L'indirizzo del token di destinazione e il portafoglio che eseguirà le operazioni. Verifica che il pool di quel token sia su Bonk.
3. I costi sono gli stessi delle altre modalità: **0.001 SOL per ogni operazione di portafoglio** (**0.0001 SOL** per i membri), più commissioni di rete, commissione prioritaria, costi del venue e slippage.
4. Durante l'esecuzione la pagina deve restare aperta.

## Procedura

### 1. Apri la pagina di capitalizzazione

Apri [https://sol.gtokentool.com/zh-CN/market/jupMarket](https://sol.gtokentool.com/zh-CN/market/jupMarket). La navigazione a sinistra mostra "Capitalizzazione" e il DEX predefinito è PumpFun AMM. Puoi entrare anche dall'[ingresso Raydium](raydium-volume-bot.md). Clicca **Connect** in alto a destra e verifica che la rete sia **Solana Mainnet**. Gli screenshot di questa guida mostrano lo stato vuoto senza portafoglio collegato.

<figure><img src="../../.gitbook/assets/en-solmkt-jup-enter.png" alt="Pagina Capitalizzazione con DEX predefinito PumpFun AMM"><figcaption><p>Entra nella pagina di capitalizzazione. Non è una schermata Letsbonk dedicata</p></figcaption></figure>

### 2. Scegli "Bonk" in "DEX"

In "Coppia" apri il menu "DEX". Ha 11 voci, tra cui "Bonk"; non ci sono Letsbonk né LetsBonk. L'elenco completo è: Raydium AMM, Raydium CPMM, Raydium CLMM, Bonk, PUMP, PumpFun AMM, BoopFun, Moonit, Meteora, Orca, Believe.

Dopo aver scelto "Bonk", seleziona token di destinazione e token di base, clicca "Importa portafoglio" in "Elenco portafogli" e imposta Pump, Dump, Volume di trading o Volume anti-sandwich. I passaggi sono quelli della guida principale e non li ripetiamo qui.

<figure><img src="../../.gitbook/assets/en-solmkt-jup-dex-list-a.png" alt="Il menu DEX mostra la voce Bonk"><figcaption><p>Scegli "Bonk" nel DEX. Nel menu non esiste il nome Letsbonk</p></figcaption></figure>

### 3. Avvia seguendo il flusso normale della capitalizzazione

Controllati i parametri, clicca "Avvia" in "Registro esecuzione" e lascia la pagina aperta. Per l'esempio del Pump vedi la [guida al bot volume](jup-volume-bot.md), per il volume anti-sandwich [Volume anti-sandwich Pump.fun](pump.fun-market-cap-anti-pinch-brush-amount.md), per dump e multithread [Vendita rapida multithread](market-cap-multi-threaded-rapid-market-dumping.md).

## Risultato e cose da sapere

* Bonk è solo una voce del menu DEX della stessa pagina: non è un prodotto Letsbonk separato né un'altra interfaccia.
* Ogni operazione di portafoglio costa **0.001 SOL** di commissione di servizio (**0.0001 SOL** per i membri); a parte restano commissioni di rete, commissione prioritaria, costi del venue e slippage.
* Se il token ha più pool, scegli il DEX giusto. Un venue sbagliato può far fallire l'operazione o generare perdite.
* Durante l'esecuzione la pagina deve restare aperta. Ogni operazione è una transazione on-chain reale.

## Domande frequenti

### D: Esiste ancora un DEX chiamato Letsbonk?

**R:** Nel menu "DEX" la voce si chiama "Bonk": non ci sono Letsbonk né LetsBonk. Scegli in base alle etichette del menu.

### D: Dopo aver scelto Bonk cambiano modalità e costi?

**R:** Non ci sono parametri dedicati. Le quattro modalità, l'elenco portafogli, il registro e i costi sono identici a quelli degli altri DEX: vedi la [guida al bot volume](jup-volume-bot.md).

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
