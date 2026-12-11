---
description: "Come aggiungere o rimuovere liquidità su SushiSwap: scelta della coppia, commissioni, autorizzazioni e ritiro."
---

# Aggiungere / rimuovere liquidità su SushiSwap

SushiSwap è un exchange decentralizzato basato su automated market maker (AMM) e mette aggiunta e ritiro della liquidità sotto un'unica voce "pool". Qui seguiamo il flusso completo con una posizione in stile V2.

## Preparativi

1. Un portafoglio EVM ([come installare MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)).
2. La moneta nativa nel portafoglio per il gas e le due valute da mettere nel pool.
3. Rete e coppia verificate. SushiSwap è deployato su più chain: con la rete sbagliata il pool non si trova.
4. L'indirizzo del contratto del token e la moneta di base, così non finisci su un fake con lo stesso nome.

## Passaggi

### 1. Apri i pool e connetti il portafoglio

Vai su [https://www.sushi.com/pools](https://www.sushi.com/pools), clicca `Create Position` e connetti il portafoglio.

<figure><img src="../.gitbook/assets/en-solb-sushi-pools-page.png" alt=""><figcaption><p>Apri i pool di SushiSwap</p></figcaption></figure>

### 2. Scegli rete e coppia

Controlla che la rete in alto a destra sia quella giusta, poi scegli i due token con cui vuoi fornire liquidità.

<figure><img src="../.gitbook/assets/en-solb-sushi-network-and-pair.png" alt=""><figcaption><p>Scegli rete e coppia</p></figcaption></figure>

### 3. Scegli commissione e intervallo di prezzo

Seleziona la commissione in base al tipo di asset e imposta l'intervallo di prezzo.

<figure><img src="../.gitbook/assets/en-solb-sushi-fee-tier-and-range.png" alt=""><figcaption><p>Scegli commissione e intervallo</p></figcaption></figure>

### 4. Inserisci la quantità di liquidità e autorizza

Compila le quantità dei due lati e completa le autorizzazioni seguendo le indicazioni della pagina.

<figure><img src="../.gitbook/assets/en-solb-sushi-amounts-and-approve.png" alt=""><figcaption><p>Inserisci le quantità e autorizza</p></figcaption></figure>

### 5. Anteprima e conferma

Clicca `Preview` per vedere il dettaglio.

<figure><img src="../.gitbook/assets/en-solb-sushi-preview-button.png" alt=""><figcaption><p>Anteprima</p></figcaption></figure>

Dopo il controllo clicca `Add Liquidity` e conferma nel portafoglio. Fatto, i token LP arrivano nel portafoglio.

<figure><img src="../.gitbook/assets/en-solb-sushi-preview-summary.png" alt=""><figcaption><p>Aggiungi liquidità</p></figcaption></figure>

### 6. Ritira la liquidità

Clicca `Pools` → `My Positions`, trova la posizione e aprila.

<figure><img src="../.gitbook/assets/en-solb-sushi-positions-panel.png" alt=""><figcaption><p>Le mie posizioni</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-solb-sushi-position-details.png" alt=""><figcaption><p>Dettaglio della posizione</p></figcaption></figure>

Clicca `Decrease Liquidity`.

<figure><img src="../.gitbook/assets/en-solb-sushi-remove-form.png" alt=""><figcaption><p>Riduci la liquidità</p></figcaption></figure>

Inserisci la quantità da ritirare, clicca `Remove` e conferma nel portafoglio.

<figure><img src="../.gitbook/assets/en-solb-sushi-remove-max.png" alt=""><figcaption><p>Conferma il ritiro</p></figcaption></figure>

## Risultati e cose da sapere

* Aggiunta la liquidità ricevi i token LP e guadagni le commissioni della coppia in proporzione alla tua quota.
* Puoi ritirare solo la tua parte: la liquidità degli altri non si tocca.
* Il primo deposito o ritiro di solito richiede l'autorizzazione; dopo non serve ripeterla.
* I token con imposta sul trasferimento, dividendi o callback vanno messi in pool in stile V2, non come posizione a intervallo V3.
* Ogni passaggio costa gas: controlla rete e indirizzo del contratto prima di confermare.

## Domande frequenti

### D: Su quali chain c'è SushiSwap?

**R:** SushiSwap è deployato su diverse chain EVM. Prima di aggiungere liquidità verifica che la rete in alto a destra coincida con quella del token.

### D: Ritirando riprendo le stesse quantità che ho depositato?

**R:** No. Riprendi i due token secondo il rapporto attuale, quindi le quantità cambiano con il prezzo e con le commissioni incassate, e può esserci perdita impermanente.

### D: Posso ritirare quando voglio?

**R:** Sì, il ritiro non ha commissioni di piattaforma: paghi solo il gas.

### D: Perché non trovo la mia posizione?

**R:** Controlla indirizzo del portafoglio, rete e pagina dei pool: con la rete o il portafoglio sbagliato la posizione non compare.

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
