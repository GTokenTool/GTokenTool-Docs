---
description: "Aggiungere liquidità a un pool STON.fi esistente: l'altro lato si calcola sulla proporzione del pool."
---

# Aggiungere liquidità TON

Lo strumento di aggiunta liquidità serve a mettere fondi in un pool STON.fi **già esistente**: scegli la coppia, inserisci la quantità di un lato e la pagina calcola l'altro in base alla proporzione attuale del pool; alla conferma ricevi gli LP. Comodo per aumentare la posizione dopo aver creato il pool.

La commissione di servizio è di **2 TON per operazione di portafoglio**, il gas on-chain è a parte; puoi collegare il portafoglio oppure importare chiave privata o frase di recupero e firmare in locale.

## Preparativi

1. Un portafoglio Tonkeeper ([Installare il portafoglio Tonkeeper](https://docs.gtokentool.com/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)), oppure la chiave privata o la frase di recupero da importare.
2. Un pool di destinazione già esistente, di cui conosci la coppia (per esempio TON / USD₮).
3. Nel portafoglio TON e il Jetton corrispondente, con i due lati dimensionati sulla proporzione del pool.
4. Commissione di servizio 2 TON per operazione di portafoglio, gas on-chain a parte.

## Procedura

### 1. Apri la pagina di aggiunta liquidità

Apri la pagina: [https://ton.gtokentool.com/fluidity/add](https://ton.gtokentool.com/fluidity/add)

<figure><img src="../.gitbook/assets/ton-liq-add-open-2026-12.png" alt="Aggiunta liquidità"><figcaption><p>Pagina di aggiunta liquidità</p></figcaption></figure>

### 2. Scegli la coppia

In "Scegli la coppia" conferma token base e token di quotazione e seleziona il pool STON.fi corrispondente.

<figure><img src="../.gitbook/assets/ton-liq-add-pair-2026-12.png" alt="Scelta della coppia"><figcaption><p>Riquadro rosso: conferma la coppia, per esempio TON / USD₮</p></figcaption></figure>

### 3. Imposta le quantità

In "Imposta le quantità" compila uno dei due lati:

* **Calcolo automatico**: inserisci un lato e l'altro viene calcolato sulla proporzione attuale del pool;
* **Inserimento manuale**: compili entrambi i lati; se la proporzione si discosta molto dal pool la pagina avvisa.

Dopo l'aggiunta ricevi LP in proporzione alla tua quota.

<figure><img src="../.gitbook/assets/ton-liq-add-amount-2026-12.png" alt="Impostazione delle quantità"><figcaption><p>Riquadro rosso: inserisci la quantità sul lato TON o USD₮</p></figcaption></figure>

### 4. Controlla l'anteprima

L'"Anteprima operazione" a destra mostra le quantità dei due lati, gli LP stimati, la quota di LP dopo l'aggiunta, lo slippage, la commissione di servizio e il gas di rete.

<figure><img src="../.gitbook/assets/ton-liq-add-preview-2026-12.png" alt="Anteprima operazione"><figcaption><p>Anteprima: quantità, LP stimati, slippage e commissione</p></figcaption></figure>

### 5. Aggiungi la liquidità

Clicca "Aggiungi liquidità" e conferma la transazione nel portafoglio. Attesa la conferma on-chain, gli LP arrivano nel tuo portafoglio e le riserve del pool crescono su entrambi i lati.

<figure><img src="../.gitbook/assets/ton-liq-add-submit-2026-12.png" alt="Pulsante di aggiunta liquidità"><figcaption><p>Riquadro rosso: dopo aver collegato il portafoglio clicca "Aggiungi liquidità"</p></figcaption></figure>

## Risultato e cose da sapere

* Dopo la conferma, se la pagina mostra operazione riuscita e quantità di LP, l'aggiunta è completata; puoi verificare su STON.fi o su un explorer TON.
* I due asset seguono la proporzione attuale del pool; inserendo un solo lato è la pagina a calcolare l'altro.
* La commissione è di 2 TON per operazione di portafoglio, il gas on-chain è a parte; fa fede quanto mostrano pagina e schermata di conferma.
* Dopo l'aggiunta il valore degli LP segue la proporzione degli asset nel pool, impermanent loss compreso; le commissioni guadagnate si riflettono nel valore degli LP.

## Domande frequenti

### D: I due lati devono avere lo stesso valore?

**R:** La pagina calcola l'altro lato sulla proporzione attuale del pool, mantenendo i due valori più o meno allineati; se compili a mano con uno scostamento forte, la pagina avvisa.

### D: Quanto costa aggiungere liquidità?

**R:** 2 TON per operazione di portafoglio di commissione di servizio più il gas on-chain; fa fede l'importo nella schermata di conferma del portafoglio.

### D: Come si ritira dopo aver aggiunto?

**R:** Con la guida [Rimuovere liquidità TON](https://docs.gtokentool.com/ton-jiao-cheng/ton-yi-chu-liu-dong-xing-jiao-cheng): scegli la posizione LP e la percentuale da ritirare per riscattare i due asset.

### D: Da dove arrivano i guadagni?

**R:** Dalle commissioni di scambio del pool, che si riflettono nella crescita del valore degli LP; la pagina non mostra un guadagno giornaliero separato.

### D: Posso aggiungere liquidità con più portafogli?

**R:** Sì. La pagina supporta sia l'operazione da portafoglio sia quella da chiave privata; importando più portafogli ognuno firma e paga la commissione per conto proprio.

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
