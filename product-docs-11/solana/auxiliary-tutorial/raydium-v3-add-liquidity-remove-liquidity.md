---
description: Come aggiungere e rimuovere pool sulle interfacce ufficiali Raydium standard/CPMM, con il confronto su CreatePool di GTokenTool.
---

# Aggiungere e rimuovere liquidità su Raydium V3

"Raydium V3" nella documentazione della community indica di solito il percorso dei **pool standard che non richiedono un mercato OpenBook e costano meno (CPMM e simili)**. Le etichette esatte sono quelle dell'interfaccia attuale di Raydium; su GTokenTool corrisponde all'opzione **CPMM** di CreatePool (e a CLMM).

## Video tutorial

{% embed url="https://youtu.be/AEkgk44asBI" %}

## Preparativi

1. Un portafoglio Solana; il token va preparato secondo le richieste di Raydium su congelamento e mint (di solito bisogna rinunciare al congelamento).
2. Tieni da parte le commissioni di creazione (per CPMM ufficiale si parla di circa **0.2 SOL**) e le commissioni di rete; GTokenTool aggiunge **0.08 SOL per pool**.
3. Sappi che alcuni strumenti di terze parti per sniper e dashboard non supportano del tutto CPMM/CLMM.

## Procedura

### Consigliato: GTokenTool

1. Apri [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool).
2. Scegli **CPMM** (prodotto costante standard) o **CLMM**.
3. Inserisci coppia e quantità/prezzo, poi firma. Dettagli in [Creare liquidità Raydium CPMM](../liquidity-management/raydium-cpmm-create-liquidity.md) e [Creare liquidità (CLMM)](../liquidity-management/raydium-clmm-create-liquidity.md).

### Creare il pool sull'interfaccia ufficiale (supporto)

1. Apri [https://raydium.io/liquidity-pools/](https://raydium.io/liquidity-pools/) (o la voce liquidità nella navigazione del sito) e collega il portafoglio. La lingua si cambia dalle impostazioni in alto a destra:

<figure><img src="../../.gitbook/assets/en-solaux-raydium-settings-language.png" alt=""><figcaption></figcaption></figure>

2. Scegli crea → AMM standard / CPMM (per la liquidità concentrata scegli CLMM, che è più complesso).

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-pools-page.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-create-pool-type.png" alt=""><figcaption></figcaption></figure>

3. Inserisci quantità del token, quantità di quotazione, orario di apertura e prezzo iniziale, poi inizializza e conferma nel portafoglio.

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-initial-liquidity.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-start-time.png" alt=""><figcaption></figcaption></figure>

Per l'orario di apertura Raydium mostra di solito UTC e fuso orario locale a confronto:

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-start-time-calendar.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-clmm-price-range.png" alt=""><figcaption></figcaption></figure>

4. Salva i dati del pool dal messaggio di conferma.

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-clmm-deposit-amount.png" alt=""><figcaption></figcaption></figure>

### Rimuovere liquidità

* Ufficiale: in Portfolio / le mie posizioni trova il pool standard e rimuovi in proporzione.

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-portfolio-positions.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (325).png" alt=""><figcaption></figcaption></figure>

* Oppure usa [Rimuovere liquidità](https://sol.gtokentool.com/zh-CN/liquidityManagement/remove) di GTokenTool.

Se hai impostato un'apertura futura, prima di quell'orario la posizione può non essere visibile.

## Domande frequenti

### D: Che vantaggi ha V3/CPMM rispetto al vecchio V2?

**R:** In genere non serve creare a mano il Market ID, la creazione costa meno ed è più facile supportare Token-2022. Lo svantaggio è che alcune vecchie toolchain non sono ancora adattate.

### D: Non ho rinunciato all'autorità di congelamento?

**R:** Vai in [Gestione token](https://sol.gtokentool.com/zh-CN/Token/management), rinuncia al congelamento e riprova; se continua a non funzionare, svuota la cache o cambia rete.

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
